# Modes and Combos

Every row in the main window is:

> **Trigger** → **Combo**, with a **Mode**

You press the **trigger** (a key, a mouse button or a controller button). The program sends the **combo** to the game. The **mode** decides how the trigger behaves. Rows only react while the **Target program** is in front. Leave the target empty (or write `(any)`) to react in every window.

## The buttons next to a row

- **Set** listens for your next key press and fills in the trigger.
- **Auto** records the keys you press into the combo.
- **On** switches a single row on or off.
- Right-click a row to test-fire it, set the repeat interval, insert mouse actions, edit its note, duplicate it or clear it.

## Modes

| Mode | What it does |
| --- | --- |
| **Hold** | Sends the combo while you hold the trigger and lets go when you release. |
| **Toggle** | Press once to hold the keys down, press again to let go. |
| **Press** | One quick press of the combo each time. |
| **Turbo** | Repeats the combo quickly while you hold the trigger. |
| **TapHold** | A quick tap sends the first key, holding sends the second. |
| **DblTap** | Two quick presses (within 0.35 seconds) send the combo. |
| **TglTurbo** | Press once and the combo repeats by itself, press again to stop. |

## Which mode should I use?

- Walking forward for a long time: **Toggle** with `w`.
- Clicking or mashing without holding anything: **TglTurbo**.
- A combination you would otherwise hold (Shift + Space): **Press** with a `down:`/`up:` combo.
- Something that should only happen while your finger is on the key: **Hold** or **Turbo**.
- Two actions on one key: **TapHold** (tap or hold) or **DblTap** (double tap).

## Combo words

Separate words with commas.

| Word | Meaning |
| --- | --- |
| `w`, `shift`, `space`, `f5` | Keys by name |
| `d150` or `150` | Wait 150 milliseconds (a single digit is a real key) |
| `mlc` `mrc` `mmc` | Left, right and middle click |
| `mdc` | Double click |
| `mdown` `mup` | Hold and release the left button |
| `mwd5` `mwu5` | Scroll down or up 5 notches |
| `m10,-5` | Move the mouse 10 right and 5 up (relative) |
| `mx400,300` | Move the mouse to screen position 400,300 |
| `mm200,0,500` | Smooth move: 200 px right over 500 ms |
| `mshake12,600` | Camera shake up to 12 px for 600 ms |
| `mwave0,30,600,15` | Waggle up and down 30 px every 15 ms for 600 ms |
| `mh300,0` | Steady move of 300 px per second while a Hold row is held or a Toggle row is on |
| `down:q` `up:q` | Hold a key (or a mouse button such as `lbutton`) across several steps, then let go |
| `burst:x,30,40` | Press `x` 30 times, 40 ms apart |
| `alt:x/c,30,40` | Alternate `x` and `c` 30 times |
| `hold:x,800` | Hold `x` for 800 ms, then let go |

`burst`, `alt` and `hold` work in the Press, Turbo, TglTurbo and DblTap modes.

## Recipes

| I want | Combo |
| --- | --- |
| Shift and Space together | `down:lshift,d30,space,d40,up:lshift` |
| Hold a key for half a second | `down:e,d500,up:e` |
| Tap a key three times | `e,d60,e,d60,e` |
| Double click | `mdc` |
| Hold right click for 1 second | `down:rbutton,d1000,up:rbutton` |
| Ctrl and scroll (zoom) | `down:lctrl,mwd1,up:lctrl` |
| Copy / paste | `down:lctrl,c,up:lctrl` / `down:lctrl,v,up:lctrl` |
| Alt and Tab | `down:lalt,tab,d100,up:lalt` |
| Scroll, then click | `mwd3,d50,mlc` |
| Walk forward, then turn | `down:w,d1000,down:a,d200,up:a,up:w` |
| Drag with the mouse | `mx400,300,mdown,d50,mm200,0,500,mup` |
| Hold a key and wiggle the mouse | `down:lctrl,mwave0,30,600,15` |
| Hold a key and use the wheel | `down:q,mwd2,d40,mwu2,d40` |
| Auto-click | mode **TglTurbo**, combo `mlc`, interval 20 |
| Auto-mash a key | mode **TglTurbo**, combo `e`, interval 20 |
| Walk forever | mode **Toggle**, combo `w` |

## Row notes and the cheat sheet

Right-click a row and choose **Edit Row Note...** to give it a plain name such as "Walk forward". Notes show up in the cheat sheet, in one-button control and in the status box when the row fires. Press **Apply** to save the profile.

## Profiles and pages

A profile is one set of rows saved as an `.ini` file in the `profiles` folder. In **Settings -> Pages...** you can line up several profiles as pages and switch between them with a **Next-page key** (and an optional **Previous-page key**). Held keys are let go on every switch.

**Auto-switch Profile by Game** changes profile for you when you switch to a game whose profile has that target program. **Export Profile** copies a profile to the clipboard and **Import** brings it back, so profiles are easy to share.

## Check your work

Tray menu -> **More -> Check combos** looks for typos and mistakes in your rows.
