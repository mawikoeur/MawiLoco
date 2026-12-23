<div align="center">

<img src="docs/icon.png" width="96" alt="">

# MawiLoco

**Automatic poses and space dragging for SteamVR full body tracking.**

[Download](../../releases/latest) · [Changelog](CHANGELOG.md) · [Support the project](https://linktr.ee/mawi.koeur)

</div>

![AutoLoco](docs/autoloco.png)

## What it does

### AutoLoco

Stay close to a pose for a few seconds and your body eases into it, with clean, stable legs and hips. Move, and you get your own tracking back.

- 7 poses included: sitting, leaning back, kneeling, crouching, on all fours, lying on your back or on your stomach
- Record your own poses in VR, then rename or delete them
- Works on the trackers SteamVR sees, whatever the brand, with nothing to add to your avatar
- Sensitivity, delay, magnet strength and smoothness are all adjustable

### SpaceDrag

Grab the space to move, change height or turn, in the style of OVR Advanced Settings.

- Grab strength from x1 to x5
- A reset button brings you back to where you started
- Buttons are set in SteamVR's own binding page
- Nothing is saved in SteamVR: quitting the app restores your original space

![SpaceDrag](docs/spacedrag.png)

Each module can be turned off on its own. The app opens in the SteamVR dashboard and on your desktop, in 18 languages.

## Requirements

- Windows 10 or 11 (64-bit) and SteamVR
- For AutoLoco: a hip tracker, plus both knees **or** both feet. A chest tracker is used if you have one.

## Getting started

1. Close SteamVR and run `MawiLoco-Setup-1.0.0.exe`. The installer isn't signed, so Windows may show a warning: choose **More info**, then **Run anyway**.
2. Start SteamVR. MawiLoco starts with it and appears in the dashboard.
3. In AutoLoco, press **Calibrate standing** and stand straight, looking ahead, for 5 seconds.
4. Sit down and hold still. A sound tells you the pose has snapped.

Calibrate again if a tracker moves on its strap.

### Default buttons (Touch and Index controllers)

| Action | Button |
|---|---|
| Space grab | Double press **Y** / **B** and hold (Index: **B**) |
| Rotation grab | Double press **X** / **A** and hold (Index: **A**) |
| Reset offset | Long press the left stick |

With other controllers, set the buttons first: SpaceDrag > **Choose the buttons in SteamVR**.

## Good to know

- **OVR Advanced Settings:** turn off its space drag, space turn and offset reset shortcuts, or both apps will move you at once.
- **Driver not loaded:** check that MawiLoco isn't blocked in SteamVR's add-on settings, then restart SteamVR.
- **Translations** haven't been reviewed by native speakers yet. Corrections are welcome in `src/lang.h`.

## Building

On Linux, with mingw-w64, NSIS and Python 3 with Pillow and the Noto fonts:

```sh
./build.sh
```

This builds the app, the driver and the installer, and runs the unit tests. `test/run_app.sh` plays a full session against a fake SteamVR, using Wine, Xvfb and ImageMagick.

## Credits

Made by **Mawi Koeur**.

- [OpenVR](https://github.com/ValveSoftware/openvr), [Dear ImGui](https://github.com/ocornut/imgui) and [MinHook](https://github.com/TsudaKageyu/minhook)
- [OpenVR Space Calibrator](https://github.com/pushrax/OpenVR-SpaceCalibrator), whose approach to intercepting tracker poses inspired the driver
- The included poses are derived from the [AMASS](https://amass.is.tue.mpg.de/) motion capture dataset
- Poppins and Noto Sans CJK fonts

Full license texts are in `LICENSES.txt`. MawiLoco is not affiliated with Valve, VRChat, GogoLoco or OVR Advanced Settings, and contains no code from them other than Valve's OpenVR SDK.
