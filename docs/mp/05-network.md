# 05 — Network

## `msg_t` and bitstream

`msg_t` (from the field accesses of the MSG functions):

```
+0x00 int overflowed     +0x14 int cursize
+0x04 int readOnly?      +0x18 int splitSize
+0x08 char *data         +0x1C int readcount
+0x0C char *splitData    +0x20 int bit
+0x10 int maxsize        +0x24 int lastEntityRef?
```

| Address | Function | Confidence |
|---|---|---|
| `0x3AFE08` | `MSG_WriteByte` | confirmed |
| `0x3AFE48` | `MSG_WriteShort` | confirmed |
| `0x3AFE88` | `MSG_WriteLong` | confirmed |
| `0x3AF9F8` / `0x3AFA60` | `MSG_WriteBit0` / `MSG_WriteBit1` | likely |
| `0x3AF830` | `MSG_WriteBits` | guess |
| `0x3AFD58` | `MSG_ReadBit` | likely |
| `0x3AFEC8` | `MSG_ReadByte` | likely |
| `0x3AF438` | `MSG_BeginReading` | likely |
| `0x3AFF30` | `MSG_ReadShort` (sign-extends) | likely |
| `0x3B0008` | `MSG_ReadLong` | likely |
| `0x3C67D8` | `Netchan_Setup` | likely |
| `0x3C7C18` | `Netchan_Process` | likely |
| `0x3C8660` | `Netchan_Transmit` | likely |

Reads support a split buffer (`data` + `splitData`, `readcount` across both).

`netchan_t` (0x6C4 bytes, from `Netchan_Setup`): `+0x04` sock (4 on the server), `+0x0C` incoming
sequence, `+0x10..+0x24` remote address, `+0x28` fragment sequence, `+0x2C` fragment length so far,
`+0x30` fragmentBuffer, `+0x34` fragmentBufferSize (server 0x800, client 0x10000), `+0x44` / `+0x48`
outgoing buffer and size, `+0xD0..+0xDC` bitmask of the received fragments.

`Netchan_Process` calls `MSG_BeginReading`, then reads the sequence with `MSG_ReadLong` (and a
qport short on the server). Bit 31 marks a fragment, bit 29 a fragment ack, bit 30 asks for an ack
(the copy still happens); the low 29 bits are the sequence. A fragment carries its index and the
index of the last fragment (bytes; completion needs bits 0..last), fragment size and length (signed
shorts). The bit for the index is set in a 128-bit received mask (`+0xD0`, 4 words) for any index
0..255. `0x3C839C` copies `length` bytes to `fragmentBuffer + index * fragSize` without any check,
so a negative length crashes the console (journal 65). The total (`+0x2C`, reset with the mask when
the sequence is newer than `+0x28`) only grows for a fragment whose bit was clear; the reassembly
(`0x3C8188`) checks `total <= maxsize` and writes `4 + total` bytes. The fragment path only runs for a
sequence newer than `+0x0C` (or equal, with bit 30); a fragment older than `+0x28` is copied into the
newer message without a reset. The ack path (bit 29, `0x3C80F4`) skips the header, reads four mask
words and ORs them into `+0xD0..+0xDC` (no index). The game's sender (`0x3C69D8`)
sends `seq | 0xC0000000` in fragments of 0x4CE bytes. `Netchan_Transmit` clears the total and the
mask together for a message above 0x4CD bytes (`0x3C8928`), so the mask also holds the acks of
the own fragments; every reset of the mask resets the total. The server's packet `msg_t` has
`maxsize` 0x10000 (`MSG_Init` `0x3B11A0` at `0x39FB7C`), which reaches `Netchan_Process` at `0x3EFA24`.

## Connection flow

