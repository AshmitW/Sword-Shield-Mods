# Sword and Shield mods

Patches for Sword (title ID `0100ABF008968000`), version 1.3.2, for Switch emulators that load IPSwitch `.pchtxt` patches (yuzu family: Lichi, Eden and others).

## 60 fps at normal speed

`60fps/1.3.2.pchtxt` runs the game at 60 fps without speeding it up.

Other 60 fps patches make the game update twice as often, so anything that counts frames runs at double speed. In battles this skips animations, halves how long messages stay up, and can soft-lock a battle. This patch keeps those frame-counted parts (battle logic, battle and dialogue text, menu hold-to-scroll) at their original 30 fps pace while the game draws at 60 fps. Battles, text and menus play out with the same timing as the unmodded game.

### Install

1. Copy `1.3.2.pchtxt` to `load/0100ABF008968000/60fps/exefs/` in your emulator's data folder.
2. Disable every other frame-rate mod for the game.
3. Make sure the game is updated to 1.3.2.

### Known difference

The battle camera still moves 30 times a second, so camera pans in battle are not 60 fps smooth. Everything else on screen, including the battle models, animates at 60 fps.

## Credits

The scheduler part of the 60 fps patch is a port of the `sword_shield_scheduler` rule from [seedds/nxnative](https://github.com/seedds/nxnative).
