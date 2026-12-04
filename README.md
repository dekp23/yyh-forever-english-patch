# YYH Forever Redux: English patch for Yu Yu Hakusho Forever (PS2)

A full English fan translation of **Yuu Yuu Hakusho Forever** (PlayStation 2, Japan, SLPS-25499), with optional extras: Unlock All and proper 16:9 widescreen.

**Download:** see [Releases](../../releases). Patches only. No ISOs are provided; you need your own copy of the game.

## Pick one patch

All three apply to the same clean Japanese ISO.

| Patch | What it does | Use it for |
|---|---|---|
| `YYHForeverRedux_Translation_v1.1.xdelta` | English translation only | Translation only |
| `YYHForeverRedux_Redux_v1.1.xdelta` | Translation + Unlock All built in + widescreen support (toggled with a PCSX2 cheat) | **PCSX2 (recommended)** |
| `YYHForeverRedux_Redux_Widescreen_v1.1.xdelta` | Same as Redux, with 16:9 always on | Real PS2 / OPL, or no cheats |

## How to patch

1. Dump your Japanese disc to a single `.iso` and check it:
   - Size: 4,294,410,240 bytes
   - MD5: `cf9db537b02e42c4190289879d99a1cb`
2. Apply the patch with xdelta UI, Delta Patcher, or xdelta3:
   ```
   xdelta3 -d -s "Yuu Yuu Hakusho Forever (Japan).iso" PATCH.xdelta output.iso
   ```
3. Check the result:

| Patched ISO | MD5 |
|---|---|
| Translation | `f618ae01ea9e2aa016a446f014b9e1a5` |
| Redux | `d364047f1f9e68f1d51a5801b675ab5a` |
| Redux Widescreen | `b6f8cf6a2442903affc612eb5b2a1e73` |

If your source MD5 doesn't match, the patch will fail or produce a broken game.

## What's translated

- All menus, options, memory card screens, Genkai's Dojo lessons and tutorials
- Menu graphics: title, mode select, character select, options, archives, tournament, training results, PASS / TRANSFORM stamps
- Story mode: narration, pre/post-fight scenes, episode title cards, episode previews, endings
- In-battle lines, win quotes, announcer lines
- Spirit Archives (figures, phonograph, art gallery) and the Spirit Beast (Puu)

The opening song lyrics are left in Japanese on purpose. Names follow the English dub where it matters (Jorge Saotome, Masked Fighter).

## Redux extras

**Unlock All:** every character, costume, stage, story saga/episode and Spirit Archives item unlocks when you reach the Mode Select screen. Save once to keep them. Existing saves load normally.

**Widescreen 16:9**
- 3D is rendered wider instead of stretched.
- 2D menus, text, dialogs and the HUD keep their original shape (centred).
- Full-screen 2D backgrounds and bars still fill the screen.
- Known limits: a few 3D objects now overlap 2D that used to sit beside them (part of the "Seven Tools" logo is behind the 3D case), and some title-screen art that was off-screen in 4:3 shows at the sides.

## PCSX2 cheats

| File | For | Cheats |
|---|---|---|
| [`cheats/2559F522.pnach`](cheats/2559F522.pnach) | Redux ISO | `Redux\Widescreen 16:9` |
| [`cheats/32AF09E8.pnach`](cheats/32AF09E8.pnach) | Translation ISO or the Japanese disc | `Redux\Widescreen 16:9 (3D only)`, `Redux\Unlock All` |

The Redux Widescreen ISO needs no cheats.

1. Copy the `.pnach` into PCSX2's `cheats` folder (usually `Documents\PCSX2\cheats`; portable installs: next to `pcsx2-qt.exe`).
2. Right-click the game, open **Properties → Cheats**, tick **Enable Cheats** and the cheat you want.
3. For widescreen, also set **Graphics → Aspect Ratio** to **Widescreen (16:9)**.

## Notes

- Controls follow the Japanese convention: **Circle = confirm, Cross = back**.
- Tested in PCSX2.

## Credits

- Translation, graphics, tools and patches: **dekp23**
- Earlier English fan translation, parts used with permission: **@Natsumahoraga1637** (in-battle lines, a set of story lines, menu wording, training result and stamp graphics)

This is a non-commercial fan project. Yu Yu Hakusho and Yu Yu Hakusho Forever belong to their respective owners.
