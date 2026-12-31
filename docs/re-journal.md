# RE journal — peculiarities and pitfalls

Chronological notes from reversing the MP and SP/ZM EBOOTs (TU13). Each entry: what happened, why, and
what to do about it.

## Container / loading

1. **Fake-signed SELF, plain ELF inside.** Key revision `0x8000`, segments neither compressed
   nor encrypted; the whole ELF sits at `0x900`. My first extractor read the segment-info
   offset from the wrong SCE extended-header field (`0x58` instead of `0x48`) and the sub-segments
   (TLS/PROC_PARAM/PRX_PARAM) use `encrypted=0` rather than `2` — both now handled.
2. **Section names and comment are zeroed.** Only PT_LOAD data survived the retail →
   fake-signed rebuild. Sections had to be named from type/flags/content.
3. **rea rejects the SELF and the PPC64 ELF** ("unsupported ELF architecture"); it only admits
   ELF32 EM_PPC, raw-binary does not offer PowerPC and the GameCube DOL lane would pick a 32-bit
   Gekko language (no `ld`/`std`/`rldicl`). Fix: rewrite the headers to ELF32 (segments stay
   byte-identical; PS3 addresses are 32-bit) and set `REA_GHIDRA_LANGUAGE_ID=PowerPC:BE:64:64-32addr`.
   rea also cannot open a Ghidra `.gpr` project.
4. **Ghidra does not follow PS3 `.opd`.** 4558 functions reachable only via descriptors
   (command handlers, builtins, threads) were missing and could not be decompiled. Fix: synthetic
   `.symtab` with one `STT_FUNC` per OPD/`bl` target.

## Code patterns

5. **Strings are not in the TOC.** Code materialises addresses with `lis`+`addi` (sign-extended
   low half: `lis r4,0x8f; addi r4,r4,-0x56d0` → `0x8EA930`). The TOC (`0xB576E8`) is small and
   mostly used for a few globals.
6. **Float args consume GPR slots** (see 02-abi-quirks). Argument recovery that ignored this
   assigned `flags`/`desc` to the wrong registers.
7. **Non-volatile float constants.** Dvar registration functions load float defaults into
   `f21..f31` once at the start; a short backward scan missed them (`cg_fov` showed no default).
   Fix: simulate each function forward once and snapshot at every call site.
8. **`li -1; clrldi 33` = `INT_MAX`.** Integer maxima are built with a rotate/mask, not `lis/ori`;
   the simulator needs real `rldicl` semantics (first version reported `g_speed` max as `-1`).
9. **Stale register tracking produces false xrefs.** The first scanner kept `lis` values after
   the register was overwritten by unrelated instructions (a `lfs` got annotated as `'ire_smoke'`).
   The shared `ppcsim.step()` now clears every destination register it does not model.
10. **Tail calls hide function starts.** Small wrappers end with `b target` instead of `bl`;
    deriving function starts only from `bl` targets merged neighbouring functions (the dvar
    domain-text function looked like part of `0x4C7BF0`). Ghidra's function list is merged in.
11. **Server commands use a stub.** Every server command is also registered in the client command
    list with an empty `blr` handler (`0x3996D8`); the real handler is in the server list.
12. **Script getters take `(argIndex, inst)`, errors take `(inst, ...)`**, and some functions
    exist twice (generic + instance-0 specialised, e.g. `Scr_Error` / `0x5D1F60`).
13. **Error strings start with `0x15`.** Messages passed to `Com_Error` carry a leading `\x15`
    byte; substring searches must not anchor at the start.
14. **No `Com_Printf` hub.** No function with many `(channel, fmt)` calls exists; console prints
    seem compiled out in retail. `0x474578` (83 callers, takes a time stamp and a lock) looks like an
    event/log recorder rather than `Com_Printf` — unresolved.
15. **`'\n'` breaks `isprintable()`**: the first search for `Cbuf_AddText` (commands end in a
    newline) returned nothing because of the printable-string filter.
16. **Tool name clash**: a helper named `dis.py` shadowed Python's `dis` module and broke
    `capstone`'s import chain — renamed to `disasm.py`.

## SP/ZM EBOOT

17. **One EBOOT for campaign and Zombies.** `EBOOT_SP_ZM.BIN` (`online_tu13_sp_`) contains
    both modes; ZM is selected at runtime (`zombiemode`). Hence one `sp_zm` target, no `zm` folder.
18. **Section indices shift.** SP/ZM has 32 sections instead of 31: an extra executable
    section after PRX_PARAM (`0xA222E8`, 0x1CC bytes) issues raw `sc` 0x1E0/0x1E1
    (`sys_prx_load_module`/`sys_prx_start_module`). That section is the SPRX loader patch of
    the database's EBOOT, not game code (54). Section names therefore live per target in
    `target.json`; bounds the tools need are read from the ELF section headers.
19. **Masked-code matching works across EBOOTs.** Masking `bl`/`b` targets, `lis` immediates,
    TOC-relative displacements and every instruction the scanner resolved to an absolute address
    makes 5300 functions byte-identical between MP and SP/ZM. Struct offsets are *not* masked,
    so functions touching `gentity_t`/`gclient_t` fall out of the exact pass — that is wanted.
20. **Call-graph propagation lies sometimes.** Pairing callees by call-site position mapped
    MP `Player_GetMethod` onto SP's `Actor_GetMethod` (same shape, both called from the same
    dispatcher). ~20% of `callee` matches disagree on strings; they are transferred as `guess`, and
    lookup functions are now seeded from the table they reference.
21. **Different struct sizes, same code.** `gentity_t` `0x2F8` → `0x34C`, `gclient_t`
    `0x2A38` → `0x1D30`, `gentity_t.client` `+0x144` → `+0x13C`, `ps.weapon` `u16` → `u8`.
    The quickest proof is the same tiny builtin (`getplayerangles`) disassembled in both EBOOTs.
22. **No `Dvar_RegisterInt64` in SP/ZM.** The register wrappers are laid out in the same order
    as MP, with a gap where int64 would be.
23. **MP's script-entity/vehicle method table is split in SP/ZM** (291 + 108 entries), and SP/ZM
    adds sentient (threat bias) and two CSC tables. A data scan for `{name, opd[, x]}` runs found
    them; matching alone would not have.
24. **Remote inspect commands in both EBOOTs.** A table `{name, opd, opd}` with `peek`,
    `checksum`, `procaddr`, `section`, `dvar`, `dir`, `upload`, `mount` — missed in the MP pass
    because its third word is an OPD, not a developer flag. `peek` takes `%x %x`; the dispatcher
    runs in the per-controller online frame next to the ban check. Likely backend-driven integrity
    checks.
25. **Main-menu terminal is native.** The CIA computer (`dir`, `cat`, `zork`, `doa`, `3arc`…)
    is a `{name, handler}` table in SP/ZM (`0xA56AD8`).
26. **A duplicate spawn entry.** `spawn_manager` appears twice in the SP/ZM spawn table.

## Forum offsets (cross-check)

27. **Forum lists are mostly right but mislabel neighbours.** Checking a pasted MP list against
    strings and call shapes: `HudElem_Alloc` was `G_FindConfigstringIndex`, `PlayerCmd_SayAll`
    and `SayTeam` were swapped (the handler passing mode 1 sits under `sayteam` in the table),
    and "`R_AddCmdDrawText`" was the inner `AddBaseDrawTextCmd`, which takes an extra `w` float
    and cursor arguments — calling it with the forum prototype shifts every float by one FPR.
28. **…and caught two of mine.** `G_Spawn` was `0x5B90F8` (inferred from the `spawn()` builtin's
    call order, `likely`) — the real one references `"G_Spawn: no free entities"`. `G_SetModel`
    was its caller. The SP/ZM copy inherited the wrong `G_Spawn` through matching. Lesson: an
    error string beats call-order inference; never mark the latter above `likely`.
29. **`G_CallSpawn` vs `G_CallSpawnEntity`.** The function that looks up the spawn table reads
    `ent->classname` (`+0x164`) — that is `G_CallSpawnEntity`; `G_CallSpawn` reads `"classname"`
    from the level spawn vars.
30. **Xbox 360 addresses look like PS3 ones.** A dvar dump with `0x837xxxxx` pointers is from the
    360 (`0x82…`/`0x83…` image base) — useless as addresses, but it carries the dvar descriptions
    the PS3 build stripped, so they are merged by name.

31. **Second forum batch.** The community GSC/CSC dump matches `builtins.csv` 1:1 (1324 entries),
    which independently confirms the table extraction; its group names revealed the helicopter
    and vehicle blocks inside MP's combined method table. The FPS toggle and the JM RPC both patch
    the branch at `0x466298` in the UI debug overlay; forum button code reads a misaligned `u32`
    at `gclient+0x271` — the real fields are `+0x2914`/`+0x28FC`. `Dvar_GetBool` takes a
    `dvar_t *`, not a name (forum prototype wrong); `Dvar_GetString` does take a name.

## Stats (MP)

32. **Stats buffer from `statSetByName`.** `Cmd_statSetByName_f` gets its buffer from
    `LiveStats_GetStatsBuffer(ctrl, kind, check)` (`0x6B1E98`), a switch over six kinds:
    `statsBuffers` (`0x208B600`) + `ctrl * 0x26694` holds four `0x996D`-byte buffers at `+0`
    (kind 0/1, the live stats), `+0x996D` (2), `+0x132DA` (3) and `+0x1CC47` (5, also returned for
    kind 0 while `xblive_basictraining` is set); kind 4 is the global `0x2137C40`. It then calls
    `DDL_MoveToPath(&statsDDLRootState, …, 2, {"PlayerStatsList", name})` and `DDL_SetInt`.
