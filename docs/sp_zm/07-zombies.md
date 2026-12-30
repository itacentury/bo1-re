# 07 — Zombies and campaign specifics

## Where Zombies lives

Almost nowhere in the EBOOT. Zombie-specific native code is limited to two GSC builtins
(`setzombiename`, `setzombieshrink`) and about 20 dvars:

- mode switches: `zombiemode`, `zombietron` (Dead Ops Arcade), `zombiemode_path_minz_bias`,
  `sv_zombietime`, `zombieStopSplitScreen`
- unlocks: `zombietron_discovered(_override)`, `zombiefive_discovered(_override)`,
  `zombiefive_norandomchar`
- presentation: `cg_showZombieMap`, `cg_showZombieControls`, `cg_ScoresColor_Zombie`,
  `compassObjectiveIcon{Width,Height}Zombie`, `r_zombieDisable{Earth,Slide}Effect`,
  `r_zombieNameAllow{Dev,Friends}List`, `allow_zombies_german`

Rounds, perks, the box, power-ups and so on are GSC scripts in the fastfiles — Zombies mods are
mostly script mods that call the builtins in [04-gsc-vm.md](04-gsc-vm.md). The string
`BlackOpsZombie` is referenced by `0x4C45A8`, which also reads `mapname`, `g_gametype` and
`protocol` (server/game info setup).

### Ending a game

When the last player dies, the scripts send `level notify("end_game")`: `_zombiemode.gsc` waits
for it and shows GAME OVER. Dead Ops Arcade uses another name: `_zombietron_main.gsc` waits for
`level notify("end_the_game")`. What follows depends on the match, in both scripts:

- `level.onlineGame || level.systemLink`: `ExitLevel(false)` (`0x2B9218`), back to the lobby.
- otherwise (solo, local split screen): `MissionFailed()` (`0x2AE988`), the map restarts.
  Silinium's End Game sent the notify and restarted a game this way (seen on a console).

The pause menu takes other ways:

| Entry | Match | Action |
|---|---|---|
| Quit | solo | `disconnect` |
| Quit | host in split screen, system link, online | menu response `endround` |
| Restart Level | solo, local split screen | `fast_restart` (`0x4BDC78`), then `0x4BC7D0` in the server frame |

`_ingamemenus.gsc` takes `endround` from any player, without checking for the host, and calls
`_cooplogic::forceEnd()`, which ends with `ExitLevel(false)` after about 4 seconds, without GAME
OVER. `fast_restart` itself has no check for online matches (not tried there). A client can't
trigger it: `ClientCommand` (`0x26CFF8`) has no restart and no `callvote`.

All of this was read in the PC version (`common_zombie_patch.ff`, `zombietron_patch.ff`, and the
mod tools' `raw` folder for `_ingamemenus.gsc`, `_cooplogic.gsc` and the menus); the PS3 scripts
and menus were not compared. How to send a notify from native code is in
[04-gsc-vm.md](04-gsc-vm.md#notifies).

### The main menu is a level

The menus run on the map `frontend` (the game also treats `menu_*` maps as menus, `0x39CB78`),
with a local server and scripts. So `cl_ingame` and `sv_running` can be 1 in the main menu and in
the lobby, unlike in MP; `mapname` tells the two apart.

### No game keyboard

`UI_OpenKeyboard` has no counterpart. The cellOskDialog imports exist (cellSysutil, see
`imports.csv`), and the game registers one sysutil callback, in slot 0 (`0x37A2F8`).

## Campaign-only native systems

- **AI**: actor (115) and sentient/threat-bias (11) method tables; `ai_*` dvars.
- **Save game**: UI commands `writeSave`, `savegameshow`, `setSaveExecOnSuccess`, server
  commands such as `update_sv_savegameavailable`, GSC `commitsave`.
- **Main-menu terminal** (the CIA computer with `dir`, `cat`, `zork`, `doa`, `3arc`, `alicia`…):
  `{name, handler}` table at `0xA56AD8`, 25 commands, lookup `0xCE720`. Handler names in the
  symbol ELF: `Terminal_<name>`.
- **Microfiche / credits** UI commands (`microfiche_start`, `credits_start`).

## Online pieces

No in-game store and no theater recording (`sceNpCommerce2`, `cellRec` are not imported).
See [05-network.md](05-network.md) for the co-op network path.
