# Custom sequences

A custom sequence is an ordered list of input events. Each full sequence is repeated using the main interval; waits inside the list occur exactly where they are placed. A sequence can also use **While held** to repeat at that interval only while its hotkey remains physically held.

## Build a sequence

Open **Open custom sequence editor** from the Input menu.

- The left, middle, and right mouse buttons add their event immediately.
- The keyboard icon waits for the next key press, then adds that key event.
- **Record** opens a recorder for keyboard input, all five standard mouse buttons, and vertical or horizontal scrolling.
- The delay button adds a separate wait event. If an event is selected, the delay is placed after it.
- Select an input event and choose **Press**, **Hold down**, or **Release**. A Hold event sends a real input-down event; a later matching Release event sends its input-up event.
- Use Ctrl-click or Shift-click to select several events. A normal click returns to one selected event, and keyboard Up/Down navigation continues from that clicked row. Drag any selected event, or use the editor's move buttons, to move the selection together without changing its internal order.
- Right-click an event or selection to remove, duplicate, copy, paste, or select all. Context-menu paste inserts after the event that was right-clicked; Ctrl+V pastes after the current selection. The standard Ctrl+A, Ctrl+C, Ctrl+V, Ctrl+D, and Delete shortcuts work too.
- Right-click a Hold event and choose **Add matching release at end** when no later matching Release exists. The new Release remains selected so it can be dragged into the intended position.
- Use × to remove the selected event or events.

Events are displayed in execution order. A delay is independent of the key or click before it, which makes a routine easier to inspect and rearrange.

The timeline preview summarizes the explicit duration and each held span as the list changes. It only calculates from the editor contents; previewing never sends mouse or keyboard input.

A Hold can have a later matching Release, but it does not require one. A sequence cannot release an input that is not held, hold the same input twice, or use another event for an input while that input is held. Several different inputs may be held together, which supports chords such as holding Ctrl, pressing another key, then releasing Ctrl.

When a Hold has no matching Release, that input stays down across sequence loops instead of being released and pressed again at the loop boundary. An unmatched held input cannot appear in any later event in that sequence. A persistently held keyboard key repeats independently at 30 Hz after the normal 500 ms initial delay, even when the main loop uses a different interval. Stopping the action releases it.

Stopping, cancelling, closing, or encountering an execution failure releases every input that the sequence still has down. Stateful holds are unavailable with target-window mode because the target could lose focus while an input remains held. A sequence also cannot send its own keyboard hotkey, preventing generated input from retriggering the binding.

> **Screenshot placeholder - Sequence editor**
>
> Add one screenshot with a short mixed sequence selected, showing the action buttons, a delay event, and the saved-sequences area.

## Record a sequence

Choose **Record** in the sequence editor, then choose **Start recording**. Recording continues while the modal is open until you choose **Stop**. The stopped recorder lists every finalized Press, Hold, Release, and Wait event and shows the same event count that will be inserted. Review and edit that list, then choose **Use recording** to insert it after the current selection; Cancel discards it.

Ctrl-click or Shift-click preview events to select several. A normal click on one selected event returns to a single selection, and keyboard Up/Down navigation continues from that row. Right-click the selection for its Delete command, or press Delete. Each row also has a trash button: the first click reveals Undo and Confirm controls, and only Confirm removes that event. The event count and inserted sequence update to match the remaining preview exactly.

- **Include delays between inputs** adds Wait events for elapsed time between captured transitions. Leading idle time before the first event and trailing idle time after the last event are omitted.
- **Treat brief inputs as presses instead of short holds** is off by default. When selected, an isolated keyboard or mouse-button down/up pair lasting 160 ms or less becomes one Press event, and its small internal delay is removed. Longer activity remains Hold, Wait, and Release. If another input occurs while an input is down, the stateful events are preserved so chords are not flattened into independent presses.
- Wheel input is recorded as an immediate Scroll up, down, left, or right event because scrolling has no held state.
- Keyboard auto-repeat packets, AutoClicker's generated input, and clicks on recorder controls are ignored. Stopping the recorder adds releases for captured inputs that are still held.

## Use and save a sequence

Click **Use sequence** to put the edited sequence into the main window. Then select **Custom sequence** as the action. In Advanced mode, select the action tile first so its custom sequence is edited.

Saved presets are kept in the sequence library. Select **Custom sequence** in the main Input menu and the saved-preset flyout opens on its right. Choosing a preset copies its steps into the active custom sequence; the visible action remains simply **Custom sequence**.

If no saved presets exist, the flyout says so. The editor also shows a clear placeholder when there are no events.

## Back up and share presets

The sequence editor provides library actions for saving or managing presets. Sequence data is retained automatically with your application configuration.

For a complete safety copy, use **Settings → Configuration backup → Export full backup**. That file includes the whole sequence library as well as all other settings. Full backups use a schema version so future versions can preserve compatibility.

Use the editor’s sequence import/export controls when you only want to move sequences. Use a full backup when you want to preserve the entire app state.

## Practical example

To repeat a left click followed by Space:

1. Add a left-click event.
2. Add a delay event if a pause is needed.
3. Add a keyboard event and press Space.
4. Use the sequence, choose **Custom sequence** in the main window, then start it.

The main interval controls the gap before the next complete run; the explicit delay controls the gap inside the run.

For a press-and-hold sequence, choose **While held** from the Action menu after selecting **Custom sequence**. The sequence stops when the trigger or a required modifier is released. A keyboard sequence cannot use the same key as its While-held hotkey, because generated input must not be able to sustain or retrigger its own run.
