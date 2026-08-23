# Settings, data, and backups

## Appearance and window behaviour

On a fresh installation, AutoClicker follows Windows’ app light/dark preference. The title-bar theme button then switches between the matching dark and light themes and saves that explicit choice for later starts. The layout is intentionally identical in both modes; only colours and contrast change.

The pin button keeps AutoClicker above other windows. **Remember whether the window is pinned** is enabled by default. When it is enabled, **Apply a remembered pin immediately on launch** controls startup timing. Turn immediate pinning off to let AutoClicker launch normally and become pinned only after the first click or key press in its main window. Turn remembering off to make every launch start unpinned.

The centre bar at the footer edge hides or shows the configuration area; compact mode also hides **Set as default** in Simple mode and is remembered between runs. The optional worker-priority setting is also remembered. The selected Simple/Advanced mode is remembered too.

The first launch starts centred. After that, AutoClicker remembers the main window's last normal position. It restores that position using physical screen coordinates and keeps the window inside a visible work area if DPI, monitor arrangement, or the available monitors have changed.

## Defaults

**Set as default** stores the full current **Simple-mode** setup, including:

- Interval, action, click type, repeat rule, and fixed position.
- Chosen keyboard input or custom sequence.
- Input-pulse duration, input jitter, and target-window restriction.
- Global hotkey and its modifiers.
- The Simple-mode hotkey and modifiers.

Advanced mode has its own global defaults and named profiles, so it does not inherit Simple-mode defaults. The Advanced footer and contextual menus control profile saving and inheritance.

In **Settings**, **Reset to defaults** opens a scoped reset chooser:

- **Reset Simple mode** restores the one-action startup configuration to its original values.
- **Reset Advanced mode** removes saved Advanced profiles and restores the General profile, while keeping Advanced global defaults.
- **Reset Advanced shared defaults** restores only the global Advanced values inherited by profiles and hotkeys.
- **Reset everything** restores all of the above and app-wide settings, including F6, a 100 ms interval, a 3 ms input pulse, no target restriction, Normal worker priority, disabled RGB lighting, and enabled crash recovery.

The optional idle OpenRGB profile selection is an app-wide RGB setting, so it is reset only by **Reset everything**.

## Full configuration backup

Use **Settings → Configuration backup** for portable, versioned JSON copies of your setup. Choose the smallest useful scope:

- **Everything** includes all app settings and data.
- **Simple mode settings** includes only the Simple-mode startup configuration.
- **Advanced mode & profiles** includes Advanced global defaults and all saved profiles.
- **Custom sequences** includes only the sequence library.

A full backup includes:

- Simple-mode and Advanced global defaults, profiles, and the current custom sequence.
- RGB/OpenRGB configuration.
- Theme, pin, pin-startup behavior, main-window position, and compact-window preference.
- Worker-priority preference.
- Every saved sequence preset.

This includes the optional idle OpenRGB profile selection when one is set.

Focused restores accept either their matching export or a full backup, then use only the matching section. Explorer’s file filter lists the supported file types for the operation. Importing validates the backup first; stop AutoClicker before importing.

## Profiles and sequence sharing

Right-click a saved Advanced profile to **Export profile**. Use the **…** menu in the profile bar to import one. Profile files are self-contained and keep their profile defaults, lighting defaults, action settings, enable-toggle bindings, and order. Imported and copied actions receive new internal IDs and are limited to 15 actions per profile.

Right-click selected hotkeys to copy them to another profile or create a new profile from them. If a destination already uses one of the same bindings, choose Replace, Skip, or Cancel once for the whole copy.

The custom-sequence editor has its own import/export controls for sharing sequences without the rest of the configuration.

## Where files live

Installed copies use `%LocalAppData%\AutoClicker`. Portable copies use a `Data` folder beside `AutoClicker.exe`.

The app uses separate JSON files for Simple defaults, Advanced shared defaults, profiles, sequences, RGB configuration, appearance, and application preferences. Current application-wide behavior such as pinning, mode, worker priority, hotkey-modifier support, and crash recovery is stored in `application-preferences.json`; older `ui-preferences.json` and RGB-owned crash-recovery values are migrated automatically. You generally should use the backup controls rather than hand-editing these files.

## Logs

AutoClicker writes useful startup, error, watchdog, and exception context to `AutoClicker.log` beside the executable when possible. If that location is read-only, the log is written to `%LocalAppData%\AutoClicker\AutoClicker.log`.

Logs rotate at about 2 MB: the previous log becomes `AutoClicker.previous.log`. Attach the current log when filing a bug report.