| Address | Function | Anchor |
|---|---|---|
| `0x1C7748` | `CL_CheckForResend` (guess) | sends `getchallenge` |
| `0x1CC320` | `CL_ConnectionlessPacket` | `challengeResponse`, `connectResponse`, `connectResponseMigration`, `disconnect` |
| `0x1CB160` | `CL_RelayPacket` (guess) | OOB `v`, `vt`, `relay`; `relay <n>` indexes the party members with `strtol(argv1)` unchecked (crash at `0x1E14A0` with `n = -1234567`), `v`/`vt` check their index `<= 0x11` |
| `0x1D9640` | `CL_ParseServerMessage` | "Compressed msg overflow in CL_ParseServerMessage" |
| `0x3EE520` | `SV_ConnectionlessPacket` | `getchallenge`, `disconnect` |
| `0x3E1F68` | `SV_GetChallenge` | `challengeResponse %i` |
| `0x3E61F8` | `SV_DirectConnect` (guess) | sends `connectResponse` |
| `0x3F64E8` | `SV_BuildClientSnapshot` | "bad gEnt" |
| `0x3E95F0` | `SV_GameSendServerCommand` | `iprintlnbold` |
| `0x3E2828` | `SV_ReceiveStats` | OOB `stats`, answers `statresponse %lld` |
| `0x3E2700` | `SV_GetClientStatInt` | called by `getdstat`, "DDL: Could not get stat. Buffer error." |
| `0x3E49D0` | `SV_UserinfoChanged(cl)` | copies `name`/`clanAbbrev` from the userinfo (`client_t + 0x720`) |
| `0x3EAB20` | `SV_GetUserinfo(index, buf, size)` | the only userinfo reader of the game code (`ClientUserinfoChanged` `0x2C2AE8`, `ClientConnect` `0x2C2FB8`) |
| `0x1A6F00` | `CL_CGameNeedsServerCommand` | `clientConnections` (`0xD223C8`) + `lc * 0x35890`: sequence `+0x4348`, last executed `+0x434C`, 128 commands of `0x400` at `+0x4350` |

Host migration has its own `connectResponseMigration` path on the client.

## Server commands with unchecked numbers

