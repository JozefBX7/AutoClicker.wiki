# OpenRGB lighting

AutoClicker can optionally light an active hotkey on a compatible RGB keyboard. It communicates only with a local OpenRGB SDK server at `127.0.0.1:6742`; it does not need iCUE, Synapse, or another vendor background application.

## Set it up

1. Install and start [OpenRGB](https://openrgb.org/).
2. Enable its SDK server (port 6742).
3. In **Settings → Keyboard lighting**, enable **Light the hotkey with OpenRGB while AutoClicker is active**.
4. Click **Refresh keyboards** and select the desired keyboard.
5. Choose an indicator colour and effect.
6. Use **Test hotkey lighting** to flash the selected hotkey three times. Its previous colour is restored afterwards.
7. Save settings.

If you want your keyboard to return to a preferred OpenRGB profile after active key lighting ends, choose an **Idle OpenRGB profile**. Leave it on **(None)** to keep this disabled.

## Use OpenRGB profiles with AutoClicker

1. In OpenRGB, configure your keyboard colours/effects the way you want when AutoClicker is idle.
2. Save that setup as an OpenRGB profile.
3. In AutoClicker **Settings → Keyboard lighting**, click **Refresh profiles**.
4. Select the profile in **Idle OpenRGB profile** and save settings.
5. Use **Test profile** to apply it immediately.

AutoClicker applies the selected idle profile when active hotkey lighting ends. The profile list comes from OpenRGB, so create or edit profiles in OpenRGB first, then refresh in AutoClicker.

> **Screenshot placeholder - Keyboard lighting settings**
>
> Add one screenshot of the Keyboard lighting section with a selected keyboard, colour, and effect. Do not include device serial numbers or unrelated desktop content.

AutoClicker trusts devices that OpenRGB reports as keyboards. For older or unusual OpenRGB integrations that report an unknown device type, it uses generic keyboard class descriptions and key-layout evidence rather than hard-coded vendor or model names. It remembers a selected keyboard by name and gracefully uses a single detected keyboard if the exact device index changes.

## Automatic OpenRGB startup

**Start OpenRGB automatically when needed** starts a normal local OpenRGB process with its SDK server when no OpenRGB process is already running. It never launches a second instance.

If **Stop OpenRGB if AutoClicker started it** is enabled, AutoClicker stops only the OpenRGB process it launched itself when closing. It never stops a process that was already running.

When AutoClicker starts OpenRGB, the main status label reports that briefly.

## Colours and effects

Use the colour control to open the native Windows colour picker. After confirming a colour, the configuration dialog can immediately flash the chosen key as a safe preview. The picker preview always restores the original LED state.

Effects:

- **Constant** - key stays lit while AutoClicker is active.
- **Blink** - key alternates on/off. Adjust the state duration.
- **Pulse** - smooth fade in/out. Its frame count and update cadence are bounded so faster effects stay responsive without allowing unbounded LED-update work.

## Clear a stuck key

An interrupted OpenRGB direct LED update can occasionally leave a single key highlighted. In **Settings → Keyboard lighting**, use the small first-aid button beside the lighting test controls to refresh the selected keyboard's current colour buffer. It does not choose a new OpenRGB effect or change your saved AutoClicker lighting settings.

## Advanced-mode lighting

In Advanced mode, app-wide lighting is the fallback. A profile can have its own lighting defaults, and an individual hotkey can have a final override. A hotkey therefore uses its own lighting when configured, otherwise its profile lighting, otherwise the app-wide setting.

Right-click a hotkey tile to configure its lighting. A profile’s right-click menu configures profile lighting. The controls identify the level being edited, so changing one does not silently alter another.

## Compatibility and limits

OpenRGB support depends on the keyboard, its firmware, and its OpenRGB device mapping. AutoClicker tries common aliases for modifiers, media keys, numpad keys, and punctuation, but no application can guarantee per-key control for every keyboard.

If OpenRGB says it cannot map the key, choose a standard keyboard key, refresh keyboards, and test again. If it says no RGB keyboard was reported, rescan devices in OpenRGB and try running OpenRGB as administrator. An SDK-server error means OpenRGB is not running with the server enabled.
