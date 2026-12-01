# Getting Started

This page takes you from nothing to a working profile in a game.

## What you need

- Windows 10 or 11.
- [AutoHotkey v2](https://www.autohotkey.com/). It must be **v2**, not v1.
- The Combo ReMapper script (`Combo_ReMapper_9_8.ahk` or newer).

## Install

1. Install AutoHotkey v2.
2. Put the script in **its own folder** (not inside a zip file) and double-click it.
3. Accept the Windows prompt (UAC) when it asks for administrator rights. This is the default, and you need it if your game runs as administrator.
4. A tray icon appears near the clock.

The program keeps its profiles in a `profiles` folder next to the script. If the script's folder cannot be written to (for example Program Files), it uses `%AppData%\ComboReMapper` instead.

## Make your first profile with the wizard

On the first start a welcome window offers the **setup wizard**. You can also open it from the tray icon -> **Setup wizard...**.

1. **Pick your hand.** The wizard chooses keys that hand reaches easily. For the left hand that is F, G, X, T, B and the number keys. For the right hand it is J, K, L, U, I, O, H, N, M and the number pad.
2. **Name the profile** and pick the game from the list of open programs. This is the **Target program**. The profile only reacts while that program is in front.
3. **List the keys the game already uses.** The wizard never takes those.
4. **Tick what you want one key to do:** walk forward, auto-click, auto-press a key, hold Shift, hold Ctrl, or Shift + Space together.
5. Press **Create profile**, read the summary and confirm.

The **What does everything do?** button explains every question, and each box has a hover tip.

## Play

1. Start your game.
2. Press **F1** to see your keys on the cheat sheet. Press it again to see the exact combos, and a third time to close it.
3. Press the keys you set up.
4. If anything goes wrong, press the **panic key**: **F2** for the left-hand setup or **F8** for the right-hand one. It switches the whole remapper off and lets go of every held key. Press it again to switch back on.

While the remapper is off, none of your keys are caught. They work exactly like on a normal keyboard.

## Use a ready-made profile

Copy a profile's `.ini` file into the `profiles` folder next to the script. Then pick it in the main window, or from the tray icon -> **Switch profile**. You can also use **Import** in the main window to paste a profile you copied.

## If the game ignores your keys

1. Check the **Target program** name. Open Task Manager and compare it with the game's real program name.
2. Try another **input mode** (Game, Classic or Hybrid) in Settings or the tray menu.
3. Run the program as administrator if the game does.
4. Raise **Extra press time** in Settings if short taps are missed.

More help is on the [[Troubleshooting]] page.

## Next steps

- [[Modes and Combos]] to build your own rows.
- [[Accessibility Tools]] for the tremor filter, keyboard mouse and one-button control.
