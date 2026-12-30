# SMB3 Career Mode

An unofficial **Career Mode** for Super Mega Baseball 3 on Steam. Create one player, get drafted or pick a team, and play only that player: bat, run, field or pitch, while the CPU plays everyone else. Earn skill points and a salary, buy traits, sign contracts, change teams and grow old, all in the game's own menus.

**This is an early alpha.** It has been played on one Linux computer (Steam's Proton) and never on Windows. Expect mistakes, and back up your save first.

## Before you install

- It works with **Steam build 7929432** of the game only.
- It is for **offline play only**. The game has no online play while the mod is installed; remove the mod to get it back. For this alpha, put Steam in Offline Mode too.
- It has nothing to do with Metalhead or EA, and they haven't approved it. EA's User Agreement doesn't allow changes to its games without permission, so **you use the mod at your own risk**.

## Install

1. Download the zip from this repository's **Releases** page and read [ALPHA-NOTES.md](ALPHA-NOTES.md).
2. Close the game and back up your save. The notes say where it is.
3. Copy `dinput8.dll` and the `smb3mods` folder from the zip into the game's folder, next to `supermegabaseball.exe`. (In Steam: right-click the game, Manage, Browse local files.)
4. On Linux, set the game's launch option to `WINEDLLOVERRIDES="dinput8=n,b" %command%`
5. Put Steam in Offline Mode and start the game. **Career Mode** is on the play menu.

[PLAYING.md](PLAYING.md) explains the mode.

## Uninstall

Close the game, delete `dinput8.dll` and the `smb3mods` folder and, on Linux, clear the launch option. The folder `smb3career` next to it holds your careers' settings and the logs. Your leagues stay in the save as ordinary franchises.

## Report a problem

Open an issue here. [ALPHA-NOTES.md](ALPHA-NOTES.md) says which files help.

## Licence

[MIT](LICENSE). The mod contains [MinHook](https://github.com/TsudaKageyu/minhook), which has [its own licence](LICENSE-MinHook.txt). No game files are included.