33. **DDL data starts at buffer `+0x28`.** Every DDL accessor in `0x5E4…–0x5E7…` adds `0x140`
    bits to the member offset, and `DDL_SetInt` sets `buffer[8] |= 1` (dirty) — a 0x28-byte header.
    Fields are read/written with `ldbrx`/`stdbrx`: bit-packed **little-endian**, so a 32-bit stat
    is byte-swapped relative to a plain PPU load. `kills` (`playerstatslist[105]`, DDL `0x8E01`)
    is at `0x208B600 + 0x28 + 0x8E01 = 0x2094429` — inside the forum's `0x2094xxx` range.
    Offsets from `data/mp/stats_ddl.txt` (dumped on a PS3 running v1.13, so it matches this
    EBOOT) are generated into `include/bo1_mp/stats.h`
    (`BO1_STATS_ADDR(ctrl, BO1_STATS_playerstatslist_kills)`). The DDL (`0x9824` bytes incl.
    header) fits the `0x996D` buffer.
34. **`0x46390` is `strcmp`, not `I_stricmp`.** It compares 8 bytes at a time with the
    `0x7F7F…` zero-byte trick and never folds case. The builtin lookups (`Scr_GetFunction`,
    `Player_GetMethod`, …) call it. The real `I_stricmp` is `0x4DD8C0`: it adds `0x20` to each byte
    in `'A'..'Z'` (`addi -0x41; cmplwi 0x19`) before comparing. `ClientCommand` (`0x2D6140`)
    matches `say`/`say_team`/`mr`/`callvote`/… with it, so `SAY` is chat as well.
