# 03 — Engine core

Addresses: MP TU13. Every entry is in `data/mp/functions.csv` / `globals.csv` with its evidence.

## Dvars

| Address | Function |
|---|---|
| `0x4C9B98` | `Dvar_RegisterNew(name, type, flags, DvarValue value, DvarLimits domain, desc)` |
| `0x4CAAE0` | `Dvar_RegisterBool(name, value, flags, desc)` |
| `0x4CA9C0` | `Dvar_RegisterFloat(name, value, min, max, flags, desc)` |
| `0x4CA960` / `0x4CA900` / `0x4CA898` | `Dvar_RegisterVec2/3/4` |
| `0x4CAA80` | `Dvar_RegisterInt(name, value, min, max, flags, desc)` |
| `0x4CA780` | `Dvar_RegisterEnum(name, valueList, default, flags, desc)` |
| `0x4CA818` | `Dvar_RegisterString(name, value, flags, desc)` |
| `0x4CA5C8` | `Dvar_RegisterColor(name, r, g, b, a, flags, desc)` |
| `0x4CAA20` | `Dvar_RegisterInt64` |
| `0x4CA568` / `0x4CA508` | `Dvar_RegisterLinearColorRGB` / `Dvar_RegisterColorXYZ` |
| `0x4C8570` | `Dvar_SetVariant(dvar, value, source)` |
| `0x4C45D0` | `Dvar_ValueToString(dvar, value)` |
| `0x4C4880` | `Dvar_DisplayableValue(dvar)` (name inferred): `Dvar_ValueToString(dvar, dvar->current)` |
| `0x4C44A0` | `Dvar_IsValidName(name)` |

`dvarType_t`: `0 bool, 1 float, 2 vec2, 3 vec3, 4 vec4, 5 int, 6 enum, 7 string, 8 color,
9 int64, 10 linear color rgb, 11 color xyz` — read directly from the `li r4, <type>` of each wrapper.

### `dvar_t` (0x70 bytes)

```
+0x00 const char *name        +0x18 DvarValue current
+0x04 const char *description +0x28 DvarValue latched
+0x08 uint hash               +0x38 DvarValue reset
+0x0C u16 flags               +0x48 DvarValue (unverified, "saved"?)
+0x10 dvarType_t type         +0x58 DvarLimits domain
+0x14 bool modified           +0x68 dvar_t *hashNext
```

- Pool `s_dvarPool` `0x18F01B0`, max **4096** dvars ("Can't create dvar '%s': %i dvars already exist").
- Hash: `h = 5381; for c: h = h*33 + tolower(c)` (computed as `(h & 0x7FFFFFF)*32 + c + h`),
  bucket `h & 0x3FF` in `s_dvarHashTable` (`0x19601B4`).
- Registration is guarded by a reader/writer spin lock (`0x18F01A4`/`0x18F01A8`) that sleeps
  50 ms (`0x3D2B20(0x32)`) while contended.

### Flags (bits seen across all 2766 registrations)

| Bit | Count | Meaning | Evidence |
|---|---|---|---|
| `0x0001` | 357 | archive | by analogy (cg_drawFPS etc.) |
| `0x0002` | 6 | userinfo | `name`, `password`, `rate` |
| `0x0004` | 14 | serverinfo | `g_gametype`, `mapname`, `com_maxclients` |
| `0x0008` | 2 | systeminfo | `sv_cheats` |
| `0x0010` | 2 | init? | `sv_cheats`, `r_streamFull` |
| `0x0020` | 12 | latch | code: forces `Dvar_SetVariant(latched)` in `Dvar_RegisterNew` |
| `0x0040` | 61 | read-only (ROM) | `cl_ingame`, `cl_paused` |
| `0x0080` | 1108 | cheat | code: reset to default when the cheat dvar at `0x19611B4` is off |
| `0x0100` | 148 | ? | mostly bg_/hud tuning |
| `0x1000` | 312 | ? | |
| `0x2000` | 33 | ? | ai_* |
| `0x4000` | 227 | name copied with `CopyString` | code in `Dvar_RegisterNew` |

`data/mp/dvars.csv` has, for each registration: type, default, min/max, enum strings, flags,
description (none in the PS3 EBOOT — filled from an Xbox 360 dvar dump, `data/dvar_description_x360.txt`) and **`dvar_ptr`**: the global where the returned
`dvar_t*` is stored (2657 of 2766 recovered). Some names are registered more than once by
different modules (e.g. `sv_cheats` in SV, game and UI code), each with its own pointer.

