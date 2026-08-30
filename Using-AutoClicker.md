# Using AutoClicker

## Simple and Advanced mode

**Simple mode** is the compact, one-action setup. It has one global hotkey, shown in the title bar, and **Set as default** stores that complete Simple-mode configuration for future starts.

**Advanced mode** is for several actions at once. A profile is a named set of up to 15 hotkeys. Each tile shows its bound key and action; enabled hotkeys can run concurrently. The tile controls are hidden from ten actions onward to keep the footer compact, but the global triggers still work.

Profiles are saved deliberately. A dot and save icon in the profile bar mean the selected profile has unsaved content changes. A blank new profile with no changes can be abandoned without a warning. Switching away from a changed profile offers Save, Discard, or Cancel in one prompt.

- Click a profile pill, including the selected one, to edit its profile defaults.
- Click a hotkey tile to edit just that action. Ctrl+click tiles to select several and use their shared right-click options.
- Click empty header or footer space to return to global Advanced defaults.
- Press **?** in the Advanced header for this guidance inside the app.
- Use **+** on the right of the tiles to add an action. It captures a key or supported mouse button immediately; cancelling capture removes the unfinished action.

Right-click a tile for its enabled state, enable-toggle hotkey, inherited defaults, lighting, copying, or deletion. **Configure enable-toggle hotkey…** captures an independent binding that switches only that action's run hotkey between enabled and disabled. The toggle binding remains available while the run hotkey is disabled; removing it does not change the action's enabled state. Drag tiles by their header to reorder them. Right-click a profile to rename, duplicate, export, configure its defaults and lighting, or return selected settings to app defaults. The **…** profile menu imports a profile.

## Defaults and overrides in Advanced mode

Advanced settings have three levels:

1. **Global Advanced defaults** are used when no profile or hotkey setting overrides them.
2. **Profile defaults** apply to that profile’s hotkeys.
3. **Hotkey overrides** apply only to the selected hotkey.

Interval, repeat rule, cursor position, target window, input jitter, and input pulse can be inherited or overridden independently at profile and hotkey level. A hotkey uses its profile's interval by default; changing the Interval card first makes a hotkey-specific override. The hotkey binding and input always belong to that action. Lighting follows the same order: app lighting, then optional profile lighting, then optional hotkey lighting.

Use the section overlay when editing a profile or hotkey to override it. The appropriate **Use app defaults** or inherited-defaults command can return selected sections, or all sections, to the parent level. In a multi-selection, only compatible shared operations are shown.

## Interval

Set hours, minutes, seconds, and milliseconds. Clicking one of these fields selects its current value, ready to replace. The entered delay is the time between individual actions, or between complete custom-sequence runs. **While held** uses the interval from the action's normal global, profile, or hotkey level. **Hold** hotkeys run continuously until stopped, so they do not use or override an interval.

For demanding games or applications, Windows scheduling can still introduce small variation. AutoClicker uses native input and efficient waits where appropriate, but no desktop application can guarantee an exact millisecond interval under system load.

## Actions

The **Input** menu offers:

- **Left click**, **Middle click**, **Right click**, **Mouse 4 click**, and **Mouse 5 click**.
- **Scroll up**, **Scroll down**, **Scroll left**, and **Scroll right**.
- **Space** and **Enter**.
- **Custom key** to reuse a previously chosen key.
- **Pick a key…** to capture the next key pressed.
- **Custom sequence** to run the current sequence, or choose a saved sequence from the flyout at its right.
- **Open custom sequence editor** to create or edit sequences.

The custom sequence editor can record keyboard activity, all five standard mouse buttons, and vertical or horizontal scrolling, then preview the exact finalized event list before inserting it. Recording can include transition delays. The optional **Treat brief inputs as presses instead of short holds** setting is off by default and turns isolated keyboard or mouse-button taps of 160 ms or less into normal Press events while preserving longer holds and chords. Scroll events are always immediate Press events.

Choose a run style in the neighbouring Action menu:

- **Single** sends one complete click or key press per interval.
- **Double** sends two complete clicks per interval.
- **Hold** sends one input-down event and keeps it down until the action is stopped. It does not use the interval.
- **While held** repeats complete clicks, key presses, or custom sequences at the configured interval only while the action hotkey is physically held. Releasing the trigger or any required modifier stops that run.

While held supports keyboard hotkeys, Middle mouse, Mouse 4, and Mouse 5. Wheel gestures cannot be held. A keyboard While-held action or sequence cannot send its own trigger key, which prevents generated input from retriggering itself. Because release controls the run, its repeat count is unavailable.

Scroll inputs support Single, Double, and While held actions. They do not support Hold because a wheel event has no down state to maintain.

An Advanced action's optional enable-toggle binding cannot overlap any run or enable-toggle binding in that profile. Disabling a running action stops its exact worker immediately. If a While-held action is enabled while its run key and required modifiers are already physically down, it starts immediately and remains tied to that trigger's release.

When changing a hotkey, its existing binding is temporarily unable to trigger AutoClicker. Press Escape to cancel capture. Advanced mode can also use supported auxiliary mouse buttons as bindings; left and right buttons are deliberately excluded.

## Input pulse and jitter

Use **Pulse** to choose how long each generated click or key press stays down. The default is **3 ms**. Choose **Off** to send the original immediate down/up packet, or choose 1–5 ms when a game needs a short held input to recognise it.

Use **Jitter** to vary every configured base interval by a random earlier or later amount. If the selected variation is larger than the base interval, the effective delay remains at least 1 ms. When disabled, AutoClicker does not create jitter timing work.

Custom sequences inherit input pulse by default. In the sequence editor, clear **Use global input pulse** to make their input steps immediate while leaving explicit delay steps unchanged.

## Target window

Targeting is optional. Leave **Executable name** blank to send input to whichever window is active. Enter an executable name such as `notepad.exe` to run only while any window from that program is active.

Use the search icon beside **Executable name** to choose a specific visible window. Selecting a window stores its executable name and title. If that window loses focus, AutoClicker skips input until it is active again.

For fixed mouse coordinates, AutoClicker also skips the click unless the point is inside the active target window's client area. This prevents a moved or resized window from causing a click in another app. Target-window mode does not support **Hold** actions.

## Repeat and position

Choose one repeat mode:

- **Repeat until stopped** keeps running until Stop or the hotkey is used.
- **Repeat X times** completes the requested number of runs and stops itself.

**Hold** and **While held** have their own stopping rules, so finite repeat is unavailable for those action types.

For mouse actions, select either **Current cursor position** or **Fixed**. The pencil beside the X/Y fields opens a direct screen-position picker. Choosing a location switches to Fixed mode and fills its X/Y values.

## Live test area

The live area is intentionally small. While running mouse input, hover it to see its counter and the latest measured interval. The counter resets after roughly three seconds with no observed clicks.

While running a keyboard action, focus the field in the live area instead. It records received key presses and shows the measured interval. The tester is unavailable for custom sequences, target-window mode, and while two or more Advanced actions are running.

## Start and stop

The Simple-mode Start and Stop buttons are deliberately separate. This prevents the first generated click from immediately pressing the same control and stopping the run. Advanced tiles have their own controls while the profile is small enough; hotkeys always remain the primary toggle.

While one or more actions are active, the Windows taskbar shows an in-progress indicator. It returns to its normal state as soon as the final action stops.

Opening Settings is blocked while any action is active. Profile management and adding actions are also unavailable while an Advanced action is running.

Registered hotkeys do not run actions while an owned dialog is open, including Settings, Help, confirmations, pickers, and the custom sequence editor. Opening one of these contexts also stops active automation so captured keys and clicks cannot leak into a macro.

## Advanced default hierarchy

In Advanced mode, interval, repeat, position, target window, jitter, and pulse inherit from the global Advanced defaults. A profile can override any of those defaults, and an individual hotkey can then override the profile value. Input and action type always belong to the individual hotkey.
