# Using AutoClicker

## Interval

Set hours, minutes, seconds, and milliseconds. Clicking one of these fields selects its current value, ready to replace. The entered delay is the time between individual actions, or between complete custom-sequence runs.

For demanding games or applications, Windows scheduling can still introduce small variation. AutoClicker uses native input and waitable timing where appropriate, but no desktop application can guarantee an exact millisecond interval under system load.

## Actions

The **Input** menu offers:

- **Left click**, **Middle click**, and **Right click**.
- **Space** and **Enter**.
- **Custom key** to reuse a previously chosen key.
- **Pick a key…** to capture the next key pressed.
- **Custom sequence** to run the current sequence, or choose a saved sequence from the flyout at its right.
- **Open custom sequence editor** to create or edit sequences.

For mouse actions, choose **Single** or **Double** in the neighbouring Action menu. Keyboard actions use a normal key down/up pair.

When changing a key, the old global hotkey is temporarily not allowed to trigger AutoClicker. Press Escape to cancel key capture.

## Input pulse

Use the **Pulse** button to choose how long each generated click or key press stays down. The default is **3 ms**. Choose **Off** to send the original immediate down/up packet, or choose 1–5 ms when a game needs a short held input to recognize it.

Custom sequences inherit this setting for every click and key step by default. In the custom-sequence editor, clear **Use global input pulse** to opt that sequence out: all of its click/key steps then use immediate input while its explicit wait steps remain unchanged. The choice is saved with each sequence preset.

## Input jitter

Use **Jitter** beside Pulse to vary every configured base interval by a random amount. Set the maximum variation from milliseconds up to 59.999 seconds; AutoClicker chooses a different earlier or later offset within that range for each action or complete custom-sequence run.

Jitter is global, is saved with **Set as default** and full backups, and is off by default. The Jitter button uses an active accent when it is enabled. Use **Clear** in the Jitter dialog to set the maximum back to zero and disable it.

For example, a 100 ms interval with up to 40 ms jitter results in delays from 60 to 140 ms. If the selected variation is larger than the base interval, AutoClicker still keeps the effective delay at least 1 ms. When disabled, AutoClicker does not create a jitter generator or add jitter timing work.

## Target window

Targeting is optional. Leave **Executable name** blank to send input to whichever window is active. Enter an executable name such as `notepad.exe` to run only while any window from that program is active.

Use the search icon beside **Executable name** to open the visible-window chooser for a specific target. Selecting a window stores both its executable name and title. If that window loses focus, AutoClicker skips clicks and keys until it is active again.

For fixed mouse coordinates, AutoClicker also skips the click unless the point is inside the active target window's client area. This prevents a moved or resized window from causing a click in another app. Target-window mode does not support **Hold** actions.

The live test area is disabled while target-window mode is active because generated input is restricted to the selected target.

## Worker priority

In **Settings**, the click worker defaults to **Normal** priority so it does not compete with the foreground game or app. **Above Normal** is an optional compatibility setting for systems where Windows delays the worker too often; it can affect the foreground app's scheduling, so use it only if it improves that specific setup.

## Repeat and position

Choose one repeat mode:

- **Repeat until stopped** keeps running until Stop or the global hotkey is used.
- **Repeat _X_ times** completes the requested number of runs and stops itself.

For mouse actions, select either:

- **Current cursor position** — follows the pointer at the moment each action is sent.
- **Fixed** — sends clicks at the supplied X/Y screen coordinates.

Use the pencil beside the X/Y fields to pick a fixed position directly. The picker shows the live screen coordinates beside the cursor on each monitor; click anywhere to select that location, or press Escape to cancel. Choosing a location automatically switches to **Fixed** mode and fills in its X/Y values.

Keyboard and custom-sequence actions do not need a cursor position, though a sequence can still contain mouse events.

## Global hotkey

The hotkey in the title bar starts and stops AutoClicker from anywhere. Click the pencil to capture a new one; the control changes to a back-arrow while capture is active, allowing cancellation. The hotkey is included in **Set as default** and full backups.

## Live test area

The live area is intentionally small. While running mouse input, hover it to see its counter and the latest measured interval. The counter resets after roughly three seconds with no observed clicks.

While running a keyboard action, focus the field in the live area instead. It records received key presses and shows the measured interval. Custom sequences do not use the live tester because a sequence can contain several different event types.

## Start and stop

The Start and Stop buttons are deliberately separate. This prevents the first generated click from immediately pressing the same control and stopping the run. Disabled buttons use a distinct subdued appearance and do not react to hover.

Opening Settings is blocked while AutoClicker is active. Stop the current run first.
