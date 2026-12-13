# Rayman Legends training room (no .NET)

Brings the challenges back by adding a "Training" painting to the game.
`patch_PC.ipk` is the mod file taken from RLCM 3.1.3 by loriswit
(https://github.com/loriswit/rlcm). Nothing needs to run in the background.

MD5: `25c62f1f938b61c3915768e1255d7b17`

## Install (Linux, Steam)

1. Quit Rayman Legends.
2. In Steam: right-click Rayman Legends > Manage > Browse local files.
3. If a `patch_PC.ipk` is already there with a different MD5, rename it to
   `patch_PC.ipk.bak` so you can restore it later.
4. Copy this folder's `patch_PC.ipk` into the game folder.

Or from a terminal, inside this folder (`-i` asks before overwriting):

    cp -i patch_PC.ipk ~/.local/share/Steam/steamapps/common/"Rayman Legends"/

## Use

Start the game, jump into the **Training** painting, pick one of the five
challenges, then pick a level generator (this sets difficulty and default mode).

A sixth painting, "Going Down Web", could not be entered when we tried it.

## Uninstall

Delete `patch_PC.ipk` from the game folder, and restore your `.bak` if you made one.

## Not included

Choosing seeds and changing mode, goal or limit. For those, see
[RLCM for Linux: Rayman Legends challenge controls in Python](https://github.com/bserem/rlcm-python).
