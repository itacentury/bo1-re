# 05 — Network (SP/ZM)

Only Zombies is played online (co-op over the same client/server code as MP). The
connection path and `msg_t` are the same as in [../mp/05-network.md](../mp/05-network.md).

| Address | Function |
|---|---|
| `0x5589F8` / `0x558A38` / `0x558A78` | `MSG_WriteByte` / `WriteShort` / `WriteLong` |
| `0x558AD0` | `MSG_ReadByte` |
| `0x557C58` / `0x558C10` | `MSG_WriteBits` (pattern-based, guess) / `MSG_ReadLong` |
| `0x4F18C0` | `CL_ParseServerMessage` |
| `0x4EB330` | `CL_ConnectionlessPacket` |
| `0x4E3780` | `CL_CheckForResend` |
| `0x4C9FE8` | `SV_ConnectionlessPacket` (getchallenge/connect/getinfo/getstatus) |
| `0x4C9D38` | `SVC_Status` — a separate function here, inlined in MP |
| `0x4BEEB0` | `SV_GetChallenge` |
| `0x4C0BC8` | `SV_DirectConnect` |
| `0x78E5C8` | `bdLogMessage` (Demonware) |

## Protocol version and the German region lock

`0xA5BEC8` (name inferred) is the protocol version. The boot function `0x372E68` (called from `main`
at `0x37A34C`) looks up the title ID in the table at `0xA36808` (stride `0x14`: title ID `+0x0`, two
content IDs `+0x4` / `+0x8`, language `+0xC`, flag byte `+0x10`). It stores `0x440`, and then `0xC40`
(`li r8,0xC40` at `0x37313C`) if the flag is set. Only BLES01033 (German) has it. MP has the same flag
in its table (`0xB3F3B8`), but does not read it there and always stores `0x40` (`0x55E144`).

Read by the session search (`0x611DEC`), the hosted session (`0x613328`, `0x6135E4`),
`NetMsg_joinParty` (`0x51F35C`, answers `partyJoinFailedWrongNetcode`) and `SV_DirectConnect`
(`0x4C0CA4`), so the German version only plays zombies with itself. Traced statically.

The playlist version (`0x139148C`, name inferred, getter `0x3DF7B8`) is a second check next to it: the
playlist parser stores it (`0x3E5AB8`), and among others the session search (`0x611DF8`), the hosted
session (`0x6135F0`) and `NetMsg_joinParty` (`0x51F55C`, `0x51FAE8`; answers `playlistIsOld` or
`playlistIsNew`) read it. Whether the German playlist file has another version is not known.

After the connect the client still compares its server script checksum with the host's
(`CG_RegisterGraphics`, `0x5406F0` ff., the host's at `0x1709AC0`). Whether the German scripts
differ is not known.

## Party handler tables

Three of MP's five tables exist: `0xA3E0A8` (25 entries, lookup `0x4FD958`), `0xA3E178` (18
entries, lookup `0x511EC8`) and `0xA3E210` (`findbest/nominee/nomresend`, the vote for a new host,
lookup `0x522AD0`). `0x4FD958` asks them in this order. Missing: `migrateto` (hands over a running
match in MP), `mhead/mstart/mstate/mdata` and `mack/mhack/mrate/mtoack`.

## Party struct

`LobbyParty` is at `0x17218A8`, `GameParty` at `0x1724228`. The offsets come from the functions
matched with MP (see [functions.csv](../../data/sp_zm/functions.csv)) and are static only:

| Offset | MP | Field |
|---|---|---|
| `+0x8` | `+0x8` | a vote for a new host is running |
| `+0xC` / `+0x10` | same | migration sequence / start of the vote |
| `+0x1028` | `+0x11B0` | members, 4 × `0x108` (MP 18 × `0x220`) |
| `+0x15DC` | `+0x53CC` | ban list, 16 × `0x24`: name `+0x0`, time `+0x20`; only used in `LobbyParty` |
| `+0x1878` | | host index (likely) |
| `+0x18FE` | `+0x56EA` | the host wants to look for a better host |
| `+0x1920` | | the local player hosts it |
| `+0x1928` / `+0x192C` | `+0x5714` / `+0x5718` | active / running, also required by `Party_IsHost` (`0x4FA070`) |
| `+0x1939` / `+0x193C` | `+0x5725` / `+0x5728` | own ready state / when it was last sent |
| `+0x19AC` | | party id |
| `+0x19D0` | `+0x57DC` | state bits, as in MP |
| `+0x19D4` | | linked party |

Member fields are where MP has them: status byte `+0x0` (used if above 2), xuid `+0x10`, name
`+0x18`, clan tag `+0x5C`, rank `+0xC8`, prestige `+0xCC`, ready byte `+0xE0`.

`party_minplayers` and `party_maxplayers` only take 1 to 4 (defaults 2 and 4), `com_maxclients`
too; it takes the place of MP's `sv_maxclients`. The branch MP mods patch to force the host is
`0x51BFEC` (`beq cr1`, `0x4186FBF0`) in `0x51B978`.

## Lobby start

Traced statically (journal 74), names inferred; that patching check 3 lets a lobby start alone is
confirmed on a console. In a public lobby `Party_HostFrame` (`0x51B978`)
only starts the countdown if

1. there are at least `party_minplayers` members (`0x51C34C`),
2. enough of them are ready (`Party_CheckReady` `0x5155A8`, dvar `party_readyPercentRequired`),
3. at least one member is on another console (`0x51C3F0`, `beq cr6`). MP has no such check at this
   place. `Party_GetStatusText` (`0x5006C0`) has the same condition at `0x500C60` and then always
   shows `MENU_WAITING_FOR_1_MORE_PLAYER`, so `party_minplayers` 1 and 2 look the same alone.

