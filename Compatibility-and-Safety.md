# Compatibility and Safety

## How it works with games

Combo ReMapper sends input to the game the same way a keyboard or mouse does. Whether a game accepts it depends on the game and, for online games, on its anti-cheat.

## Games the author has used it with

| Game / platform | Status |
| --- | --- |
| PCSX2 emulator | Working |
| GTA San Andreas | Working |
| No More Heroes | Working |
| VRChat | Working |
| My Hero Ultra Rumble | Working |
| Lollipop Chainsaw RePop | Working |

This list comes from the author's own use. Test your own game before you rely on it.

## Emulators and console games

Emulators run on your computer and read the keyboard, mouse and controllers like any other program, so Combo ReMapper can control them in the same way.

- Use the **emulator's own controls first**. Use Combo ReMapper for what that screen can't do: turn a combo into one key, hold something for you, or repeat fast.
- Only the emulators in the list above have been tested. Others may need a different **Target program** name and **input mode**.
- Use it only with games and emulators you are allowed to use, and follow their rules.

## Anti-cheat

Every game's anti-cheat treats input scripts differently, and some games ban remapping tools even when they are used for accessibility.

- Many indie games, older titles and games without anti-cheat are usually fine.
- Games with Easy Anti-Cheat, BattlEye or kernel-mode anti-cheat may detect the script.
- Competitive online games such as Valorant, Apex Legends, Fortnite and PUBG typically ban all input remapping.

**Do not use Combo ReMapper in online or competitive games.**

Before using it with a new game:

1. Check whether the game officially supports accessibility remapping tools.
2. Read the game's anti-cheat policy.
3. Test on a non-ranked or non-competitive account if you can.
4. Ask the accessibility community about that title.

## Safety features

- **Panic key.** Turns the whole remapper off and on at once and lets go of every held key. Default F8, and F2 in the ready-made left-hand profiles. It cannot be left blank.
- **Off means off.** While the remapper is off, none of your keys are caught: they go straight to the game or program like on a normal keyboard. Only the panic key, the status-box key (F7) and the window key (F12) stay active, so you can switch back on.
- **Focus-loss release.** When you switch away from the game (Alt+Tab, crash, minimize), held keys, toggles and auto-repeats stop so nothing stays stuck. This needs a Target program, and you can switch it off in Advanced Settings.
- **Stuck-modifier release.** If Windows thinks Ctrl, Shift, Alt or the middle mouse button is down while your fingers are not on it, and the program is holding nothing, the program lets it go after a short moment and writes a line to the log.
- **Exit.** Closing the program lets go of every key it was holding.

## About the AI

The code was written by an AI (Claude, made by Anthropic). The author had the idea, decided how it works, tested it and directed every change. It has not been professionally reviewed or audited, and it can have bugs. It is one plain-text script, so you can read it, or have someone you trust read it, before you run it. Scan it with your own antivirus like any download, because remapping tools can trigger false alarms. There is no warranty: use it at your own risk.
