# Toyota SWX157 compatibility work

## Status

**Target under investigation; not yet supported or vehicle-validated.**

This document records the initial porting boundary for the Toyota SWX157 head unit. It is not a compatibility claim and does not enable any Toyota-specific service or projection path.

| Item | Known target information | Engineering implication |
| --- | --- | --- |
| Head-unit platform | Qualcomm Snapdragon 8155 | SoC identity alone is not a vehicle or firmware identity. |
| Android API | API 30 (Android 11) | Use Android 11 behavior as the initial compatibility target; still verify actual framework and vendor behavior. |
| Vehicle integration | Toyota SWX157 firmware and factory applications | Treat undocumented Toyota services as unavailable until their interfaces are observed and permission requirements are established. |
| Display, USB, audio and Wi-Fi | Not yet characterized for this port | Collect device evidence before adding model-specific behavior. |

## Non-goals for the first port

- Do not infer SWX157 compatibility from `msmnile_gvmq`, `ro.board.platform`, or another generic Qualcomm property.
- Do not reuse BYD DiLink or Geely/Lynk & Co service calls, transaction IDs, display geometry, input codes, or lifecycle assumptions.
- Do not disable, replace, or modify Toyota factory applications or system components.
- Do not require root, change SELinux policy, write to system/vendor partitions, or alter boot configuration.
- Do not bundle private keys, accessory identity material, signing credentials, or vehicle-specific secrets in source control.
- Do not claim that an APK build or emulator test establishes CarPlay connectivity or real-vehicle compatibility.

## Evidence required before implementation

Capture the following from the actual SWX157 unit, preferably with the same firmware and display configuration that will be used for testing:

```sh
adb shell getprop > swx157_getprop.txt
adb shell wm size
adb shell wm density
adb shell dumpsys display > swx157_display.txt
adb shell dumpsys usb > swx157_usb.txt
adb shell dumpsys audio > swx157_audio.txt
adb shell dumpsys wifi > swx157_wifi.txt
adb shell pm list packages -3 > swx157_packages.txt
adb shell cat /proc/asound/cards
```

Review and redact serial numbers, account identifiers, Wi-Fi credentials, tokens, and other personal or security-sensitive values before sharing diagnostic output.

## Porting sequence

1. **Baseline only:** verify installation, launch, foreground lifecycle, screen dimensions/density, and clean exit on API 30. No vendor integration.
2. **Wired transport:** inspect USB host enumeration, device descriptors, permission flow, interface claiming, detach/reattach, and behavior when the factory stack is active. Do not assume that a USB-C port supports data.
3. **Display and input:** measure the app window, system bars, cutouts/insets, orientation, touch coordinate mapping, and any multi-window constraints. Keep all geometry in dp or measured display data; do not hard-code an assumed panel size.
4. **Audio:** identify available output/input devices, focus behavior, call/voice-assistant interaction, and routing while factory audio is active. Keep experimental routing opt-in and reversible.
5. **Wireless transport:** characterize Bluetooth discovery/pairing and Wi-Fi Direct or same-LAN behavior independently. Do not change the car's saved network configuration automatically.
6. **Toyota-specific integration:** only after a documented, reproducible interface is found, add a narrowly gated adapter. Gate on multiple independently observed identifiers (for example product, model and firmware fingerprint), not the generic SoC name alone. Keep the path disabled by default until verified.
7. **Validation:** add unit tests for every new gate and lifecycle transition; run the repository CI workflow; then test on the actual SWX157 with diagnostic reports for each transport and audio/display scenario.

## Acceptance criteria

A porting change is not considered complete merely because it compiles. Record separate results for:

- APK installation and launch on API 30.
- USB enumeration and stable wired session.
- Wireless discovery and stable wireless session, if implemented.
- Video aspect ratio, scaling, touch alignment and system-bar handling.
- Media, navigation, microphone, Siri/call behavior and factory-audio coexistence.
- Recovery after unplug, phone sleep, app background/foreground and head-unit restart.
- Regression behavior on non-SWX157 devices.

Each result must identify the head-unit firmware fingerprint, phone/iOS version, app commit, settings, test steps and observed outcome. Until these checks are completed, describe SWX157 support as **experimental / unverified**.
