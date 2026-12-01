# Accessibility Tools

Open **Settings -> Accessibility tools...** (or the tray menu). These settings are kept for the whole program, not per profile.

## Edit while in the game

Press the **window key** (default `F12`) to bring the Combo ReMapper window in front of the game. Press it again to hide it and go back. Double-clicking the tray icon does the same.

- While the window is in front, the row keys are switched off, so you can type in the boxes without anything firing. They come back when you return to the game.
- The game must run in **windowed or borderless** mode. A game in exclusive fullscreen can hide any window.
- Switching away from the game also lets go of held keys and toggles, so nothing stays stuck while you edit. This needs a Target program.
- Closing the window with the X exits the program. Use the window key to hide it.

## Tremor filter

Helps if your hand shakes or you press keys by accident.

- **Ignore a repeat press within (ms).** After a press is accepted, another press of the same trigger inside this time is ignored. Try 150 to 400. 0 is off.
- **Key must be held for (ms).** A press only counts if you keep the key down this long. 0 is off.

It does not apply to **DblTap** rows, because those need two quick presses.

## Keyboard mouse

Moves the cursor and clicks with the keyboard, for when using a mouse is hard. Turn it on and off with its own key (default `F11`) or the tray menu: **More -> Keyboard mouse on / off**.

| Action | Default key |
| --- | --- |
| Move up / left / down / right | `E` / `S` / `D` / `F` |
| Left / right / middle click | `Q` / `W` / `R` |
| Scroll up / down | `T` / `G` |

- Hold a click key to drag.
- The cursor speeds up the longer you hold a movement key. You can switch that off. **Speed** is in pixels per second.
- The keys only act while the keyboard mouse is **on**. The panic key turns it off at once.
- Change any key with its **Bind** button. A key left empty is not used.

## One-button control

One key steps through your actions, so a single switch or button is enough.

1. Press the switch key. A list of this profile's actions appears.
2. **Automatic mode:** the highlight moves down the list by itself. Press the key when the action you want is highlighted.
   **Step mode:** tap the key to move to the next action, and hold it for about 0.7 seconds to choose.
3. The chosen action runs as if you had pressed its own key.

It works best with **Press**, **Toggle** and **TglTurbo** rows. The list shows each row's note, then its mode, so give your rows clear notes. It closes by itself if nothing is chosen. You can set the speed in milliseconds per step. Tray menu item: **One-button control menu**.

## Controller

The controller is **off by default**. In **Settings -> Controller...** you can pick the controller type (there is a PS4 pad setting and a starter profile) and set the sticks. Buttons, the d-pad and sticks can trigger combos, and a stick can move the mouse.

## Languages

Pick the language in Settings or in the tray menu (More -> Language). To make your own, press **Export template** in Settings. It writes `lang\template.po`. Translate it, put `# Language: Your language name` on a comment line at the top, and add the file with **Add language file...**. You can add several files at once.