A client uses these numbers of a host's command without a check, or ends the match with a `Com_Error`.
Details in re-journal 41 and 77, the SP/ZM ones are in
[../sp_zm/05-network.md](../sp_zm/05-network.md#server-commands-and-configstrings).

| Command | Number | Valid |
|---|---|---|
| `C <n>`, `a <n>` | weapon | below `BG_GetNumWeapons` |
| `j <id> <drawType> ...` | dynamic entity | below the count of its list |
| `d <index> <value>` | configstring, `Com_Error` | below 2754 (`0xAC2`) |
| `x`, `y`, `z` | length of the joined text (`0xCF7FD0`), `Com_Error` | below `0x4000` with the NUL |
| `N <changes>` | position and length in the stats buffer (`0x6A1E20`) | inside the buffer, hex digits only |

## Client stats on the host

A client sends its stats buffer to the host as OOB `stats` packets: chunk index byte, chunk
count byte, then the data. `SV_ReceiveStats` looks the client up by address
(`SV_FindClientByAddress` `0x3EEAF8`) and copies each chunk into the client's own buffer.

| Field (`client_t`, stride `0x651C8`, array at `*(svs + 0x1C)`, `svs` = `0x1695280`) | Content |
|---|---|
| `+0x5A4F8` | stats buffer, `0x9968` bytes, same layout as the local one (DDL data at `+0x28`) |
| `+0x651B8` | `uint64` mask of the received chunks, complete = `0x1FFFFFFFF` (33 chunks) |
| `+0x651C0` | int, set once the buffer passed `DDL_ValidateBuffer` (`0x5E53B0`) |

- Chunk `i` lands at buffer `+ i * 0x4C6` with `min(0x4C6, 0x9968 - i * 0x4C6)` bytes. A packet
  is ignored if its chunk count is 0, if the mask bits `0..count - 1` are all set, or if the index
  is above `0x20`. The count is the client's, so once the mask is complete a packet with a count
  above 33 still overwrites a chunk (and sets its bit again). An incomplete mask accepts any chunk,
  also one that is already in.
- `SV_DirectConnect` clears the whole `client_t` (`memset(cl, 0, 0x651C8)` at `0x3E66D4`) before it
  uses a slot, for a free slot and for a reconnect from the same address (which first calls
  `0x3E3388`). The buffer and the mask of the previous client survive only until then.
- `svs.clients` is 0 while no server runs: `0x3EB7D8` allocates and clears the array, `0x3EA990`
  frees it and stores 0 (`0x3EAA0C`). `0x3EA990` is reached from `0x3ECE60` (`hostquit`,
  `EXE_DISCONNECTED`) via `0x1C7038`. These are the only stores to `svs + 0x1C`.
- `0x3EB7D8` (`SV_AllocClients`, name inferred, only caller `0x1C7310`) sizes the array at
  runtime: `count * 0x651C8` bytes, `count` = its third argument, or with `splitscreen`
  (`0xD24CBC`) the second argument plus `splitscreen_botCount` (`0xD24CC4`). It then
  allocates `svs.snapshotMatchStates` (`svs + 0x44`, count at `svs + 0x2C`) and
  `svs.snapshotEntities`. The argument meanings are unverified. `g_clients` on the game
  side is a fixed `[18]` (see [03 engine core](03-engine-core.md#client-limit-max_clients--18)).
- `getdstat` on a player reads this buffer via `SV_GetClientStatInt` (also `0x3E2500` uint64,
  `0x3E2600` string). It returns 0 until the mask is complete and `client->state > 1`.
- `DDL_ValidateBuffer` only checks the buffer size and the DDL version in the header, there is
  no checksum over the data, so the host can change fields in place (re-journal entry 39).

## Party / lobby message handler tables

Several `{const char *name, opd_t *handler}` tables dispatch lobby/party messages by short
name (`builtins.csv`, tables `net_msg_handlers_a..e`):

| Address | Entries | Examples | Referenced by |
|---|---|---|---|
| `0xB31910` | 6 | `mstart` … `mstate` | `0x1B44A0`, `0x1D3FC0` |
| `0xB319F8` | 29 | `ph` … `profileack` | `0x1E5220`, `0x1EBC70` |
| `0xB31AE8` | 22 | `pha` … `pkick` | `0x203AD8` |
| `0xB31BA0` | 5 | `findbest` … `sessinfo` | `0x216368` |
| `0xB3ECC4` | 4 | `mrate` … `mtoack` | `0x3F1560` |

These are a natural place to filter malicious lobby packets (e.g. `pkick`).

The host sends the member list in `partystate` (`0x208DB0`, `%ipartystate`). It is written by
`Party_WriteMembers` (`0x204820`, only called from there): from a first member on until the
message is full, name with `MSG_WriteString`, clan tag with `MSG_WriteData`. Names and clan
tags of other members reach every client this way (see journal 42).

### Map and gametype in `partystate`

`Party_UpdateState` (`0x207770`) copies `ui_mapname` / `ui_gametype` into `party_mapname` /
`party_gametype` and sends `partystate`. How a member applies the map depends on the session
mode (receiver `NetMsg_partystate` `0x2023B0` → `0x200B68` → `0x1FF598`):

- **Private match** (`Com_SessionModeIs(3)` at `0x2003C8`) and **Combat Training**
  (`Com_SessionModeIs(5)` at `0x2004A8`, branches to the same code): map and gametype are read as
  strings (`0x2003F0`, `0x20042C`) and written to `party_*` and `ui_*`. The host writes them in
  both modes at `0x209688` (checks at `0x209678` / `0x209778`).
- `ui_gametype` gets the internal name, `party_gametype` the display name from `0x42D8F8` (the
  host sets it through `0x1EAE38`). In Combat Training that searches the Combat Training list
  (count `0x18782A8`, entries `0x18782AC`), which `UI_LoadGametypes` (`0x416398`) fills from
  `mp/gametypesTable.csv`; otherwise a list (count `0x187501C`, entries `0x1875020`) that
  `0x46B730` fills from `maps/mp/gametypes/_gametypes.txt`. Both have a stride of `0x50`. A
  gametype missing in the list keeps its internal name. `UI_Init` (`0x430770`) fills both
  again. Traced statically, not tested on a console.
- **Public online game** (`0x39EC58`): the strings are ignored. The party holds a ring of 8
  playlist rotation indices at `party + 0x676D`, current slot at `party + 0x6778`.
  `Party_SendPartyState` writes the 8 entries from `cur + 1` on (oldest first, `0x2098FC` ff.).
  The member pushes each one into its own ring (`0x200880`–`0x2009F8`) and calls
  `0x440910(localClient, ring[cur])`. That sets `ui_mapname` / `ui_gametype` from rotation
  entry `0x1898250 + (first + index) * 16` (+0 map, +4 gametype) of the current playlist:
  playlist slot = the `playlist`-th entry of `0x18950A8` (stride `0x98`) with a non-zero
  rotation count (`+0x58`), `first` at `+0x54`. Index `0xFF` = none. Wager matches select the
  slot through `wagerCategory` instead.
- The `playlist` dvar goes along: `Party_SendPartyState` writes it as a byte right before the
  ring (`0x2098EC`), the member sets its own `playlist` from it (`0x200828`–`0x200838`,
  `Dvar_SetInt` `0x4CB970`) before resolving the ring. A rotation index therefore always refers
  to the host's current playlist.
- `NetMsg_go` (`0x1F4E68`, match start) does the same in a public online game: sets `playlist`
  (`0x1F5338`), calls `0x440910` with the rotation index (`0x1F5348`), then copies `ui_mapname` /
  `ui_gametype` into `party_mapname` / `party_gametype`. A gametype the host set that is not in
  the rotation is undone for the UI here, although the server already runs it.
- The host side of the game does this in `0x1F0268` (LobbyParty only): next index from
  `0x441930`, `cur = (cur + 1) & 7`, `ring[cur] = index`, `Party_UpdateState`, then `0x440910`
  for the host's own client.

- Matchmaking: a search (`0x69A6D8` → `0x26F3A8` → bdMatchMaking `findSessions`) sends the
  searcher's `playlist` dvar (`0x69A79C`). The host offers the playlist of its session info
  (`*0x20009EC`): `0x68B5B8(localClient, playlist)` sets `+0x148` = playlist, `+0x144` / `+0x110`
  = slot (`0x43F020`) and `+0x160` = 1 (pending session update). It is called at host start
  (`0x20D420`), session creation / host migration (`0x69C09C`), search (`0x69A788`) and by
  members on `partystate` (`0x200844`) only, so setting the `playlist` dvar alone does not change
  the offered playlist. `NetMsg_joinParty` checks netcode and playlist *version* (`0x43D540`), not
  the playlist number.

- Wager check on members: after resolving the ring (`0x200A20`) and in `NetMsg_go` (`0x1F5354`)
  the member calls `0x1EA320`. In a public online game it runs
  `0x43F8D0(local, slot, rank, prestige, 0, localPlayers)`; a non-zero reason opens the popup
  (`0x4333B8`, switch over 14 reasons) and `Com_Error(ERR_DROP)`. Reason 10 =
  `MPUI_WAGERMATCH_NOT_ENOUGH_CP` (`0x43FCC0`): the playlist cost, `+0x78` plus `+0x7C` of the
  playlist entry (`0x18950A8 + slot * 0x98`, probably `wagerentry` / `wagerbet`), is above the COD
  points from `0x43CA30` → `0x221900(0xD5A090, ...)`, i.e. `+0x64` of the member's own entry in
  its private party. A cost of 0 skips the comparison (`0x43FAD8`). On the console a member that
  joined through Team Deathmatch was dropped when the host switched to Gun Game playlist 22
  (cost 10 + 0) although its stats and its private party had held 100000000 CP before: in the
  lobby that party is not active (Silinium's check of it stopped logging there).
- Members keep their own party entry's rank / prestige / COD points in sync: `0x1FB768` compares
  `+0xC8` / `+0xCC` / `+0x64` with the stats (`0x6A0B78`, `0x6AB620`, `0x6AB740` =
  `PlayerStatsList.CODPOINTS`) and sends `rank <rankId> <prestige> <cp>` on a difference, the host
  stores it in `0x2122F0`.

Not confirmed on the console yet; the member branch at `0x20086C` has a further condition
(`0x6ABB18(...) <= 3`) that was not followed.

### Map vote

Traced statically (journal 55-58), names inferred, not seen on a console. Public lobbies only
(LobbyParty `0xD53910`). Party fields:

| Offset | Type | Meaning |
|---|---|---|
| `+0x56E8` | byte | vote open, in `partystate` |
| `+0x571C` / `+0x5720` | int | own vote / when it was cast |
| `+0x5724` | byte | vote due, set with the countdown (`0x20F2B4`) |
| `+0x57C4` | int | mask of the map packs everyone has |
| `+0x57CC` | int | end of the countdown |
| `+0x57D0` | int | end of the minimum lobby time |
| `+0x57DC` | byte | state bits: 1 host edits settings, 2 below the matched count, 4 waiting for players, 8 making teams, `0x10` countdown, `0x20` minimum lobby time, `0x40` wager check |
| member `+0xDC` | int | the member's vote: 1 next, 2 previous, 3 random |

1. A host that starts the lobby (`Party_StartLobby` `0x1F13F8`, also after a match) opens the
   vote, sets the minimum lobby time (`party_minLobbyTime`, 45 s) and draws a map with
   `Party_NextRotationMap` (`0x1F0268`). "Next" is the ring's current entry, "Previous" the one
   before it. At creation `0x1F0380` draws both.
2. `xpartyveto` sets the own vote (`Party_SetLocalVote` `0x1FB330`), with splitscreen on the host
   for all local players. A client compares it with its member entry and sends it again every
   200 ms while they differ (`0x1FBB90`).
3. With enough players the host starts the countdown (`party_pregameStartTimerLength` 5 s +
   `party_gameStartTimerLength` 10 s, state `0x10`). The next host frame counts the vote once
   (`Party_ApplyVote` `0x207968`) and closes it. A tie goes to next, then random, then previous
   (`0x203C38`). Without votes it is therefore next. A closed vote is not counted again, the host
   frame checks `+0x56E8` before its only call of `Party_ApplyVote` (`0x20EBD0`). An aborted
   countdown doesn't open the vote again.
4. Random draws again with `Party_NextRotationMap`, previous goes one ring slot back.

**The draw** (`Playlist_PickRotationEntry` `0x441930`) is a bag: each rotation entry has a weight
(`+8`) and remaining tickets (`+0xC`). It draws among the entries other than the current one whose
map pack everyone has, weighted by the tickets, and takes one ticket. Only when none of them has a
ticket left are all reset to their weights. The tickets never go below 0, both the draw
(`0x441E28`) and `Playlist_RebuildWeights` (`0x4415E8`) check before they take one. If there is no
such entry at all, it returns entry 0 without checking its map pack. Entries are compared by index,
so the same map with another gametype can be offered next to the current one (intended: Mosh Pit,
Nuketown 24/7).

**Lock on Previous**: when Previous wins, `party_isPreviousMapVoted` becomes 1 (`0x203CC0`) and
goes to the members in `partystate` (`0x209328`). The lobby start of LobbyParty skips the reset
(`0x1F182C` instead of `0x1F1784`), so it lasts into the next lobby: a map that was voted back
once cannot be voted back again. Next or random winning clears it. The host doesn't check it in
`NetMsg_veto`. That the menu locks the row by this dvar is inferred: the PC rawfiles don't have
the condition and the PS3 menus were not available.

### Host migration

Traced statically (journal 57-59), names inferred, not seen on a console. Party fields:

| Offset | Type | Meaning |
|---|---|---|
| `+0x8` | byte | migrating |
| `+0xC` | int | migration sequence, mod 4, in `partystate` |
| `+0x10` | int | start of the migration |
| `+0x5658` | int | last message of the host |
| `+0x56EA` | byte | the host wants to migrate |
| `+0x570C` | int | local player is host |
| `+0x5710` | int | joining |
| `+0x5714` | int | active, all that the menu's `InLobby()` (`0x4821B8`) checks |
| `+0x5718` | int | running: 1 in the lobby, 0 during a match |

**Active and running**: only `Party_StartLobby` sets running (`0x1F1484`). On a join running comes
first: `NetMsg_partystate` returns unless it is set (`0x2023F4`), then `0x1F0558` sets active and
clears joining (`0x1F05D0`, `0x1F05D8`). `NetMsg_sessinfo` (`0x217C58`) calls `0x1F0558` without that
check, but only for a sender in the member list. A match start clears running only, active is cleared
by leaving, ending or rejoining a party (`0x1F9A68`, `0x1F85A8`, `0x1F44E4`). So active without running
means a match, or the error cleanup (`0x3A34E8`), which stops an active LobbyParty as well.

1. The host asks for a better one (`findbest`, `0x2187F8`), or a member has not heard from it for
   `party_clientTimeout` (24 s, `0x1FC080`), or the connection to its game was lost (`0x1FC468`).
   The last two go through `Party_HostUnreachable` (`0x1FA210`): only LobbyParty in a public
   online game migrates, any other party ends.
2. Everyone nominates a member (`0x2184F8`), `Party_MigrationFrame` (`0x218AE8`) counts. Without a
   result after `party_maxMigrationTime` (10 s) the lobby ends (`0x216178`).
3. The winner runs `Party_BecomeHost` (`0x1EC228`). The others accept its `partystate` because the
   sequence differs, which clears `+0x8`.

**When the host asks** (`+0x56EA`): the flag is set when a lobby is created (`0x20CFCC`), when a
countdown is aborted (`0x20F348`, `party_forceMigrateOnMatchStartRegression`) and at the lobby
start with `party_forceMigrateAfterRound` (`0x1F1860`). With enough players `Party_HostFrame` then
calls `0x2187F8` (`0x20F4DC`) instead of starting the countdown, so by default every new lobby
looks for a better host once. The same happens while `0x6FF0E8` returns false (file share write
running, meaning inferred) with `party_requestMigrateDuringAutoStartIfStreaming`. A finished
migration clears the flag: `Party_BecomeHost` on the new host (`0x1EC280`), `Party_MigrationFrame`
when the old host won (`0x219174`), `NetMsg_migrateto` (`0x2199EC`); `0x1E86C0` (in `0x1E85E8`)
clears it as well. These are all byte, halfword and word stores that hit `+0x56EA`.

**Who may host** (`Live_IsGoodHost`, `0x697B20`, arguments probably controller and slots): false if

- the NAT type from Demonware is 3 (`0x697CC4`),
- the allow-host byte `0x1FE0908` is clear. The Live init sets it (`0x68E56C`); `SV_ServerThread`
  clears it for good through `0x68C2B8` when most players lag out (see *Lagging host* below),
- the host ratio from the stats fails (`0x6ABF30`: `MATCHES_HOSTED*` and `MATCHES_PLAYED*` against
  `allowHost_matchesHostedRatio`, `disableHost_matchesPlayedRatio` and the dvars next to them),
- Demonware's network doesn't run: the bdNet object `[0x2762C28]` has byte `+4` clear or its state
  `+0x9C` isn't 2. Its start (`0x81C310`) sets 2, start and pump errors (bind, socket, DNS, IP or NAT
  discovery) set negative values, `0x81A490` sets 0. The restart `0x2723D0` goes through that, among
  others from the sign-out path (`0x6941F0`, `XBOXLIVE_SIGNEDOUT`),
- the bandwidth the slots need (`0x3A5488`) exceeds the measured one `[0x2002748]` (`0x697C24`; -1,
  unknown, passes).

Callers: `Party_StayHost` (`0x2162BC`, ends the lobby with `@MENU_NOGOODHOST` after a won vote),
matchmaking (`0x1F7228`), the own nomination (`0x218274`, `0x218690`) and `0x1EAF08`.
`Party_StayHost` passes `*(*(party + 0) + 0x7B0)` and the sum of `*(*(party + 0) + 0x48)` and
`*(*(party + 0) + 0x4C)` (`0x2162A0`, all `lwz`); the nomination adds the same two (`0x218584`).
Traced statically, not seen on a console.

**Lagging host** (`sv_endGameIfISuck`, default 1, "End the match if most of the players are lagged
out"): in a public online game `SV_ServerThread` keeps a ring of the last 200 server frames
(`0x1703954`, index `0x1703A1C`). A frame is marked when more than 2 clients are there and more of
them are lagged out than not (`0x3F031C`). Above 100 marked frames (`0x3F0400`) the host clears the
allow-host byte and queues `hostmigration_start` (`0x3F0530`). The command's client registration is
the empty stub `0x3996D8`, its server handler `0x3E02C8` (OPD `0xB4AD60`) calls
`SV_MigrationStart` (`0x3F2AF8`) in a public online game, unless `0x68F1A8` is false or a migration
already runs (`0x172F47C`, read by `0x3F11C0`), and `0x3F0FC8` (`EXE_MATCHENDED`, `hostquit`)
otherwise. `SV_MigrationStart` needs fewer migrations than a limit (`[0x172F484]` < dvar
`[0x172F4E0]`) and more than 2 clients, sets `0x172F47C`, drops the clients with
`EXE_MIGRATIONDROPPED` and sends `mstart`: the match moves to another player. Traced statically,
not seen on a console.

The per-client classification (`0x3F00F0`–`0x3F0318`) splits the active clients (state `+0x00` = 5,
`+0x20` = 4) into two counts by comparing a per-client field (`~client + 0x4FCD0`, meaning unverified,
likely how far the client lags behind the server) against a server threshold (`+0x18` of a server
struct): `field >= threshold` counts as lagged (`r4`), otherwise ok (`r3`). A frame is marked only when
the total is more than 2 **and** `r4 > r3` (a strict majority lags). So no single client can push the
host over the 100-frame line: it needs a majority of the players to lag at once, and a member can only
make *itself* count as lagged by withholding its own traffic. Traced statically, not seen on a console.

**No client-reachable trigger.** A member cannot start an in-game migration with a command or packet.
`hostmigration_start` is a local command only: it is added with `Cmd_AddServerCommand` (`0x3998B8`, tail
call at `0x3E13D8`) into the console list `0x14648B0` and reached only through `Cbuf_AddText`, never over
the net. A networked client command goes `SV_ClientCommand` (`0x3E47B8`) → `SV_ExecuteClientCommand`
(`0x3E1B60`), whose `svcmds` whitelist (`0xB5DDA4`) holds only `userinfo` and `disconnect`; everything
else falls through to the game `ClientCommand` (`0x2D6140`), which handles only `say`, `say_team`, `mr`,
`follownext`, `followprev`, `where`, `callvote`, `vote` and `spawndebug_*` — no migration and no migrate
vote. The in-game migration messages (`mstart` … in table `0xB31910`) flow host → clients, not the other
way. The only clean trigger is host-side: the console command, or the GSC builtin `starthostmigration`
(`0x308848`) that just runs `Cbuf_AddText("hostmigration_start\n")`. The member-reachable memory-safety
bugs in the host's packet path (the unchecked `Netchan_Process` fragment copy, re-journal 65) crash the
host rather than invoke `SV_MigrationStart`; a crashed in-game host goes unreachable, after which a public
match migrates and otherwise ends. Traced statically, not seen on a console.

**How a nominee is compared** (`NetMsg_nominee`, `0x21A944` ff.): `Party_SendNomination`
(`0x2164C8`) sends the nominee's xuid and four values. In this order: preferred flag (set wins),
a value that is probably the NAT type (`0x68FDA0`, lower wins), a further flag (set wins),
bandwidth (`0x68C2A8`, higher wins), then the current host, then the lower slot. The game always
nominates itself with preferred 0 (`0x2184F8`), but takes a 1 over from others.

`Party_StartLobby` sets the state of LobbyParty to `0x20` on every console, members included
(`0x1F1848`), so no countdown bit of the last lobby is left. A member's `+0x56E8` is not reset: it
keeps the closed vote of the last lobby until the first `partystate`.

During the countdown `IsPartyReady` (`0x47D9F8`) hides the vote. If the host vanishes then, its
members sit in a lobby without a map vote for up to 24 + 10 s.

Seen by players but not explained: a lobby that stays without a map vote after a migration. Two
states would look like that, neither is proven:

- LobbyParty active with `+0x5718` = 0 while the lobby menu is open. `IsPartyReady` hides the vote
  in state 4, and `0x218AE8` returns before its time limit (`0x218CC4`), so a migration would never
  end. No path that leaves it like this was found.
- The private party loses its leader during a public lobby. `0x1F8388` then closes
  `menu_xboxlive_lobby` as well and queues `xstartprivateparty` to leave the lobby, a command that
  does nothing while `0x68C278` returns true.

## Demonware

Demonware hosts: `cod7-ps3-{auth,lobby}.{prod,dev,cert}.demonware.net`,
`cod7-stun.{us,eu,jp,au}.demonware.net`. Demonware logging goes through `bdLogMessage`
(`0x8773E8`, 650 calls, channels `info/`, `warn/`, `err/` + `dwNet`, `core/bytebuffer` …),
which makes the `bd*` classes easy to map by their channel/function strings.

## Remote inspect commands

`0xB41D50`, 8 entries `{name, opd, opd}`: `peek`, `dvar`, `checksum`, `procaddr`, `section`,
`dir`, `upload`, `mount`; dispatcher `0x650DC0` (`InspectCmd_Dispatch`, guess). Same table as
in SP/ZM — the analysis and the anti-cheat hypothesis are in
[../sp_zm/05-network.md](../sp_zm/05-network.md#remote-inspect-commands).
