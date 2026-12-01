# Quick Time Events

Quick time events (timed button prompts) are hard when you need fast, exact presses. These helpers make them easier without reading the screen.

**Use one key per button, and press only the key for the button the prompt shows.** A wrong button can end some mini-games.

## Ready-made rows

| Prompt | Row mode | Combo | What happens |
| --- | --- | --- | --- |
| Mash a button | **Press** | `burst:x,30,40` | One press sends 30 presses of `x`, 40 ms apart (about 1.2 seconds), then stops |
| Mash left and right | **Press** | `alt:x/c,30,40` | One press alternates `x` and `c` 30 times |
| Hold a button | **Press** | `hold:x,1000` | One press holds `x` for 1 second, then lets go |
| Mash for as long as it takes | **TglTurbo** | `x` | Press once to start, press again to stop |
| Mash while you hold the key | **Turbo** | `x` | Repeats only while you hold the trigger |

## Tuning

- `burst:x,30,40`: change `30` for how many presses and `40` for the milliseconds between them.
- `hold:x,1000`: change `1000` for how long to hold, in milliseconds.
- The **panic key** stops a burst at once.

## Let the wizard do it

The setup wizard can make these rows for you. Tick the mash, alternate and hold options.

## A ready-made profile for the RPCS3 emulator

The program comes with a profile called **QTE helper (RPCS3 face buttons)**. It puts the four face buttons on the keys 1 to 4 and adds an alternate mash, a one-second hold and two keep-mashing keys. Copy its `.ini` file into your `profiles` folder.

It uses the PlayStation-style layout of V, X, B and C from the RPCS3 emulator. If your game uses other keys, change the letters in the rows.

## Tips

- Try the rows once outside a tense moment, so you know how long a burst lasts.
- If prompts are missed because taps are too short, raise **Extra press time** in Settings.
- Games differ. Test your game before you rely on a row.
