# Reliability

AutoClicker stops active input when you stop or close it. Crash recovery is optional.

## How input stops

- Simple mode has one global hotkey; Advanced mode registers each enabled profile hotkey independently.
- Advanced actions use independent workers so concurrent hotkeys do not queue behind one another.
- The Stop button is separate from Start so generated clicks cannot immediately press it.
- Closing the window or ending the app stops the active run.
- A single-instance mutex prevents two copies from running. Starting a second copy focuses the existing window instead.
- Settings cannot be opened while an action is active, and profile management is paused while an Advanced action is running.
- Opening an owned dialog or editor stops automation, and registered hotkeys are ignored until that context closes.
- **While held** monitors the physical trigger and required modifiers, stopping its exact run when any are released. Key-repeat messages do not start extra workers.
- A keyboard While-held action is rejected if its generated key or custom sequence contains its own trigger key. Wheel gestures are also rejected because they have no held state.
- Registered keyboard hotkeys suppress Windows key-repeat messages. An Advanced enable-toggle binding therefore changes state once per physical press, remains registered while its run hotkey is disabled, and stops that action before unregistering its run binding.
- Run and enable-toggle bindings cannot overlap within a profile. An action is also rejected if its generated keyboard input could fire either of its own bindings.
- A custom-sequence Hold may have a matching Release or remain held across sequence loops. Persistent keyboard holds repeat independently at 30 Hz after a 500 ms initial delay. Any input still down when its action stops, or during cancellation, shutdown, or a worker failure, is released automatically; target-window mode rejects stateful sequence holds so focus cannot move while an input remains down.

## GUI heartbeat

The worker also stops if the interface has not responded for five seconds. This check is lightweight and does not use a busy loop.

## Crash recovery

**Restart after an unexpected crash** is on by default. When enabled, AutoClicker starts a short-lived companion watchdog at idle priority. The watchdog waits on kernel events rather than polling, so it consumes effectively no CPU while the app is healthy.

It restarts only recognised crash exits. A normal close and a forced termination do not trigger a restart. To avoid restart loops, no more than three restart attempts are allowed in one minute.

When AutoClicker starts the crash-recovery watchdog, errors and decisions are recorded in the log.

## Timing expectations

Mouse and keyboard events use native Windows input. Delays use efficient waits instead of a CPU-spinning loop. This keeps the tool light, including beside demanding programs, but Windows scheduling, foreground applications, drivers, and system load can still cause small timing variance.

Use a sensible interval for the target application and always retain a clear stop hotkey.