39. **God mode / invisible custom classes are an invalid `body`.** Decoded from the
    unpacked IL of the CCAPI tool *Sakura Class Editor PS3* (`Class_Editor::button5_Click`).
    The button writes the single byte `0xC7` to `0x208B8F2 + n * 0x23` (MP custom class
    `n`, 0-based). `cacloadouts.customclass1.body` is DDL byte `0x2C9` bit 4 (DDL bit
    `0x164C`), 8 bits, so it straddles the high nibble of `0x208B8F1` and the low nibble of
    `0x208B8F2`. `head` follows 40 bits later (`0x1674`), and classes are 280 bits apart
    (`0x23` bytes). `prestigeclass1.body` is DDL byte `0x37C` bit 5 (`0x1BE5`), so the
    prestige classes are no longer nibble-aligned. In all 11 class dumps that ship with the
    tool, byte `0x208B8F2` is `0xC6` (body `0x62`); the tool's "Character" box writes body
    `0x62`–`0x66`. `0xC7` turns the low nibble 6 into 7, so body becomes **`0x72`**, which
    is not one of the body/head items. head is `0x61`, except `0x01` in class 3 of five
    dumps: the tool writes the primary as two whole bytes and clears the head's high nibble.
    That has no effect, because custom classes get `cac_head_type = get_default_head()`
    instead of the stats head.
    Stock `_class.gsc` (PC raw) reads it in `getCacDataGroup` with
    `getdstat("CacLoadouts", class, "body")`. The range is only checked by `assert`, then
    `level.tbl_armor[body]` (filled from the statsTable rows of group `body`/`head`) is
    undefined. `self.cac_body_type` is set from it when the loadout is given, and every
    `_armor.gsc` lookup (`armor_bullet`, `mobility`, `set_player_model`) indexes
    `level.cac_attributes[...][cac_body_type]`. The god mode (no damage) or invisible
    (no model) effect follows from that **(inferred from the scripts, not traced on a
    console)**. The host reads the *client's* stats it got over the network
    (`SV_ReceiveStats` → `client + 0x5A4F8`, read back by `getdstat`, see
    [mp/05-network.md](mp/05-network.md#client-stats-on-the-host)). The host doesn't check the
    buffer's CRC (`DDL_ValidateBuffer` only checks the version, see 44), so the host can check
    and fix the value there: `body` of custom class `n`
    is at buffer bit `0x140 + 0x164C + n * 280`.
    Other writes of the same tool: Save/Load Classes reads or writes `0xC0` bytes at
    `0x208B8E0` (the 5 MP custom classes start at offset `0x11` of that block). "FFA TAC"
    writes `C4 04` at `0x208B8F7` (primary = `0x4C`, the tactical insertion). Its Combat
    Training addresses (`0x20A8538 + n * 0x23`) are unverified.
44. **Stats buffer header.** Found by scanning all 256 `LiveStats_GetStatsBuffer(Ptr)` call
    sites for accesses below `+0x28`, plus `DDL_ValidateBuffer`. The layout of the `0x28`-byte
    header:
    - `+0` **CRC-32** of `buf + 4`, `0x9964` bytes, stored big-endian. `Crc32` (`0x5598D0`)
      builds its table from `0xEDB88320` on first use; `0x69F110` calls it with seed 0.
      `LiveStats_UploadStats` (`0x6B97D8`) clears the dirty bit, recalculates the CRC and
      then starts the task with size `0x9968`. If the task can't be created, it sets the
      dirty bit again. The stats resets (`0x6A7D68`, `0x6A9D10`) also write it.
      `LiveStats_ValidateChecksum` (`0x69F900`) recalculates and compares the 4 bytes. It is
      only called for the fetched buffers of kind 5 (`0x6B2810`, after `popup_gettingdata`)
      and kind 2 (`0x6B9DC0`, `0x6BA498`), never for the live kind 0 buffer. So a stale CRC in
      the live buffer is fixed by the next upload.
    - `+4` **DDL version** (u32). `DDL_ValidateBuffer` copies the header out (`0x5E7A10`,
      written back by `0x5E7B58`). If the version is 0, it zeroes the buffer and stores
      `def->version`; any other value that doesn't match is an error.
    - `+8` **flags**. Bit 0 is dirty (`DDL_SetInt` sets it, the upload clears it). The stats
      reset `0x6A7D68` sets bit 2 and then clears bits 0–1; their meaning is unknown.
    - `+9..+0x27`: no access found. `0x6AC440` (the `MPUI_STATSERROR` path) zeroes all
      `0x28` bytes.
    - **Present byte**: `+0x996B`, behind the `0x9968` bytes of the buffer. `0x6B2278` reads it for
      kind 0, `0x6B22B0` for any kind. The download callbacks set it (kind 5: `0x6B2810` and
      `0x6B2428`; kind 1: `0x6BA498` and `0x6B2530`), a PSN sign-in clears it (`0x6B2780`, called by
      `0x693E08`).
    - **Second callback = no stats on the server**: `0x6B4098` calls it (`+0x104` of the file info)
      only if the error at `+0x10` is 1000 (`0x3E8`). With `+0xF2` set, as `0x6B8B50` and `0x6BADB8`
      do, it creates new stats (`0x6A7D68`, `0x6A9D10`); `0x6B0F50` opens
      `stats_notfound_error_popup` on the same byte. No callback was found for other errors, so the
      present byte stays 0 then. `0x6A7D68` returns early for a guest or a signed out user, which
      leaves the present byte set on stats that weren't created.
    - **CRC valid** (`+0x9968`): result of `0x69F900` after a download, a stats reset writes it through
      `0x6B2390`. **DDL valid** (`+0x996A`): set by `0x6B2640` once `DDL_ValidateBuffer` accepted the
      buffer, cleared by all four download callbacks, read by `0x6B22E8`.
    - **When a buffer is uploaded**: `0x6BC150` runs per controller (`uploadStats` calls it for all
      four). It needs state 2 in the sign-in info (`0x68BF00`), the online state (`0x68CD78`) and the
      present byte of kinds 1 and 5 (`0x6B3440`). Then `0x6B9B70` (kind 1) and `0x6B9990` (kind 5)
      check their own present byte, CRC valid, DDL valid and the dirty bit and tail-call
      `LiveStats_UploadStats`. So an empty buffer that is marked dirty before the download isn't
      uploaded.
    `STATS_VERSION` is not in the header: it is the DDL field `PlayerStatsList.STATS_VERSION`
    (`0x6A7FD0`, `0x6B2914`, compared with the dvar at `0x2057030`). All static only.

## HEN

35. **HEN files are retail-signed.** The HEN EBOOT and InfinityOps are compressed and encrypted
    (key revision 4), so `self2elf.py` rejects them. `rpcs3 --decrypt` decrypts them without separate keys. The
    decrypted EBOOT differs from the CFW one only in `sys_process_param.sdk_version`, and the SPRX code is
    identical (see [00-self-format.md](00-self-format.md#cfw-and-hen-builds)).

## Networking (MP)

36. **NetMsg lobby dispatch is name-keyed.** `NetMsg_Dispatch` (`0x203AD8`) walks
    `netMsgHandlerList` (`0xB31AF0`), a NUL-terminated array of `{const char *name,
    void **opd}` pairs, comparing the incoming message name (from `name+1`) against
    each with `I_stricmp` (case-insensitive), then calls the matched handler through
    its OPD descriptor via `bctrl`; an unregistered name is ignored (returns 0).
    There is **no numeric packet index** into the table, so no index-OOB /
    function-pointer hijack at the dispatch level. The handler names come from
    `builtins.csv` (the `NetMsg_` prefix default). The `opd` pointers land in the
    `.opd`-style descriptor region around `0xB47…`, where each descriptor is
    `{code_ptr, toc}` and `toc == 0xB576E8` (= `elf.toc`) for every entry — so the
    shared second word in those descriptors is just the module TOC, not a flag.

37. **`MSG_ReadString` (`0x3B1008`) and `MSG_ReadData` (`0x3B0230`) are bounded.**
    `MSG_ReadString(msg, out, size)` consumes bytes (advancing `msg->readcount`,
    limited by `msg->cursize`) and stores into `out` only while the written count is
    `< size`, then NUL-terminates. `MSG_ReadData(msg, dest, len)` checks
    `msg->readcount + len <= msg->cursize` (split messages use `splitSize` +0x18)
    before copying `len` bytes; it is source-bounded only, so dest safety rests on
    the caller's `len` (the NetMsg callers all pass constants, e.g. `8`/`0x24`).
    These are the readers behind the reliable-command and `NetMsg_*` string fields;
    they resolve part of the "MSG reads under-identified" open question (bit-level
    `MSG_ReadBits`/`MSG_WriteBits` are still pattern-based).

38. **Reliable client-command path.** `SV_ClientCommand` (`0x3E47B8`) reads the
    reliable sequence (`MSG_ReadBits`) and the command string (`MSG_ReadString` into
    a `0x400` stack buffer), drops stale/gapped sequences against
    `cl->reliableSequence` (`+0x5170`, `EXE_LOSTRELIABLECOMMANDS`), then
    `SV_ExecuteClientCommand` (`0x3E1B60`) tokenizes and walks the `svcmds` table
    (`0xB5DDA4`, first entry `"userinfo"`); a match is called via its function
    pointer, otherwise it falls through to game `ClientCommand` (`0x2D6140`).

40. **Stats packets after the mask is complete.** `SV_ReceiveStats` doesn't test the mask
    against `0x1FFFFFFFF`: it skips the packet only if the bits `0..count - 1` are all set,
    with `count` the second byte of the packet. A client that sends a count above 33 can
    overwrite any chunk `<= 0x20` after the host has checked or changed the buffer. A new
    client never inherits the old mask, `SV_DirectConnect` memsets the whole `client_t`
    (`0x3E66D4`).

## Freezes from other consoles (MP)

Found while building a host-side filter (Silinium's anti-freeze). The "Freeze PS3" options
of RTM tools use these.

41. **Two server commands index tables unchecked.** `CG_ServerCommand` (`0x164BB8`) passes
    `strtol(argv1, NULL, 10)` of `C <n>` to `BG_GetWeaponDef` (`0xC0A98`), which indexes
    `bg_weaponDefs` (`0xBD877C`) without a bounds check (the bound is `BG_GetNumWeapons`).
    A host sends `C 2026` or `C 44444444444` with `SV_GameSendServerCommand`. Configstrings
    (`d <index> <value>`) only get a `Com_Error` above `0xAC1` in
    `CL_CGameNeedsServerCommand` (`0x1A6F00`). That function tokenizes with
    `Cmd_TokenizeString` (`0x39B538`); for `d` it ends that and tokenizes again with
    `Cmd_TokenizeStringWithLimit(text, 3)` (`0x39B828`). `CG_ExecuteNewServerCommands`
    only calls `Cmd_EndTokenizedString` (`0x39A150`) when it returned 1. A filter that reads
    argv there has to tokenize the same way, or it checks a different argv than the game.
    More unchecked commands in `CG_ServerCommand`:
    - `a <n>` (`0x165BEC`, select weapon) passes `strtol(argv1)` to `0x198330`, which calls
      `BG_GetWeaponDef` first. Seen on a client: a host sent index -1, `bg_weaponDefs[-1]` is
      `bg_lastParsedWeaponIndex` (`0x6A9`), the crash's DAR was `0x6B1` (`+0x8`). The game sends
      it itself from `0x375500`. Index 0 is safe: entry 0 is the weapon "none" from
      `DB_FindXAssetHeader` (`0xC1ED0`), only set by `0xC0E98` and `0xC0EF8`, which read from it
      right away. In a match it is set in `CG_RegisterGraphics` (`0x11D688`) or `G_InitGame`
      (`0x377194`); the reset `0xC0CD8` only clears the count.
    - `j <id> <drawType> <6 floats>` (`0x165C5C`) goes to `0x28BCA8`, which indexes the dynamic
      entity lists `0x1455C88` / `0x1455C98` (`+ drawType * 4`) with both numbers and writes to
      the entry. The id is cut to 16 bits, the counts are `uint16_t` at `0x1455C7E`
      (`0x293AD8`): two for the client lists, probably followed by two for the server (inferred
      from the 10 bytes up to `0x1455C88`, no direct access to them found). The floats are a
      position and a direction. For a breakable they go through `0x294228` and `0x293E30` to
      `0x542988`, which normalizes the direction and applies an impulse, without a check for NaN
      or the size; whether bad values crash is unverified. A zero direction is safe: at length 0
      the `fsel` at `0x542A3C` divides by 1.0 (`0x9289C0`) instead. Static only, no sender was
      found in the EBOOT, but a host sent an invalid one to a client.
    - Looked through without finding a write indexed by the host's numbers: the subcommands of `[`
      (`0x165B3C`) and what `d` runs in `0x164530`. Not every function they call was followed.
    - `x`, `y` and `z` carry a long configstring in parts. `CL_CGameNeedsServerCommand` joins them in
      the buffer `0xCF7FD0` to a `d` and runs that itself, so a filter on the text of `d` misses it.
42. **Text icons carry a raw `Material *`.** A text icon is 8 bytes: `^`, type, width,
    height, `Material *`. The game builds them itself with a pointer into its own memory.
    The backend draw loop (`RB_DrawText`, `0x798490`) only takes types 1 and 2
    (`(b - 1) & 0xFF <= 1` at `0x799014`) and uses the pointer as is. Sent from another
    console (chat, a player name), the bytes after `^\x01` become a pointer to garbage,
    e.g. `^\x01xx\x12gfx_snow_sheet;` gives `0x12676678`, and every console that draws the text
    freezes. Routes: chat; a name in the userinfo, which the host stores
    (`SV_UserinfoChanged` `0x3E49D0`, `ClientUserinfoChanged` `0x2C2AE8` via `SV_GetUserinfo`
    `0x3EAB20`) and sends on to every client; in the lobby the host sends every member's name
    and clan tag on in `partystate` (`Party_WriteMembers` `0x204820`). The draw loop is only
    reached through render command 16 (`rb_renderCommandTable` `0xB446B0`, handler
    `0x79AB78`), which only `AddBaseDrawTextCmd` (`0x7538E8`) and `R_AddCmdDrawConsoleText`
    (`0x7533C0`) build. The other icon parsers (text width in `0x734A50`, the message window
    copy in `0x1AEAE0`) don't read the pointer. The kill feed (`CG_Obituary`, `0x1B0CD8`)
    stores the pointer as is.
43. **A real icon's `Material *` has a 0 high byte.** Materials live in the type 6 XAsset
    pool (`g_assetPools[6]` = `0xDD8C68`, eboot BSS). A filter can look a pointer up without
    `Material_RegisterHandle`, which would create a default entry for a missing name and
    wait for zone loads: `DB_FindXAssetHeader` (`0x2601A0`) hashes the name mod 30000 into
    `db_hashTable` (`0xF3E97C`, u16 entry indices, 0 ends a chain) over
    `g_assetEntryPool` (`0xEC8C74`, 16-byte `XAssetEntry`, next in chain at `+0xA`). Every
    zone load and unload goes through `DB_LoadXAssets` (`0x2615C0`). The unload runs on the
    calling thread before the load is handed off: a loop over the loaded zones calls the
    zone free `0x25E2C8` (no other caller) for each zone matching `freeFlags`, under
    critical section `0x44`. Only then are the names queued and the DB thread signaled
    (`0x3D4410`, `0x3D3FD8`, `0x3D6388`, no other caller). `sync` only selects the wait at
    the end. A cache of looked-up pointers therefore has to be cleared in a
    `DB_LoadXAssets` hook.

## Variable zoom (MP)

Found while making Silinium keep the zoom level across respawns.

45. **The zoom level is per weapon in the playerState.** `PM_UpdateVariableZoom` (`0xAD7E0`,
    only caller `0xB7AC0` in the Pmove path) runs on the server and for the cgame
    prediction. On the zoom button (bit `0x20000000` of `pm->cmd.buttons`) while in ADS it
    looks the current weapon (`ps + 0x144`) up in `ps.heldWeapons` (`ps + 0x1D8`, 15
    entries of `0x1C`, weapon index at `+0x0`) and cycles `zoomLevel` at `+0x10` (0..2,
    `(level + 1) % 3` with `cg_adsZoomToggleStyle` = rotate). The change is latched by
    `ps + 0x5A4` and debounced by 40 ms against `ps + 0x5A0`. With
    `cg_useWeaponBasedVariableZoom` 0 it increments `ps + 0x59C` instead. `CG_CalcFov`
    (`0xD2FC0`) picks `adsZoomFov1/2/3` by that level. The spawn clears the playerState and
    the loadout GSC gives the weapons again through `PlayerCmd_giveweapon` →
    `G_GivePlayerWeapon` (`0x377208`), so the level resets to 0 every life. A host can
    write it back into the slot after `G_GivePlayerWeapon` returns.

## Game init (MP)

46. **`G_InitGame` takes five arguments, not four.** The only caller (`0x3E8AC0`) passes
    r3–r7 and the prolog saves r7 (`mr r31,r7`). Arg 4 (r6) != 0 calls `G_RegisterDvars`
    (`0x2ECBF0`), so it is `registerDvars`, not `savepersist`. Arg 5 (r7) != 0 calls
    `0x300DC8` with a pointer to it, likely the savegame load (names inferred). A hook
    declared with four arguments does not pass r7 on, so the original gets whatever the
    hook left in r7. In Silinium's Variable Zoom hook that sent every MP map start to that
    path, and the game failed with "Unable to read game data … wrong version".

## Client limit (MP)

47. **Max players (18) is compiled in.** The question was whether a host can force 24 or
    more players. The dvar maxima (`com_maxclients`, `party_maxplayers*`,
    `sv_privateClients*`, all 18) could be patched, but `g_clients` is a static
    `gclient_t[18]`: `G_InitGame` walks it with the end pointer `0x13C48B8`
    (`0x2EF7FC` / `0x2EF800`), and the next game globals start right there with their own
    refs (`0x2EB5B0`, `0x2F1B3C`, `0x2F2D10`, …). This settles the count that was inferred
    from `party_maxplayers` before. Likewise `0x1369290` = `g_entities + 1024 * 0x2F8` has
    its own refs from `G_InitGame` (`0x2EEFB8` stores it to `level + 0x2C`), so
    `MAX_GENTITIES` is likely 1024. Only `svs.clients` is sized at runtime
    (`SV_AllocClients` `0x3EB7D8`). Players are entities `0..17`, `CL_RelayPacket` checks
    `<= 0x11`, and the party, cgame and netcode most likely carry 18-entry arrays too (not
    checked one by one). Going above 18 would need every such array moved and every bound
    patched, on all consoles in the lobby. Not worth it; Silinium's Max Players stays at 18.

## UAV Shows Ghost (MP)

Found while making Silinium show Ghost players on the UAV.

48. **The Ghost check of the UAV is on the client.** `0xEBC28` updates one compass actor
    (enemy dot) per radar type. Its caller `0xEC290` runs for each player entity of the
    snapshot and copies the client's 64-bit perk mask (`cg + 0x5DB3C + clientNum * 0x5D0`)
    to `actor + 0x3C`. The other callers `0xEC788`, `0xECBC8` and `0xECDC0` write the same
    actor array (including `actor + 0x3C`) and seem to add event pings (`actor + 0x24` =
    time + duration, unverified); they all go through `0xEBC28`, so a patch there covers
    them too. Bit 25 of the mask is `specialty_gpsjammer` (index in the
    perk name table at `0xB30B0C`). The UAV sweep skips the ping update of a player with
    that bit; the branch is at `0xEC264` (`bne cr1`, `0x4086FB84`). The other perk checks of
    `0xEBC28` are separate: bit 33 `specialty_nomotionsensor` at `0xEBFA8`, bit 38
    `specialty_quieter` behind a distance check at `0xEC218`. The Blackbird check at
    `0xEBE5C` only runs while `perk_blackbirdShowsGpsJammer` is 0 (default 1), so the
    Blackbird shows Ghost players anyway. The check is on the client: the snapshot carries
    the position of a Ghost player anyway (static, unverified on console).

    `0xEB4F8`, called from `0xEB938` while the UAV flag at `cg + 0x4F448` is set, loops over
    all clients, writes the same actor array and has its own Ghost check on the UAV sweep, on
    the same perk mask (branch at `0xEB8B8`, `bne cr7`, `0x409EFF48`). It seems to handle the
    clients outside the snapshot (unverified). It takes the ping position from `actor + 4` /
    `+ 8` (`0xEB7AC`–`0xEB7C8`), which it does not write itself. No writer of that position
    for players outside the snapshot was found statically.

## Max players per match (MP)

Found while making Silinium's Max Players apply without waiting for the next map.

49. **The match start fixes the player count, the party check reads it live.** The playlist
    rule string (`party_maxplayers N`) only runs in `Playlist_SetRotationEntry`
    (`0x440910`, `0x440FD8` → `0x39D010`), so a new rule shows up only with the next
    rotation. The lobby UI does not read the dvar: it shows the string dvars
    `party_lobbyPlayerCount` / `party_partyPlayerCount` (`dvarString` in the menus), which
    `Party_UpdatePlayerCountStrings` (`0x21B278`) builds from `party_playerCount` and
    `party_maxplayers`, only when `Party_UpdateState`, `Party_SendPartyState` or a join or
    leave calls it (seen on the console: the dvar was 6, the lobby still showed 12). Setting the dvar
    works at once: `NetMsg_memberJoin` checks the member count against it (`0x213608`), and
    `Party_SendPartyState` sends `party_maxplayers - privateSlots` and `privateSlots`
    (`0x2092D8`–`0x2092FC`), from which a member sets its own dvar (`0x1FFAE8`, party
    `+0x5664` / `+0x5660`). In a public online game the member then runs its own playlist
    rules through `0x440910` (`0x200A14`, after `0x1FFAE8` in the same handler). The online
    stock rules set `party_maxplayers` themselves (logged on the console: 6, 8, 12 or 18,
    e.g. `party_minplayers 6;party_maxplayers 12;...`), yet a member in a public lobby keeps
    the host's value (seen on two consoles: Max Players counted 12 → 1, one change per step,
    the member's lobby followed). Why its rules at `0x200A14` don't set it back is not traced;
    ring index `0xFF` or the check at `0x200874` (`0x6ABB18 > 3`, which skips the ring path)
    are guesses. At the match start it does run them: `NetMsg_go` calls `0x440910` with the
    rotation index (`0x1F5348`), and the member is back at its stock maximum (seen on the
    console: 18 in the lobby, 12 after the start, with more than 12 players in the match). Only
    its display (e.g. `MPUI_PLAYERSRATIO_CAPS` in the team menu); the limit is the host's
    `sv_maxclients`. `0x440910` runs three command sources: `exec
    default_xboxlive.cfg` and a string of the gametype entry (`0x18976A8 + gt * 0x34 + 0x28`)
    through `0x39C880` (`0x440F30`, `0x440F60`, queued, likely `Cbuf_AddText`), then the
    playlist rules at once (`0x440FDC`). Wager matches take `0x441340` and rejoin at
    `0x440F74`. In a host test the dvar kept Silinium's value, so the cfg and the gametype
    string do not seem to set it (no rotation was watched, unverified). The playlist int at
    `+0x68` of `playlistTable` is the `maxparty` key (parser `0x445CD0`, read only by
    `Playlist_GetMaxPartySize` `0x43F398`), not the player limit.
    At match start the host's `0x206480` sets `sv_maxclients` (`0x14B4A88`, the
    `com_maxclients` dvar) to `party_maxplayers` (`0x2066A0`–`0x2066B0`). `SV_DirectConnect`
    rejects with `EXE_SERVERISFULL` against it (`0x3E7030`) and the server loops run up to
    it. `G_InitGame` copies it into `level.maxclients` (`level + 0x44`, `0x2EEF8C`) and
    links `g_entities[i].client` (`+0x144`) only for `i < level.maxclients`
    (`0x2EEFD0` ff.). `level + 0xC` starts at 30 (`0x2EF188`), likely the first entity
    `G_Spawn` hands out (unverified). `svs.clients` gets 18 slots
    (the init paths pass 18 at `0x1C7114` / `0x1CF024`, not traced to the end). The
    matchmaking session slots come from `party_maxplayers` through `0x20C980` at session
    creation and match start (`0x1D2100`, `0x1F7260`), not on a later dvar change.
    So in a running match `party_maxplayers` can be lowered (limits joins) and raised back
    up to `sv_maxclients`. Above that would need `sv_maxclients`, `level.maxclients`, the
    gclient links, the session slots and the cgame of every client changed mid-match; Silinium
    doesn't, the value applies from the next map.

## Thread-local buffers (MP)

Found from a Silinium crash when Max Players called `Dvar_SetInt` on its own menu thread.

50. **`va()` needs a game thread.** `va` (`0x4DB3D8`) takes its rotating buffer from
    `Sys_GetValue` (`bl` at `0x4DB418`), which reads a slot table through the thread pointer
    (`r13 - 0x6E94`, `0x3D2C40`). A thread a PRX creates has no such table: the pointer is
    0 and the load at `0x3D2C58` faults (Data Storage, DAR `0x4` for index 1). Seen from
    `Dvar_SetInt` (`0x4CB9F0`) → `Dvar_SetVariant` → `Dvar_ValueToString` (`0x4C860C`) →
    `va`, so the dvar setters (and everything else that formats with `va`) only work on
    game threads. A module has to queue such calls for a hook on the main thread.

## Voice chat and runtime module loads

Found for Silinium's voice chat removal, which skips both runtime module loads below to free
their memory. Addresses are MP; the SP/ZM ones are in `data/sp_zm`.

51. **Voice runs off one flag and loads libvoice once at boot.** `Voice_Init` (`0x56ADF0`,
    ZM `0x37F118`) runs once from `Com_Init` (`bl` at `0x3A265C`): it loads libvoice through
    `Sys_LoadSysModule(0x46)` (`0x56AE48`), sets up the cellVoice ports, stores 0 to
    `voiceDisabled` (`0x1B29451`, `0x56AEF8`) and sets `voiceInitialized` (`0x1B29450`) as its
    last store; that byte guards `Voice_Shutdown` (`0x56A750`). While `voiceDisabled` is set,
    the mic read (`0x56B3F8`) and the incoming voice (`0x56AA80`) are skipped, and every frame
    `Voice_CheckChatRestriction` (`0x56ABF8`) shows XBOXLIVE_VOICECHATRESTRICTED once per
    session when `menu_xboxlive` is open (seen on console). Everything else writes the flag
    through `Voice_SetDisabled` (`0x56A450`, leaf: lis / stb / blr): StartServer, `0x435E34`,
    `0x68E4EC` and the PSN chat restriction at `0x26D218`. Silinium skips the load (`li r3,0`),
    makes the 12 cellVoice stubs return 0, keeps the flag at 1 (setter `blr`, init store
    `nop`; with it cleared the mic read would send the stubbed port's 0xFF bytes of
    uninitialized data) and branches past the popup. The init then runs on against the stubs.
52. **cellRec loads at boot, recording looks unreachable.** `Rec_Init` (`0x567390`), called
    from `main` (`0x566150`) right after the `Com_Init` path, registers `recordvid` and
    tail-calls `Sys_LoadSysModule(0x35)` (`0x5673D0`). Every cellRec call is guarded by
    `recActive` (`0x1B28A08`), a BSS byte that only `Rec_Callback` (`0x5678A0`) writes, with 0;
    no store of a 1 was found (a store through an unresolved base register would be missed).
    ZM imports no cellRec.
53. **Runtime module loads take what is left of the game's memory.** `Sys_LoadSysModule`
    (`0x565718`) fails with ENOMEM (`0x80010004` in the log) when a module doesn't fit.
    Measured on console in MP with a 4-page Silinium (2 text + 2 data pages of 64 KB):
    libvoice and cellRec take 128 kB each and only one of them fit, so the cellRec load always
    failed; one module page more made the libvoice load fail too, and the game then crashed
    in its voice code (`0x56B3F8`, `0x56B4EC`). With both loads skipped, 248 kB stay free in
    the main menu; 1, 2 and 3 extra module pages still booted with 184, 116 and 56 kB left.
    Not measured: ZM, a match, the store's NP commerce module (`0x44`, loaded at `0x678080`).
54. **A loader EBOOT starts its SPRX before `main`.** `_start` calls `main` (`0x565B30`, ZM
    `0x379F08`) at `0x104D4`. In the SP/ZM ELF of this database that `bl` goes to
    `0xA222E8` instead, the SPRX loader patch (correcting 18: that section is not game code).
    The stub loads the SPRX whose path is at `0xA223B4` (`sc 0x1E0`), starts it (`sc 0x1E1`),
    calls its start entry (`bctrl` at `0xA22378`) and tail-branches to `main`. So a module's
    `module_start` runs on the main thread before any game code. Work done there is ahead of
    `Com_Init` on every boot; a thread it creates races the main thread (Silinium's launcher
    thread, which polls the module list once a second, ran the voice removal before it moved
    into `module_start`).

## Map vote and host migration (MP)

Traced for Silinium's map vote fixes. All of it is static, nothing was seen on a console. How it
works is described in `docs/mp/05-network.md`.

55. **The map draw is predictable at the end of a bag and ignores map packs as a last resort.**
    `Playlist_PickRotationEntry` (`0x441930`) refills the tickets only when no allowed entry has
    one left, so the last entry of a bag is known in advance. If no other entry is allowed it
    returns entry 0, even if someone lacks that map. Random only leaves out the current entry
    (Next), it can draw Previous. One map offered with two gametypes is not a bug.
56. **`party_vetoPercentRequired` is dead.** It is registered (`0x1E90E8`) but never read, the
    option with the most votes wins (`0x203C38`). `party_vetoPassed` never becomes 1 either, its source
    `+0x56E4` is always 0.
57. **A new host counts a decided vote again.** `Party_BecomeHost` (`0x1EC228`) opens the vote
    (`0x1E882C`) and falls back to state `0x20` when the countdown was running, so the next
    countdown counts again. The clients still hold their votes and send them again after 200 ms, so
    clearing them on the host doesn't help. With random or previous the map changes twice.
58. **A new host doesn't draw a map.** `Party_NextRotationMap` (`0x1F0268`) is only called at the
    lobby's creation (`0x1F03D8`) and at the lobby start as host (`0x1F18FC`). If the host leaves
    after a match before its new ring reached the members, the new host offers the map just played
    as Next.
59. **Some lobbies stay without a map vote after a migration, cause unknown.** Reported by a
    player. The two candidates are in `05-network.md`; Silinium logs the party state to tell them
    apart.
60. **Every new lobby looks for a better host once.** `+0x56EA` is 1 from the creation on
    (`0x20CFCC`), so an unmodded player with a better connection takes the lobby over before the
    first countdown. The nominee comparison has a preferred flag that the game never sets.
    Silinium's Force Host clears the first and uses the second (not seen on a console yet).

## Zombies host menu

61. **Most of what MP's host menu needs has a match in SP/ZM.** Functions were matched by their
    code and call graph, then the struct offsets read from the matched pairs (party `0x1028`
    instead of `0x11B0` and so on). Two first results were wrong: `Party_BanName` seemed to have
    no match, but the `banClient` body calls it (`0x4C2948` → `0x4FA1B0`), and `0x407150`, listed
    as a debug overlay, is `Menu_PaintAll` with the same two callers as in MP (the MP row had the
    same wrong name). `ClientEndFrame` and the playlist rule table are not located.
62. **`cl_ingame` doesn't mean a match in SP/ZM.** The main menu is the level `frontend`, see
    [07-zombies.md](sp_zm/07-zombies.md#the-main-menu-is-a-level). Everything in 61 and 62 is
    static analysis, not seen on a console.
63. **`clientinfo_t` can't tell who is in a match in SP/ZM.** `CG_SetNextSnap` (`0x554888`) copies
    the snapshot's clients into it, but no clearing of a client who left was found. The current
    snapshot's client array tells who is there, the client info has the name. Both exist on every
    client, unlike the server's client table. Static analysis, not seen on a console.

## Precam animations (MP)

64. **`cg_nopredict` shows the killcam's weapon animations because snapshots skip states.** The dvar
    is read by `CG_PredictPlayerState` (`0x136D00`) and the lagometer (`0xF6CD0`) only. With it the
    whole predicted playerState comes from `CG_InterpolatePlayerState` (`0x1361C8`), as in the
    killcam, hence the input lag. `CG_RunViewmodelAnims` (`0x19D120`) starts an animation when
    `ps.weapAnim` (`+0x558`) differs from the last one played (bit `0x400` flips with every start).
    A snapshot only has the state at the end of a server frame, so what starts and ends within one
    is never played. Silinium's Precam Animations swaps in the snapshot's weapon fields for that
    call only. Found statically; the hook and the swap work on a console, the names are inferred.

65. **A packet fragment with a negative length crashes the host.** A host's server thread faulted
    in `memcpy` (`0x3F138`, SRR0 `0x3F410`) called from `Netchan_Process` (`0x3C7C18`, LR
    `0x3C83A0`): r5 was `0xFEF2158D` after ~17 MB, so the length was about -9. The fragment header
    is index and count (bytes), fragment size and length (shorts, `MSG_ReadShort` sign-extends),
    and the copy to `fragmentBuffer + index * fragSize` is not checked against anything. Only the
    reassembly checks the total against `msg->maxsize`, but writes 4 bytes more. The second header
    byte is the index of the last fragment, not a count. The received mask has 128 bits, an index
    of 128..255 sets bits past it. `0x3B0008` reads 4 aligned bytes, it is `MSG_ReadLong`, not
    `MSG_ReadBits`. The ack path (bit 29, `0x3C80F4`) reads four mask words from the packet and ORs
    them into `+0xD0..+0xDC`, no index. A fragment older than the message being reassembled
    (`+0x28`) doesn't reset anything: it is copied into the newer message. Silinium's Anti-Freeze
    drops bad fragments and, without a report, older ones. A fragmented `Netchan_Transmit` clears
    the mask and the total together (`0x3C8928`), and the server's message has `maxsize` 0x10000
    (`0x39FB6C`), so an honest sender never fails the reassembly size check on the host.

## Host migration trigger (MP)

66. **A member can't start an in-game host migration.** In a match a migration is started only by
    `hostmigration_start` → `SV_Cmd_hostmigration_start_f` (`0x3E02C8`) → `SV_MigrationStart`
    (`0x3F2AF8`), or by the lagging-host path in `SV_ServerThread`. `hostmigration_start` is a local
    command (`Cmd_AddServerCommand`, list `0x14648B0`), reachable only through `Cbuf_AddText`, not over
    the net. A networked client command runs `SV_ClientCommand` (`0x3E47B8`) → `SV_ExecuteClientCommand`
    (`0x3E1B60`); its `svcmds` whitelist (`0xB5DDA4`) holds only `userinfo` and `disconnect`, and the
    fall-through game `ClientCommand` (`0x2D6140`) handles only
    `say/say_team/mr/follownext/followprev/where/callvote/vote/spawndebug_*` — no migration, no migrate
    vote. The in-game migration messages (`mstart` …, table `0xB31910`) flow host → clients. The lag path
    marks a server frame only when more than 2 clients are active **and** a strict majority lags
    (`r4 > r3` at `0x3F031C`; the per-client field `~client + 0x4FCD0` vs. a threshold `+0x18`, both
    unverified), so a single member can't force it — it needs a lagging majority, and a member can only make itself
    count as lagged. The member-reachable packet bugs (e.g. the unchecked `Netchan_Process` fragment copy,
    65) crash the host rather than call `SV_MigrationStart`; a crashed in-game host goes unreachable,
    after which a public match migrates and otherwise ends. The only clean trigger is host-side: the
    command, or the GSC builtin `starthostmigration` (`0x308848`, just `Cbuf_AddText`). Traced statically,
    not seen on a console.

## Dvar formatting crash (MP)

67. **A string dvar with a garbage value crashes the host in a menu.** A host's main thread froze
    in `strlen` (`0x3F190`, DAR `0x875CD2DC`) while a client spammed chat with text icons (Silinium's
    Anti-Freeze dropped those, so they are not the cause). Path from the stack walk of the core dump:
    `Menu_PaintAll` → `0x464B98` / `0x462CF0` → `0x49E280`, a menu expression function
    (`dvarInt`, name inferred: it looks the dvar up through `0x4C6B68`, reads int/enum types
    directly and others via `0x4C4880` + `strtol`) → `0x4C4880` (`Dvar_DisplayableValue`, name
    inferred), which loads `dvar->current` into r4/r5 and tail-calls `Dvar_ValueToString`
    (`0x4C45D0`). For a string dvar (type 7, `0x4C4758`) that returns `va("%s", value.string)`
    with no check, not even for NULL; `vsnprintf` faults in `strlen`. `DvarValue` is passed by
    value, the string is the high word of r4. The core dump (`/dev_hdd0/game_debug`) held only the
    main thread's stack (`0xD0001000`, size `0x18000`); a saved register held `0x01921A00`,
    `s_dvarPool[1811]`. Which dvar that is and who wrote the pointer is unknown. Silinium's
    Anti-Freeze now hooks `Dvar_ValueToString`, reads such a value as `""` and logs the dvar's name.

## Drawing over players (MP)

68. **What a 2D overlay needs to draw on players.** Found statically, then confirmed by drawing with it
    on a console at 720p and 1080p and in split screen; lower resolutions are untested. `Menu_PaintAll`
    is called in a match at `0xF25EC`, in the 2D function `0xF1D08` that also leads to
    `CG_DrawOverheadNames`, so the refdef and the poses there are those of the frame.
    - **Projection** (`0xF3D84` ff.): with `d = pos - vieworg`,
      `x = (1 - d·left / (tanHalfFovX * d·forward)) * width / 2`, the same with up, tanHalfFovY and
      the height for y. The refdef is at `cg + 0x41A00`: size `+0x8`/`+0xC`, tangents
      `+0x24`/`+0x28`, vieworg `+0x30`, axes (forward, left, up) `+0x40`.
    - **Entities**: `*0xC3DFC0`, stride `0x31C`. Those in the current snapshot are listed at
      `cg.nextSnap` (`+0x2C`): count `+0x2704`, entities `+0x270C`, stride `0xE0`, the first word is
      the entity number (loop at `0xF5684`).
    - **Bones**: `Com_GetClientDObj` (`0x3A5650`), then `CG_DObjGetWorldTagPos` (`0xFD7F0`) with the
      string id of the tag. `SL_GetString` always passes user 1, and `0x5B8448`-`0x5B8458` adds no
      reference when that user already holds one, so a lookup per frame doesn't leak.
    - **clientinfo** (`cg + i * 0x5D0 + 0x5DAF8`): `+0x450` are the view angles (passed to
      `AngleVectors` at `0x190ECC`); `+0x90` is not 0 for a dead player, other cases are
      unknown.
    - **Kill icon**: `WeaponDef + 0x578`, `0x65C` in the field table minus the `0xE4` bytes of the
      variant def. The int behind it (`+0x57C`, `killIconRatio`) is the icon's aspect ratio:
      0 = 1:1, 1 = 2:1, 2 = 4:1 (names at `0xB59E9C`). The kill feed (`0x109B88`) draws 2:1 with
      2.8 x 1.4 and 4:1 with 2.8 x 0.7; its 1:1 branch wasn't followed to the values.
    - **Lines**: `R_AddCmdDrawStretchPicRotateXY` (`0x754B48`). Its handler `0x796068` divides x and w
      by `2/3` (`0x94CC74`) when the buffer height at `0x22AC64A` is 1080 and by 1 otherwise, turns
      the rectangle and multiplies x again. An angle computed from buffer pixels is therefore wrong
      at 1080p (1280x1080), where they aren't square. Below 1080 lines it takes the buffer's
      pixels as square, so at 480p and 576p length and angle have to be computed from them.
    - **Split screen**: the 2D function `0xF1D08` runs once per local
      client and passes its number to `Menu_PaintAll` (`0xF25EC`). Per client there are a `cg_t`
      (stride `0x6B100`), a `centity_t *` in the array at `0xC3DFC0` (indexed at `0x116DC0`) and a
      placement at `0xD69D04 + localClientNum * 0x78`. `0x17A6F0` computes the client's viewport from
      the layout table at `0xB5AB94` (two players: upper and lower half) and `0x228A70` writes the
      placement: `+0x38`/`+0x3C` always 0, `+0x40`/`+0x44` the size of the viewport in pixels.
      2D positions count from the corner of the viewport: the 2D projection (`0x7705B0`) is built from
      its size alone. The backend sets the viewport of each view (`0x79F1A8`, `0x76B9C0`) and writes it
      to the RSX (`0x76F1C0`, method `0xA00`), so what leaves it is cut off like the 3D
      scene. `CL_GetLocalClientActiveCount` (`0x704D70`) counts the active local clients.
    - **Full screen pass** (static, not confirmed on a console): after the views of all local
      clients the screen update (`0x1DC850`) calls `0x1DC4B0` (`SCR_DrawFullScreen`, name inferred). It
      starts a command list of its own (`0x74ECE0`, `-0x830` in the frame data), which the backend
      (`0x797B48`) runs after the views (`0x79F1A8`) on the whole buffer. The menus of the lobby are
      drawn there, through `0x432FF8`. What a split screen overlay should show only once belongs
      behind it.

## Local player names (MP)

69. **Where the name of a local player lives.** Found statically; renaming the first player this way
    works on a console, the rest isn't confirmed.
    - **Sign-in info**: `0x2000A10`, `0x48` bytes per controller: state (`+0x0`, 0 = signed out,
      1 = without PSN, 2 = with PSN, checked by `0x68F228`), name (`+0x4`, returned by `0x68BF48`). The npid is in a table of its own at
      `0x2000934`, `0x24` bytes per controller. Signed out of PSN the live frame
      (`0x695940`) puts the first user into state 1 (`0x691D18`), so 0 is only seen for a moment.
    - **Guests**: `0x68D5E8` signs a further local player in. It copies state and name of the
      first user (controller 0 to 3) that has a name and isn't a guest, so a renamed first player
      passes the new name on. It cuts the name to 13 characters, appends `(%d)` with controller + 1
      (`Name(2)`, no space) and sets the guest flag (`+0x41`). `<name> %d` (`0x690018`) is only the fallback of `0x68FE98`,
      with the name of the PS3 user.
    - **Stats of a guest**: `0x6ABCC0` copies the live and the basic training stats buffer of the user
      they belong to (`0x692C58`) into the guest's own, if that user's stats are there (`0x6B2278`).
      After that the two are separate. A guest's stats are probably never uploaded: `0x6BC150` runs for
      guests too, but needs the present byte (see 44). The copy leaves it out and no download for a
      guest was found: `0x6BAF48` runs for controller 0 (`0x696514`) and after a real sign-in
      (`0x693E08`, which clears the guest flag), `0x6BB010` for controller 0 (`0x1C82CC`). For a
      guest `0x69F128` checks the present byte of the first user.
    - **Userinfo**: built per local client by `0x3A73C0`. The client frame (`0x1CDC80`) sends it when bit
      1 of `dvar_modifiedFlags` is set. `Com_Frame` calls that for all four clients
      (`0x3A4490`-`0x3A44B4`) and clears the bit after them (`0x3A44B8`), so all of them send it.
    - **Party**: `0x207BD0` copies the name into the member slot and sets its address type
      (`+0x68`) to 2, the local console.
    - **`party_hostname`** (dvar at `0xD60CE4`) is copied from the host's member slot on party events
      only (`0x1E866C`, `0x20114C`, `0x20D00C`, `0x2107C8`), so it keeps the old name after a rename
      during a match (seen on a console).

## 3D mode freeze (MP)

70. **`r_stereo3DMode` 1 during a session stops the RSX.** A client hung without a PPU exception ("Timed out
    waiting for flip, bailing..." comes from the flip wait `0x790FC0`). The log next to the core dump
    named the RSX: graphics error 256, color address violation.
    - **Dump**: the note `RSX_DEBUG_INFO` holds the last methods as pairs (method, data) from `+0x61C`.
      They set the frame buffer (color offset `0x2C60000`, pitch `0x1400`, 1280x1080) with
      `SURFACE_CLIP_VERTICAL` (`0x204`) `0x043802EE` and `WINDOW_OFFSET` (`0x2B8`) `0x02EE0000`: y is 750.
      The tile ends 1088 lines after the color offset, so the lower lines are outside of it.
    - **Render targets**: table at `0x2506280`, `0x20` bytes per entry, x at `+0x14`, y at `+0x16`, width
      `+0x1C`, height `+0x1E`. `0x76DAD0` writes an entry to the command buffer. The index of the
      current frame buffer is at `0x22C78A0`.
    - **Source of the 750**: `0x7906A0` and `0x790934` store it as y of the current frame buffer, only
      while the dvar `r_stereo3DMode` (`0x22A97FC`) is 1 and depending on flags of the view, probably
      for the second eye. The other branches store 0. The renderer's start (`0x739188`) reads the same
      dvar for the buffer layout, so a later change doesn't fit the buffers.
    - **Layout marker**: the renderer's start stores the scene height (name inferred) at `0x22C7794`
      (`0x739274`, the only write): `0x21C` if the dvar is 1, else `0x260`. It is 0 before.
    - **Who can set it**: a host, any dvar of a client, in four ways. All end in `Dvar_SetVariant`
      (`0x4C8570`). Most callers use `bl`, five small setters a tail call (`0x4C9278`, `0x4C98C0`,
      `0x4C9950`, `0x4CB6D0`, `0x4CB760`), which matters for a hook that saves r2 in the caller's frame.
      The source argument doesn't tell a host from the game's menus: `0x4CF160` passes 0 for both.
      - `v <name> <value> ...` (`0x166010`) calls `0x4CF110`, which passes the source on to `0x4CED78`.
        Only `cg_thirdPerson` takes `0x4CF160` there (`0x1668C4`).
      - The dvar configstrings `0x17`-`0xAC` (names, the value `0x96` further) on `d`: `0x1646F0` sets
        all of them up to the first empty name, through `0x4CF160`.
      - The same configstrings from the gamestate: `0x1613C0`, called when the cgame starts
        (`0x11CA4C`).
      - The systeminfo, configstring 1: `CL_ParseGamestate` calls `0x1D8510` (`0x1D94AC`), which sets
        every key of the info string, unless a server runs locally (inferred).

      Which of them was used, or that it was the host, isn't in the dump; the host had sent invalid
      `C`/`a` and `j` commands right before.
    - **The game's own way** (inferred from the code): when `r_stereo3DOn` (`0x22A97F8`) was modified,
      `SCR_DrawFullScreen`'s caller (`0x1DC910`) runs the command `startMultiplayer`, so the renderer
      starts again with the right layout. `r_stereo3DOn` has the archive flag (`0x201`), so a value
      set by a host is probably saved.
    - **The game doesn't write `r_stereo3DMode` itself**: of the ten uses of `0x22A97FC` one registers
      the dvar (`0x72F0DC`), nine read it; its name is only used there. Registering it again keeps the
      value, `Dvar_ResetCheats` skips it (flags `0x1`), and `0x4C8F90` only restores values that loading
      a save game (`0x4CDFE8`, inferred) stored at `+0x48` with the mark at `+0x15`. Not checked: menus
      and configs, which can set any dvar by name (the fastfiles weren't readable).
    - **Tail calls into hooks**: following the direct branches from the entry of all 105 functions
      silinium calls or hooks, none reaches `Dvar_SetVariant`. The only one that reaches another hooked
      function is `Party_StartHostMigration` (`Party_SendNomination`, `0x2185DC`, `0x2187F4`), which
      silinium handles. The indirect jumps (`bctr`) in them are jump tables.
    - **Connection state** of local client 0: `0xD1E264` (stride `0x1058`, names inferred). 7 from the
      connect response (`0x1CCB30`), still while the systeminfo is parsed, 8 while loading (`0x1CD8B4`),
      10 in game, 0 without a server.

## Equipment, dropped weapons and killstreaks (MP)

71. **What an overlay needs to draw entities other than players.** Found statically, then confirmed on
    a console by what Silinium's visuals draw with it. They don't use dropped weapons (item index).
    Script names are from the PC rawfiles.
    - **entityState** lies at `centity + 0x1DC` and has the layout of the start of `gentity_t`
      (number `+0x0`, eType `+0xBE`, weapon `+0xCA`), so the server's writes give the meaning of its
      fields: eFlags `+0x4` (`0x20` = not drawn), script client flags `+0x8` (`setclientflag`,
      `0x31F008`), item index `+0x98`, owner and team `+0xD7`.
    - **eType** (switch at `0x101A34`): 3 item, 4 missile, 6 `script_model`. Dropped weapons are items
      with weapon index = item index % 2048 (`0x101ADC`, set at `0x2E6304`). Grenades, projectiles and
      planted equipment are missiles with the weapon index at `+0xCA`.
    - **Owner and team** are one byte, `clientNum << 2 | team`: `setowner` (`0x322300`), `setteam`
      (`0x321F34`), the launch of a missile (`0x2F9000`). `setowner` and `setteam` each keep the
      other's bits, so an owner without a team is possible. A missile whose shooter is no client gets
      owner 0 (`0x2F93B8`) with the team from `gentity + 0x238`, so with a team set, owner 0 is not
      necessarily client 0.
    - **Tactical insertion**: the scripts replace the thrown one with a `script_model` without a
      weapon, client flag 2. Vehicles use flag 2 for a timeout, but have another eType.
    - **Killstreaks** are only in the server's script variables: `self.pers["cur_kill_streak"]` (int)
      and `self.pers["killstreaks"]` (names, the last one is used first). No transfer to the clients
      was found. `pers` itself is no variable of the player object but an engine field: the client
      field table (`0xB32730`, `pers` at `0xB32AB0`) has it at `gclient + 0x270C`, a `uint16` object
      id (getter `0x356378`), set by `ClientConnect` (`0x2C3094`) and at `0x302934`.
    - **Script arrays**: elements are variables of the array object. The key is the string id or
      `(index + 0x800000) & 0xFFFFFF` (`0x5BD360` finds an element by index).
    - **WeaponVariantDef**: `+0x0` is the internal name (`0xA8F88` returns it for `weapon_%s`), `+0x94`
      the `dpadIcon`.
72. **Deployed killstreaks as the client sees them.** Found statically, then confirmed on a console by
    what Silinium's visuals draw with it. Static only, as they don't use it: planes, wrecks and
    corpses, the model for the enemies, `indicatorRadius` and `isremotecontrolling`.
    - **eType** (`gentity + 0xBE`): 11 turret (`0x380498`), 12 helicopter (`0x307EB8`), 13 plane
      (`0x318074`), 14 vehicle (`0x3401C4`), 16 its wreck, 17 actor (`0x5FB234`, dogs), 19 its corpse.
      The owner and team byte (71) is the same for all of them, the compass reads it as well.
    - **Vehicle defs**: `0x13D0DE4`, stride `0x1DD8`, count at `0x140C8E4`, index in the entityState
      byte `+0x88` (`0x340218`, `0xE5614`). Name `+0x0`, field table at `0xB56580`, `compassIcon` as a
      name at `+0x1C20` and as a material at `+0x1C60` (`0x111B28`, on every client). Turrets and
      vehicles have their weapon index at `+0xCA`. Planes don't seem to set the vehicle index.
    - **Icons of the vehicles** (PC vehicle and weapon files, not compared with the PS3 fastfiles): the
      weapon doesn't tell the helicopters apart. `heli_supplydrop_mp` and `heli_ai_mp` start with
      `cobra_20mm_mp`, whose `killIcon` is `hud_obit_huey`, the one of `huey_minigun_gunner_mp`
      (`heli_gunner_mp`). The attack helicopter switches to `cobra_20mm_comlink_mp` (`hud_obit_cobra`)
      with its first shot. `rc_car_weapon_mp` (`rc_car_medium_mp`) has no `killIcon`. The compass icons
      `hud_anim_*` of the helicopters hold several frames side by side. The killstreak's own weapon
      (`supplydrop_mp`, `helicopter_comlink_mp`, ...) has a clear `dpadIcon`.
    - **Planes** (PC `_spyplane.gsc`, `_airstrike.gsc`, `_napalm.gsc`, not confirmed on a console): spy
      planes are a `script_model` (eType 6) with the model `t5_veh_jet_u2`, the counter-spy plane also
      has client flag 11. With teams `setvisibletoteam` shows them only to the other team, without them
      to everyone but the owner. The SR-71 is a `tag_origin` with effects. `spawnplane` (eType 13, owner
      and team set) makes the bombers: `t5_veh_air_b52` and `t5_veh_jet_f4_gearup`.
    - **Models**: entityState `+0xC2` is the model index of a `script_model`, `+0xC8` the one enemies
      see (`setenemymodel`). `0x100C78` picks one and reads the `XModel *` from
      `*(0xC3DFBC) + localClientNum * 0x32D0 + 0x2AC + index * 4`; there are 512 (`0x37011C`).
    - **Angles**: `centity + 0x3C`, behind the origin (`+0x30`). `0x4BB690` turns them into an axis
      (`0x100104`, `0x116C7C`).
    - **Explosives**: `explosionRadius` and `explosionInnerDamage` of the weapon field table are at
      `WeaponDef + 0x5B0` and `+0x5BC` (table offset - `0xE4`). What sets off a claymore is only in the
      PC `_weaponobjects.gsc`: 192 units, 70 degrees to both sides (`scr_weaponobject_radius`,
      `scr_weaponobject_coneangle`).
    - **Explosion damage** falls linearly from `explosionInnerDamage` at the center to
      `explosionOuterDamage` (`WeaponDef + 0x5C0`) at the radius (`0x2DA7C4`, distance to the bounds of
      the entity). `damageConeAngle` (`+0x5C4`, float) counts to each side, 180 is all around.
      `indicatorRadius` is at `+0x5B8` (`0xEE980`).
    - **Thrown grenades**: `0x2F5518` creates them without the owner and team byte (71), the scripts set
      it right after (`grenade_fire` in the PC `_weapons.gsc`), but only for frags and semtex. Flash,
      concussion, smoke and gas grenades keep 0.
    - **Trajectory**: `pos` is at `gentity + 0xC` (`centity + 0x1E8`): `trType` (byte), `trTime`
      `+0x10`, `trDuration` `+0x14`, `trBase` `+0x18`, `trDelta` `+0x24`; `apos` is the same from
      `+0x30`. Thrown grenades start with type 6 (gravity) or 1 (`0x2F5518`). `G_SetOrigin`
      (`0x36F4E8`) sets 0 (stationary), called for a missile that is slow enough after a bounce
      (`0x2F708C`), and so does sticking to an entity (`0x2F8FA8`, `0x2F92E8`). `0x36F558` is the same
      for the angles. A thrown tomahawk stays such a missile until it is picked up. Static only.
    - **Predicted playerState**: `cg + 0x3EF9C`, `0x26F4` bytes, copied from `snap + 0x10` (`0x136268`).
      Origin `+0x24`, view height `+0x190`: `0x179800` adds them up to the normal view origin. Bit
      `0x10000000` of `+0xE4` is `isremotecontrolling` (`0x2C4D28`).
    - **Friendly fire** on the client: the PC `_serversettings.gsc` copies `scr_team_fftype` to
      `ui_friendlyfire` and makes it a server info dvar. That it arrives is not checked.
    - **Client trace**: `0x1A1C98` (results, start, end, pass entity, content mask, 0, 0), likely
      `CG_LocationalTrace`. Fraction at `+0x10` of the results, hit entity through `0x38BD00`. The
      overhead names use it with the mask `0x280B001` (`0xF5E78`), the client's `bullettrace` with
      `0x806833`, plus `0x2008000` to hit characters.
    - **Care packages** use the models `mp_supplydrop_ally`, `_axis` and `_boobytrapped` (PC
      `_supplydrop.gsc`).
    - **Deliveries** (PC `_supplydrop.gsc`, `_turret_killstreak.gsc`, not confirmed on a console): care
      package, Sentry Gun and SAM Turret share the helicopter (`heli_supplydrop_mp`) and the crate
      models. Only the thrown marker differs, a missile (eType 4) with the weapon `supplydrop_mp`,
      `turret_drop_mp` or `tow_turret_drop_mp`. The helicopter starts when the marker lies still, the
      marker is deleted about 4 seconds later (`fuseTime` 1 and 3 seconds of smoke). The crate drops
      above the marker's position and stays for 90 seconds.

## Split screen and key bindings (SP/ZM)

73. **The full screen pass and the key bindings work as in MP.** Found statically by comparing with
    the MP code of 68. Confirmed on a console with Silinium: its menu draws over the whole split
    screen, and the sprint button is found while it is open. The backend address below is not.
    - **Key bindings**: `unbindall` (`0x1758B8`, MP `0x1C32E0`) indexes `playerKeys` at `0xB4EA4C`
      (MP `0xD19798`), in both `0x1128` bytes per local client. The key entries start at `+0x120`,
      `0x10` bytes each, with the pointer to the command text (0 if unbound) at `+0xC`. The table of
      key names (`0xA58054`, MP `0xB5B51C`) has the same numbers for the sticks: `BUTTON_LSTICK` 16,
      `BUTTON_RSTICK` 17. `+breath_sprint` is looked up like in MP (`0xFE160`, MP `0x12683C`). Which
      command the default layout binds to the stick isn't in the EBOOT.
    - **Local clients**: `CL_GetLocalClientActiveCount` (`0x17E500`) is the same code as in MP. The 4
      entries are at `0x16F0980` with a stride of `0x158` (MP `0xD1E25C`, `0x1058`). `0x17E4C0` (MP
      `0x704D30`) checks a single client.
    - **Full screen pass**: the screen update (`0x179E78`, MP `0x1DC850`) calls `SCR_DrawFullScreen`
      (`0x179798`, name inferred) after the views of the local clients, at `0x17A11C` or `0x17A27C`. It
      is the only caller of `0x68F508` (MP `0x74ECE0`), which starts the command list, and draws the
      menus through `UI_Refresh` (`0x3DF030`). Unlike in MP it has no tail call. The backend should be
      `0x6D8E20` (MP `0x797B48`), matched only by its call site.

## Lobby start (SP/ZM)

74. **A zombies lobby with only local players never starts.** Seen on the console: with
    `party_minplayers` 1 and 2 a lobby with one player shows the same text, waiting for 1 more
    player. With the branch at `0x51C3F0` patched, a public lobby starts alone (seen on the console).
    The rest below is static.
    - `Party_HostFrame` (`0x51B978`, MP `0x20E5F0`) compares the member count with the local members
      (`0x4FF4D8`) and stays in the waiting state if they are equal (`0x51C3F0`). The MP function goes
      on without it (`0x20F23C`). The status text (`0x5006C0`) sets the missing players to 1 in the
      same case (`0x500C60`).
    - The ready check is a separate one before it (`0x5155A8`, `0x4F9B48`). The ready byte is at
      member `+0xE0` in both games. `NetMsg_ready` turns the number into 0 or 1 at `0x52120C`. How the
      members send their state again is in `docs/sp_zm/05-network.md`.
75. **Two more checks keep a zombies match from being played alone.** Both messages were seen on the
    console: a public match started alone, with the checks of 74 patched, ended with "not enough
    players to continue", and a private one didn't start with only local players. The first cause is
    confirmed: with the branch at `0x4CD948` patched, a public match runs alone. The second is open.
    - `SV_WakeServer` (`0x4CD220`) has the only reference to `EXE_TOOFEWPLAYERS` (`0x4CD954`). With
      `onlinegame` off the check needs `systemlink` (`0x4CD274`, `0x4CD780`), so a solo game skips it.
    - The popup of a private lobby comes from the menu, not from `xpartygo`. The text
      (`PLATFORM_MIN_ONE_REMOTE`) and the condition were read in the PC version (`patch.ff`,
      `xboxlive_privatelobby.menu` and `systemlink_lobby.menu` of the mod tools). Only these two start
      buttons use `aloneinlobbyignoresplitscreen` (`0x43B5E8`). On the PS3 it must be something else:
      with the function patched to never return 1 (`0x43B790`), the popup still opens.
76. **Zombies has the vote for a new host too.** `docs/sp_zm/05-network.md` said the handler table was
    missing. It is at `0xA3E210` with three entries (`findbest`, `nominee`, `nomresend`), its lookup
    `0x522AD0` is only reached by a tail call (`0x4FDBF0`). Found through the format strings
    `%ifindbest` and `%inominee ...`, then compared with MP instruction by instruction around the
    arguments and the comparison. Static, not confirmed on a console.
    - `Live_IsGoodHost` (`0x60E470`) lacks MP's host ratio check.
    - Only `migrateto` and `hostmigration_start` are missing, so a running match can't move.

## Server commands (SP/ZM and MP)

77. **More server commands use the host's numbers unchecked.** All cases of `CG_ServerCommand` and
    `CL_CGameNeedsServerCommand` were read in both games for Silinium's anti-freeze. Static, no attack
    with them was seen. The ones of 41 (`C`, `a`, `j`) are the same in SP/ZM.
    - `N` (MP `0x6A1E20`, SP/ZM `0x615898`) writes to the stats buffer. A change is 4 hex digits for the
      position, 1 for the number of bytes - 1, then 2 per byte. The position goes unchecked to
      `0x5E6570` / `0x63C928`, which add `0x28`. The digits are only `c - 0x30` or `c - 0x37`, so a length
      character above `F` overflows the stack buffers.
    - `x`, `y`, `z`: a text that gets longer than `0x4000` bytes is a `Com_Error`. `z` runs whatever is in
      the buffer, which is only a `d` because `x` writes it in front.
    - SP/ZM `d` (`0x4D6760`): the index gives a `Com_Error` above `0xC4C`, the length goes unchecked to
      `0x4D46C0`. MP only has the check of the index.
    - SP/ZM `3` (`0x4D62A8`) clears configstrings from a start and count without a bound.
    - SP/ZM `?` (`0x12D7C8`) clears `0x600` bytes at `cg + 0xBB6A0 + n * 0x600`, `=` (`0x12C44C`) writes
      to an entity. `7` (`0x12C974`) indexes the 33 leaderboard ids at `0x8492E0` and `0x601630` copies
      its values to an array of 10 ints on the stack. `^` (`0x53A348`) has a `Com_Error` for a client
      above `com_maxclients`.
    - The other bugs the anti-freeze covers are in SP/ZM too: the fragment copy of `Netchan_Process`
      (`0x56FCA0`, 65), `relay` (`0x4E7540`) and the text icons (42).
    - `Sys_GetValue` is `0x3B2C30` in SP/ZM. `data/cross/mp_sp_zm.csv` has `0x533930` (method `callee`),
      which is wrong.

## Ending a game (SP/ZM)

78. **GAME OVER restarts the map without a lobby.** After `level notify("end_game")` the scripts
    call `ExitLevel(false)` only if `level.onlineGame || level.systemLink`, otherwise
    `MissionFailed()`. So the notify ends an online match but restarts a solo or local split
    screen game (the restart was seen on a console). The pause menu quits those with
    `disconnect` (solo) and the menu response `endround` (split screen), and restarts with
    `fast_restart`. The earlier note that `endround` does not exist in zombies was wrong:
    `_ingamemenus.gsc` handles it for any player. Read in the PC scripts and menus, see
    [sp_zm/07-zombies.md](sp_zm/07-zombies.md#ending-a-game).

## Online WAD (MP)

79. **The online WAD keeps its files compressed in a static buffer.** All of this is static only.
    - **Download**: `0x6BC820` builds the name from `%s%s.wad` and `online_tu13_mp_` and passes
      `onlineWad` (`0x2141908`, `0x10000` bytes) as the target (`0x6BC8F8`).
    - **Processing**: `0x6BCCF0` waits for the byte `0x21417D0` and runs once, until
      `onlineWadProcessed` (`0x2151908`) is set. It checks the magic `0x543377AB` and
      sets the flag even if the magic is wrong. For `0xAB773354` (the other byte order) it first
      swaps the four header words in `onlineWad` itself (magic `0x6BCEF8`, `+0x4` `0x6BCF30`, `+0x8`
      `0x6BCF54`, `+0xC` `0x6BCF78`), so the buffer has the normal magic when the flag is set
      (`0x6BD114`). The entries are not swapped.
    - **Entries**: `count` at `+0x8`, then `0x2C` bytes per entry from `+0x10`: name, compressed size
      (`+0x20`) and offset from the start of the WAD (`+0x28`). Each is inflated into a zeroed
      `0x40000`-byte temporary buffer and passed on by its name: `contracts.info` to `0x657480`,
      `playlists_mp.info` to `0x4433A0`, `motd-mp.txt` to `0x43C390`, `liveblurb-mp-%s.txt` to
      `0x6622E8`.
    - **Again**: `refetchWAD` (`0x6BC2C0`) clears both flags. The game calls it too, from `0x26C388`
      and `0x26D258`, so the WAD can be processed more than once per start.
    - **zlib**: 1.2.3 by its version string, but `inflateInit2_` (`0x50B630`) only accepts a
      `z_stream` of `0x30` bytes. `adler` and `reserved` are missing, so the struct of a stock
      `zlib.h` (`0x38` with 32-bit pointers) is refused with `Z_VERSION_ERROR` (-6).

## Open questions

- Meaning of dvar flags `0x100`, `0x1000`, `0x2000`; field at `dvar_t+0x48`.
- `MSG_WriteBits` identification is pattern-based only (`0x3B0008` is `MSG_ReadLong`, 65).
- Exact size of `level_locals_t`; confirm `MAX_GENTITIES` = 1024 (47).
- Section 14 (`0x974100`, writable, 1.7 MB) — SPU images? Not analysed.
- SP/ZM: `G_InitGame` not located (MP anchor string is not referenced the same way);
  `CL_RegisterFont`, `Netchan_Transmit`, `SV_BuildClientSnapshot`, `SV_GetGuid`
  not matched yet.
- Stats: meaning of stats buffer kinds 2–4 (`stats_archive.ddl`? other-player stats?). The
  address chain (`0x2094429` = `kills`) is static only — confirm once at runtime with
  `statSetByName kills 1234` (expect bytes `D2 04 00 00`).
- Stats header (44): confirm at runtime that `buf[0..3]` matches the CRC-32 of `buf + 4`
  after an upload. Meaning of flag bits 1–2 at `+8` and of bytes `+9..+0x27`.
- Exact `body`/`head` item ids (statsTable rows of group `body`/`head`, i.e.
  `level.armor_index_start..end`). Only `0x61` (head) and `0x62`–`0x66` (body) have been
  seen so far. Also whether the prestige classes of a player who never prestiged are zero.
- Inspect commands: who sends them (Demonware task, server command?) and what `handler2` does.
- SP/ZM `level_locals_t` ends where `g_entities` begins (`level + 0x585C`) — verify.
- Size of the material pool (`0xDD8C68`); `0xB321C0` runs parallel to `g_assetPools` and may
  hold the pool sizes.
- Which thread draws the loading screen while `DB_LoadXAssets` runs (the remote screen
  update?).
- Names of the DB helpers `0x25E2C8` (zone free), `0x25E918` (links a default entry),
  `0x3D4410` / `0x3D3FD8` / `0x3D6388` (DB thread queue) and `0x265F60` (loadzone path).
- `XAssetEntry` field names other than `nextHash` are taken from the IW engine.
- Variable zoom: the variant def flag at `+0x8C` that `PM_UpdateVariableZoom` requires, the
  `+0x0` name of `WeaponVariantDef`, and how the level wraps with `cg_adsZoomToggleStyle` 0.
- UAV Shows Ghost (48): who writes the ping position (`actor + 4` / `+ 8`) of players outside
  the snapshot. Their dot might show an old position; test on console. Names of `0xEBC28`,
  `0xEC290` and `0xEB4F8`.
- Module memory (53): how much is left in ZM, in a match and with the store's NP commerce
  module (`0x44`) loaded. Whether anything stores a 1 to `recActive` (`0x1B28A08`, 52). What
  `Voice_IsTalking` (`0x56AD20`) returns, and the names of the voice functions (all inferred).
- Map vote (55): the real weights of the rotation entries (`playlists_mp.info` comes from the
  playlist download and was not available), and the PS3 menu's condition for the lock on Previous.
- Dvar formatting crash (67): which dvar is at pool index 1811 in that state, and what writes
  a garbage pointer into a string dvar's value. Name and arguments of `0x4C6B68` (dvar lookup
  under the registration lock).
- Host migration (59): the state of a lobby that stays without a map vote. What `0x68C278`
  returns, and `0x698C98`, which suppresses the host timeout (`0x1FC3D0`).
- Online WAD (79): whether the compressed data stays in `onlineWad` after it was processed. The
  download is the only writer found. Silinium's Dump Contracts relies on it, not tried on a console.