## Commands

| Address | Function |
|---|---|
| `0x39B280` | `Cmd_AddCommand(name, function_opd, cmd_function_t *alloc)` |
| `0x3998B8` | `Cmd_AddServerCommand(name, function_opd, cmd_function_t *alloc)` |
| `0x399828` | `Cmd_RemoveCommand(name)` |
| `0x399CC8` | `Cbuf_AddText(localClientNum, text)` |
| `0x3996D8` | `Cbuf_AddServerText_f` — empty stub (`blr`) |
| `0x39B538` | `Cmd_TokenizeString(text)` |
| `0x39B828` | `Cmd_TokenizeStringWithLimit(text, maxTokens)` — only `CL_CGameNeedsServerCommand` (`d`, limit 3) |
| `0x39A150` | `Cmd_EndTokenizedString()` |

`CmdArgs`: `nesting +0x0`, `argc[8] +0x84`, `argv[8] +0xA4`, indexed by `nesting`. The client
instance is `Sys_GetValue(4)` (thread local), the server instance `sv_cmd_args` (`0x1461F74`,
read by `SV_Cmd_ArgvBuffer` `0x3997C8`; `SV_Cmd_Argc` is inlined).
`Sys_GetValue` (`0x3D2C40`) reads its slots through `r13 - 0x6E94`, which only game threads
have; `va` (`0x4DB3D8`) uses slot 1 for its buffers, so anything that formats with `va` (the
`Dvar_Set*` setters too) crashes on a thread a PRX creates (re-journal 50).

`cmd_function_t` (0x14): `next +0x0`, `name +0x4`, `function +0x10` (an **OPD pointer**).
Server commands are registered twice: in the client list with the empty stub, and in the
server list (`0x14648B0`) with the real handler. `commands.csv` has both rows (`kind`
client/server); `handler` is empty for the stub rows.

### Threads: where server commands and party state run

Traced over the direct call graph (indirect calls are not covered):

- **Main thread**: main loop `0x565B30` → `Com_Frame` (`0x3A3A50`, guess). It runs
  `Cbuf_Execute` (`0x39C890`), packet handling (`0x3A2F08` → `CL_ConnectionlessPacket` →
  net message table → `NetMsg_memberJoin`) and the UI draw (`0x1DC850` → `Menu_PaintAll`
  `0x465368`), and starts the server frame with `SV_WakeServer` (`0x3F0708`).
