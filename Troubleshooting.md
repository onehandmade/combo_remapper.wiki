# Troubleshooting

Always useful: the program writes errors and what fired to `combo_remapper.log` next to the script. Tray menu -> **More -> Open log file** shows it. If something broke, use **More -> Copy diagnostics** and paste the result into an issue.

| Problem | What to try |
| --- | --- |
| The program does nothing, or only shows a tray icon | Make sure it is **AutoHotkey v2** (not v1) and that the script is in a normal folder, not inside a zip. Accept the Windows prompt (UAC) when it asks for administrator rights. If you can't, start it with `/noadmin` or set `RunAsAdmin=0` in `remapper_global.ini`. If a *startup problem* window appears, copy its text into an issue. Check that your antivirus has not blocked it. |
| Keys do nothing in the game | Check the **Target program** name in Task Manager, run the program as Administrator, or try another input mode. |
| One key does nothing at all | Another row, the panic key or another hotkey may already use it. Tray menu -> More -> **Check combos** will tell you. |
| Keys still seem blocked after turning the remapper off | Update to 9.8 or newer. Older versions still caught the keys while the remapper was off. If it still happens, check that the status box says *REMAPPER: DISABLED*, then copy the diagnostics. |
| Timed prompts or short taps are missed | Raise **Extra press time** in Settings. |
| A held key got stuck | Press the panic key. |
| A normal left click opens links in a new tab (for example in Chrome) | A Ctrl, Shift or middle button is probably stuck. Press the panic key. Since 9.6 the program also lets go of stuck modifiers by itself after a moment. If it still happens, copy the diagnostics while it is happening. |
| The program does not start with Windows | See below. |
| The wizard doesn't appear | Open it from the tray menu. It stops appearing at start after you press **Don't ask again**. |
| The program is in the wrong language | Pick the language in Settings or the tray menu. |

## Auto-start with Windows

Tick **Auto-Start with Windows Startup** in Settings. It works at once and a short notice tells you how it was set up.

The program tries a **scheduled task** first (named `ComboReMapper_AutoStart`). It starts about 5 seconds after you log on, with administrator rights and no UAC prompt. If that cannot be made, for example because the program is not running as administrator, it falls back to a **start-up entry** in the registry. That way Windows may show a UAC prompt at each start.

If it does not start:

1. Tick the box again and read the notice.
2. Open the log and look for lines starting with `Auto-start:`. After a restart the log should contain `started by Windows auto-start`.
3. Make sure the program was running as administrator when you ticked the box.
4. If you moved or renamed the script, or reinstalled AutoHotkey somewhere else, untick the box and tick it again. The task remembers the old paths.
5. Keep the script on a drive that is there at logon, not a USB stick or network drive.
6. In Task Scheduler, look for `ComboReMapper_AutoStart`. Right-click it and choose *Run* to test.
7. Locked-down work or school PCs may not allow tasks or start-up entries.

If it is still not working, send the `Auto-start:` lines and the notice you saw in an issue.

## Files the program uses

| File or folder | Purpose |
| --- | --- |
| `Combo_ReMapper_9_8.ahk` | The program. |
| `profiles\` | One `.ini` file per profile or page. |
| `lang\` | Extra languages as `.po` files, and the exported template. |
| `remapper_global.ini` | Program-wide settings such as language, look, Run as Administrator and logging. |
| `combo_remapper.log` | Errors and what fired. Starts a new file after about 250 KB. |