**Private and system link lobbies** (journal 75) start with the menu's start button. It opens
`startmatch_popup` (`PLATFORM_MIN_ONE_REMOTE`) if `aloneinlobbyignoresplitscreen( 1 )` (`0x43B5E8`) is
true and runs `xpartygo` otherwise. That is read in the PC version's menus; the PS3 ones seem to
differ, because the popup still opens there with the function patched to return 0.
`xpartygo` (`0x4EE098`) itself doesn't check for local players there.

**In the match** `SV_WakeServer` (`0x4CD220`) counts the clients with a state above 1. With exactly one
it calls `Com_Error` with `EXE_TOOFEWPLAYERS` (`0x4CD944`), if `onlinegame` or `systemlink`,
`sv_running`, `ui_ethernetLinkActive` and `all_players_are_connected` are set. MP doesn't have the
string. Confirmed on a console: with the branch at `0x4CD948` patched, a public match runs alone.

**Ready state**: `xpartyready` sets the own state and sends `ready <0/1>` to the host.
`NetMsg_ready` (`0x5210E0`) stores it in the member (`+0xE0`) and sends partystate if it changed. A
member compares its own state with its entry in the party and sends it again every 200 ms while they
differ (`0x50AFB4`), so a host that only writes the byte is overruled.

## Host migration

The lobby's vote for a new host works as in MP (see
[../mp/05-network.md](../mp/05-network.md#host-migration)). Traced statically (journal 76), names
inferred, not seen on a console.

| Address | MP | Function |
|---|---|---|
| `0x523D18` | `0x2187F8` | `Party_StartHostMigration`, `findbest` to all members |
| `0x523A40` | `0x2184F8` | `Party_NominateHost`, the own vote |
| `0x522C30` | `0x2164C8` | `Party_SendNomination` |
| `0x5249F0` | `0x21A3E8` | `NetMsg_nominee`, same comparison: preferred, NAT type, flag, bandwidth |
| `0x523EC0` | `0x218AE8` | `Party_MigrationFrame` |
| `0x5229C8` | `0x216260` | `Party_StayHost` |
| `0x5099C8` | `0x1FA210` | `Party_HostUnreachable` |
| `0x60E470` | `0x697B20` | `Live_IsGoodHost` |

`Party_HostFrame` starts the vote instead of the countdown while `+0x18FE` is set (`0x51C3F4`,
`0x51C60C`). `findbest` (`0x524998`) is accepted from any member, the handler has no host check.

`Live_IsGoodHost` checks the NAT type (`0x60E5CC`), the allow-host byte `0x1C13D88` (`0x60E4C8`),
Demonware's network and the bandwidth (`0x60E690`), but not the host ratio. The controller comes from
`*(party + 0) + 0x200` (MP `+0x7B0`), the slots from `+0x48` and `+0x4C` as in MP.

The migration of a running match doesn't exist: there is no `hostmigration_start`.

## Server commands and configstrings

`CG_ExecuteNewServerCommands` (`0x12EA60`) asks `CL_CGameNeedsServerCommand` (`0x4D6048`, MP
`0x1A6F00`) for every new command and passes it to `CG_ServerCommand` (`0x12AEB8`, MP `0x164BB8`) if it
returns 1. Both switch on `argv(0)[0]` alone. Static, not confirmed on a console (journal 77).

`clc` is the pointer at `0x16F0EEC` with a stride of `0x31608`: last received command `+0x10140`, last
executed `+0x10144`, 128 commands of `0x200` bytes at `+0x10148` (MP `0x400` bytes).

| Command | Differs from MP | Handled in |
|---|---|---|
| `d <list>` | entries `<hex index> <hex length> <text>` back to back, 3149 (`0xC4D`) configstrings; MP has one `<index> <value>` and 2754 | `0x4D6760` |
| `3 <first> <count>` | clears configstrings, not in MP | `0x4D62A8` |
| `x`, `y`, `z` | split into 2 arguments instead of 3; joined in `0x16EB148` (MP `0xCF7FD0`) | `0x4D6604`, `0x4D69A8`, `0x4D690C` |
| `?`, `=`, `7`, `^` | client, entity, leaderboard and client number, unchecked or with a `Com_Error` | `0x12D7C8`, `0x12C44C`, `0x12C974`, `0x53A348` |
| `N <changes>` | same format, other stats buffer | `0x615898` (MP `0x6A1E20`) |

## Server clients

`svs.clients` is the pointer at `0x15F221C`, stride `0x3DDC0`: state `+0x0`, address type `+0x24`,
name `+0x11378`. Address type 2 is the host's own client: `banClient` (`0x4BD3B8`, body `0x4C2948`)
and `clientkick` (`0x4BD848`) skip it.

## Remote inspect commands

`0xA3FEF0` (also in MP at `0xB41D50`): `peek`, `dvar`, `checksum`, `procaddr`, `section`,
`dir`, `upload`, `mount`, each with **two** handler OPDs (`handler`, `handler2` in
`builtins.csv`). `peek` parses `%x %x` (address, length) from the tokenized command into a
per-controller state block (stride `0x5A0` at `0x01B68700`). The dispatcher `0x5F3920` is driven
from the per-controller online frame `0x5F8988`, next to the ban check (`Cmd_banCheck_f`,
`EXE_DEMONWARE_DISCONNECT`). Working hypothesis: backend-driven memory/integrity inspection
(anti-cheat), **not** a developer console — anything a mod patches can be read back by it.