- **Server thread**: created by `Sys_SpawnServerThread` (`0x3ED9A8`, "Failed to create
  server thread"), entry `0x3EFD68`. It runs the game frame, e.g. `ClientEndFrame`
  (`0x2BE130`).
- A **server command** (`banClient`, ...) does not run on the server thread.
  `Cmd_ExecuteSingleCommand` (`0x39C258`) sees the `Cbuf_AddServerText_f` stub, calls
  `SV_WaitServer` (`0x3F0650`: waits until `0x170ECEC` is cleared, i.e. the server frame
  is done) and then runs the handler inline, so on the main thread.
- The party **ban list** (`0xD53910 + 0x53CC`) is only referenced by `Party_BanName`
  (`0x1E7338`, game caller only `SV_BanClient`), `Party_IsBanned` (`0x1E7830`, callers
  `NetMsg_memberJoin` and `SV_BanClient`) and the party reset `0x1F98B0` (reached from
  net message handlers). All of these run on the main thread. `SV_DropClient` on the
  server thread reads `LobbyParty` (`0x3F0E08`) but not the ban list.

## Common

| Address | Function |
|---|---|
| `0x3A2B38` | `Com_Error(code, fmt, ...)` — codes 0/1/3/6 observed (fatal/drop/disconnect/localization) |
| `0x4DB3D8` | `va(fmt, ...)` |
| `0x4BC0C8` / `0x4BC090` | `CopyString` / `FreeString` |
| `0x46390` | `strcmp` — case-sensitive, 8 bytes at a time (the builtin table lookups) |
| `0x4DD8C0` | `I_stricmp` — folds only `A`–`Z`; ClientCommand matches the command names with it |
| `0x4DA5B0` | `I_strncpyz(dst, src, size)` |
| `0x4DD0E8` | `I_strncat` |
| `0x46E64` / `0x471A8` | `snprintf` / `vsnprintf` core |
| `0x44824` | `strtol` |
| `0x48CF0` | `longjmp` |
| `0x49494` | `memset` (959 callers, mostly `(ptr, 0, size)`) |
| `0x4D5320` | named allocator `(allocType, size, align, name)`, e.g. `"svs.clients"` (name guess: `Alloc_Named`) |

No high-traffic `Com_Printf(channel, fmt)` was found — retail appears to have most console
printing compiled out (see the journal).

## Game (server side)

| Address | Item |
|---|---|
| `0x012AB290` | `g_entities`, `gentity_t` = `0x2F8` bytes, `client` at `+0x144`; likely 1024 entries (`0x1369290` = end, its own refs in `G_InitGame`) |
| `0x01213800` | `level`, `level.clients` at `+0x0` |
| `0x013950C8` | `g_clients`, `gclient_t[18]`, `gclient_t` = `0x2A38` bytes, end `0x13C48B8` |
| `0x2EEC80` | `G_InitGame` |
| `0x2ECBF0` | `G_RegisterDvars` |
| `0x373488` | `G_Spawn` |
| `0x356DF0` | `G_CallSpawn()` — reads `classname` from the level spawn vars |
| `0x356BE0` | `G_CallSpawnEntity(ent)` — `ent->classname` in table `spawn_functions` |
| `0x357500` | `G_SpawnEntitiesFromString` |
| `0x371DB0` | `G_FreeEntity` |
| `0x3701D8` | `G_SetModel` |
| `0x36FFA0` | `G_ModelIndex` |
| `0x3705D0` | `G_MaterialIndex` |
| `0x370238` | `G_FindConfigstringIndex` (listed as `HudElem_Alloc` on forums — wrong) |
| `0x37FE50` | `G_SpawnTurret` |
| `0x2D4BA0` | `G_Say(ent, target, mode, text)` — mode 0 = all, 1 = team |
| `0x2D85E0` | `player_die` |
| `0x3E95F0` | `SV_GameSendServerCommand(clientNum, type, text)` — `-1` = all clients |
| `0x3EED08` | `SV_AddServerCommand` |
| `0x3EAD98` | `SV_SetConfigstring` |
| `0x3E47B8` | `SV_ClientCommand` |
| `0x3F62A8` | `SV_SendClientSnapshot` |
| `0x3DFD90` | `SV_KickClient` |
| `0x3E7528` | `SV_AddTestClient` |

More forum-sourced names are in `functions.csv` with confidence `guess` and note `forum list`.

`gclient_t`: `ps.viewangles` at `+0x180` (confirmed via `getplayerangles`), current weapon
index (u16) at `+0x144`.

### Client limit (`MAX_CLIENTS` = 18)

18 players is compiled into the MP EBOOT, not only a dvar maximum (re-journal 47):

- `com_maxclients`, `party_maxplayers` and its `_*` variants, `sv_privateClients` and
  `sv_privateClientsForClients` are all registered with max 18 (`dvars.csv`).
- `g_clients` is a static `gclient_t[18]`: `G_InitGame` walks it up to the end pointer
  `0x13C48B8` (`0x2EF7FC` / `0x2EF800`), and other game globals with their own refs start
  right there (`0x2EB5B0`, `0x2F1B3C`, `0x2F2D10`, …). A 19th client would overwrite them.
- Players are entities `0..17` of `g_entities`; entity 18 on is ordinary entities.
- `CL_RelayPacket` checks the `v` / `vt` index with `<= 0x11`
  ([05 network](05-network.md)).
- Only `svs.clients` is sized at runtime (`SV_AllocClients` `0x3EB7D8`, count from its
  caller), so the server side alone would scale.
- Not checked one by one, but very likely fixed as well: the party member array, the
  per-client data in `cg_t` (names at `+ i * 0x5D0 + 0x5DB04`), the scoreboard and the bit
  widths the netcode uses for client numbers.

Per match the count is fixed at match start: the host sets `sv_maxclients` to
`party_maxplayers` (`0x206480`, `0x2066B0`), `G_InitGame` copies it into
`level.maxclients` (`level + 0x44`) and gives only those entities a gclient. The party join
check reads `party_maxplayers` live (re-journal 49).

More than 18 players would mean moving every 18-entry array into a bigger buffer and
patching each loop bound, stride and end pointer in server, game, cgame, UI, party and
netcode, and every console in the lobby would need the same patches.

### Buttons

The `*buttonpressed` player methods test `(buttons | buttonsSinceLastFrame) & mask`:
`gclient_t+0x2914` `buttons`, `+0x28FC` `buttonsSinceLastFrame`, and a second word right after
each (`+0x2918` / `+0x2900`) for the action slots and seat change.

| Bit | Mask | Builtin |
|---|---|---|
| 0 | `0x80000000` | `attackbuttonpressed` (sign test) |
| 2 | `0x20000000` | `meleebuttonpressed` |
| 3 | `0x10000000` | `usebuttonpressed` (also accepts `0x04000000` in `buttons`) |
| 10 | `0x00200000` | `jumpbuttonpressed` |
| 11 | `0x00100000` | `adsbuttonpressed` |
| 14 | `0x00020000` | `fragbuttonpressed` |
| 15 | `0x00010000` | `secondaryoffhandbuttonpressed` |
| 24 | `0x00000080` | `throwbuttonpressed` |
| 28 | `0x00000008` | `changeseatbuttonpressed` (first word) |
| — | `0x40000` / `0x20000` / `0x10000` / `0x8000` | action slot 1–4 (second word) |

Forum snippets that read a `u32` at `gclient + 0x271` and compare with composite constants are
wrong; read the fields above and test single bits.

## Rendering / UI

| Address | Function |
|---|---|
| `0x754410` | `R_AddCmdDrawText(text, maxChars, font, x, y, xScale, yScale, rotation, color, style)` |
| `0x7538E8` | `AddBaseDrawTextCmd(text, maxChars, font, x, y, w, xScale, yScale, rotation, color, style, cursorPos, cursor)` — returns the command the `*WithEffects` variants (`0x753B78`, `0x753CD8`, `0x753E48`, `0x754108`) fill in |
| `0x751940` | `R_AddCmdDrawStretchPic(x, y, w, h, s0, t0, s1, t1, color, material)` (guess) |
| `0x754B48` | `R_AddCmdDrawStretchPicRotateXY(x, y, w, h, s0, t0, s1, t1, angle, color, material)`, clockwise degrees (likely) |
| `0x745440` | `Material_Register(name, imageTrack)` — `DB_FindXAssetHeader(6, name)` |
| `0x1C5FA0` | `CL_RegisterFont(name, imageTrack)` — fonts: `fonts/normalfont`, `fonts/bigfont`, `fonts/smallfont`, `fonts/boldfont`, `fonts/consolefont`, `fonts/extrabigfont`, `fonts/objectivefont`, `fonts/smallDevFont`, `fonts/bigDevFont` |
| `0x7458D8` | `Material_RegisterHandle(name, imageTrack)` (e.g. `"white"`) |
| `0x430770` | `UI_Init` |
| `0x416398` | `UI_LoadGametypes` (guess) |
| `0x42E2E8` | `UI_DrawText` (guess) |
| `0x7533C0` | `R_AddCmdDrawConsoleText(textPool, poolSize, firstChar, charCount, font, x, y, xScale, yScale, color, style)` (guess, from CoD4) — the other builder of render command 16, for the console message windows |
| `0x79AB78` | render command 16 (draw text) handler, entry 16 of the table at `0xB446B0` (OPD pointers, entry 0 NULL) |
| `0x798490` | backend text draw loop; text icons `^`, type 1/2, width, height, `Material *` (see journal 42) |

### Asset database

| Address | Function |
|---|---|
| `0x2615C0` | `DB_LoadXAssets(XZoneInfo *zones, count, sync)` — every zone load and unload; the first call registers `loadzone` & co. |
| `0x2601A0` | `DB_FindXAssetHeader(type, name, errorIfMissing, waitMsec)` — header through a hidden pointer in `r3`; a miss waits for loads, then links a default entry |

`g_assetPools` (`0xB320F4`, by asset type; 6 = material, `0xDD8C68`), `db_hashTable`
(`0xF3E97C`, `u16[30000]`), `g_assetEntryPool` (`0xEC8C74`, `XAssetEntry[30000]` of 16 bytes,
index 0 unused). Details in the journal (43).
