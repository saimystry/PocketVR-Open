<div align="center">

<img src=".github/assets/stereo-view.png" alt="PocketVR showing a SteamVR scene in side-by-side stereo on a phone" width="760">

# PocketVR

### Play PC VR games on your Android phone. Free and open source.

**Turn your phone and a cheap Cardboard headset into a SteamVR headset, over USB or Wi-Fi.**

[![Latest release](https://img.shields.io/github/v/release/saimystry/PocketVR-Open?label=download&color=6f8cff)](https://github.com/saimystry/PocketVR-Open/releases/latest)
[![Licence](https://img.shields.io/badge/licence-Apache--2.0-blue)](LICENSE)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%2B%20Android-success)](#what-you-need)
[![Stars](https://img.shields.io/github/stars/saimystry/PocketVR-Open?style=flat)](https://github.com/saimystry/PocketVR-Open/stargazers)

[**Download**](#download) · [**Install guide**](#quick-start) · [**How it works**](#how-it-works) · [**FAQ**](#faq)

</div>

---

PocketVR streams SteamVR games from your Windows PC to your Android phone. Your PC runs the game, and your phone becomes the VR screen and head tracker. Put the phone in any Google Cardboard-style headset and you have PC VR without buying a VR headset.

**No accounts. No time limits. No watermarks. No licence checks. No telemetry.**

> **Status:** Early release. See [Compatibility](#compatibility) for tested configurations and known limitations.

---

## What it is

A real VR headset can be expensive. Your phone already has a sharp screen and motion sensors, and your PC already has the graphics power. PocketVR connects the two.

There are two parts:

- **PC app:** adds a virtual headset to SteamVR and streams the game to your phone.
- **Phone app:** shows the picture for each eye and sends your head movement back to the PC.

You can look around freely, and your PC controllers, joystick or gamepad keep working as normal. Game sound plays from your PC.

### Features

- **SteamVR games on your phone:** PocketVR appears to SteamVR as a normal headset
- **USB or Wi-Fi:** USB tethering, adb or wireless, chosen automatically
- **Hardware video:** H.264 or HEVC through AMD AMF, NVIDIA NVENC or Media Foundation
- **Low-delay design:** late head-movement correction on the phone keeps turns feeling quick
- **Automatic quality:** bitrate adjusts itself to your connection
- **Cardboard lens support:** scan your headset's QR code or set the lenses by hand
- **Flight sim friendly:** works alongside joysticks, throttles and gamepads
- **Private by design:** encrypted streaming on your local network, with no cloud or account

<div align="center">
<img src=".github/assets/pc-app.png" alt="PocketVR desktop app streaming to a phone" width="520">
&nbsp;
<img src=".github/assets/phone-app.png" alt="PocketVR Android app home screen" width="190">
</div>

---

## What's new in v1.01

v1.01 makes in-game text readable, keeps the frame rate up under load, and makes recentring work with the phone sealed in the headset. It was tuned for War Thunder on a Pixel 4a in a Shinecon G10.

**Picture**
- **Sharper centre of view:** more of the stream's pixels go to the middle of each eye, where you read text, and the phone unpacks them
- **Phone sharpening:** a new sharpening pass makes fine detail and text crisper
- **Cleaner scaling:** the PC averages pixels when shrinking the image, which reduces shimmer
- **Higher default quality:** 90 Mbps by default, with the encoder tuned for detail
- **Locked High profile:** fixes bitrate at 100 Mbps and resolution at 2160×1080, so quality never drops mid-game

**Frame rate**
- **GPU priority:** the driver asks Windows to favour its encoding work, so a busy game starves it less
- **Fewer discarded frames:** the load guard no longer treats normal in-game encoder load as an overload, and it recovers faster
- **Warm phones keep 60 fps:** moderate phone heat no longer cuts the stream to 45 fps. Severe heat still drops to 30 fps, and critical heat still pauses video

**Tracking and comfort**
- **Volume up recentres:** no need to touch the screen or reach for the keyboard
- **Stable centre:** slow automatic yaw centring is now off by default, so it can't move your view after you recentre
- **View centre shift:** a saved correction for a view that stays off to one side
- **Correct world orientation:** fixes games that loaded upside down or facing backwards

**Setup**
- **Shinecon G10 defaults:** lens and screen values are set for this headset out of the box
- **Automatic resolution off by default:** resolution changes interrupt the picture, so they're now opt-in
- **Reliable Restart SteamVR:** the button now restarts SteamVR properly, and its prompt no longer repeats

Update the PC and phone apps together. v1.01 can't connect to a 0.1.0 app on the other side.

---

## Download

| For | Download | Notes |
|---|---|---|
| **Windows PC** | [PocketVR-1.01-x64-setup.exe](https://github.com/saimystry/PocketVR-Open/releases/latest/download/PocketVR-1.01-x64-setup.exe) | Includes the phone app, so this may be all you need |
| **Android phone** | [PocketVR-1.01.apk](https://github.com/saimystry/PocketVR-Open/releases/latest/download/PocketVR-1.01.apk) | Only needed if you install the phone app by hand |

All versions and file checksums are on the [Releases page](https://github.com/saimystry/PocketVR-Open/releases).

### What you need

- **PC:** Windows, a graphics card that can run SteamVR, and [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) from Steam
- **Phone:** Android 10 or newer with a gyroscope
- **Headset:** any Cardboard-style phone headset
- **Connection:** a USB cable (recommended), or 5 GHz Wi-Fi with both devices on the same network

---

## Quick start

Setup takes about 10 minutes the first time. After that, you only need [step 4](#step-4-play-a-game).

### Step 1: Install on your PC

1. Install [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) from Steam, and open it once.
2. Download and run [the PocketVR installer](https://github.com/saimystry/PocketVR-Open/releases/latest/download/PocketVR-1.01-x64-setup.exe).
3. If Windows shows **Windows protected your PC**, choose **More info**, then **Run anyway**. This appears because the installer isn't commercially signed.
4. Approve the firewall prompt, so your phone can reach the PC.
5. Open **PocketVR** from your desktop.

### Step 2: Install on your phone

Choose one way.

**Option A: from your PC (easiest)**

1. On your phone, open **Settings**, then **About phone**, and tap **Build number** seven times.
2. Go back to **Settings**, open **System**, then **Developer options**, and turn on **USB debugging**.
3. Plug your phone into the PC with a USB cable, and tap **Allow** on the phone.
4. In PocketVR on your PC, open **Phone** and click **Install on phone**.

**Option B: by hand**

1. On your phone, download [the APK](https://github.com/saimystry/PocketVR-Open/releases/latest/download/PocketVR-1.01.apk) and open it.
2. If asked, allow your browser to install apps, then tap **Install**.

> If you already have an older PocketVR, uninstall it first. This erases its saved lens settings.

### Step 3: Choose how to connect

| Connection | How to set it up | Best for |
|---|---|---|
| **USB cable** (recommended) | Plug in the phone with USB debugging on. PocketVR does the rest. | Lowest delay and the most stable picture |
| **USB tethering** | Plug in the phone, then turn on **USB tethering** in its hotspot settings. | The best USB option, if your phone has it |
| **Wi-Fi** | Put the PC and phone on the same network, ideally 5 GHz. Wired Ethernet on the PC helps. | No cable |

PocketVR picks the best available connection on its own.

### Step 4: Play a game

1. In PocketVR on your PC, click **Start SteamVR**, and wait for it to open.
2. Open PocketVR on your phone and tap **Connect**.
3. If the PC app says **A new phone wants to connect**, check it's yours and click **Allow**. You only do this once.
4. On the phone, tap **Enter VR**. You should see two side-by-side pictures.
5. Put the phone in your headset, either way round, and look straight ahead.
6. Start your game from Steam or your desktop. If it has a VR setting, turn that on in the game.
7. When the game loads, face forward and press **Ctrl+Alt+R** on your PC keyboard to centre your view.

Keep the PC app open while you play. It shows your connection, picture size, bitrate and delay.

### Step 5: Get the best picture

**Fit your headset:** on the phone, open **Settings**. Under **Headset**, tap **Scan headset QR code**. If your headset has no code, tap **Adjust lenses by hand**, then change the sizes until both eyes line up.

**Adjust the quality:** in the PC app, open **Settings** and choose a level:

| Setting | Choose it when |
|---|---|
| **Smooth** | You want the lowest delay |
| **Balanced** | You're starting out |
| **Sharp** | You're on USB and want the best picture |
| **Locked High** | You want bitrate and resolution fixed so they never drop (USB recommended) |

Profiles for War Thunder, Lowest delay and Best picture are there too. They're starting points, so adjust them to suit you.

### Stopping and removing

- **To stop:** on the phone, tap **Disconnect**, then close SteamVR.
- **To update:** install the new version on the PC, then click **Install on phone**. The PC and phone apps must be the same version.
- **To uninstall:** remove PocketVR in Windows **Settings** under **Apps**, then uninstall the phone app.

---

## Controls

| To do this | Press |
|---|---|
| Recentre your view | **Volume up** on the phone while in VR, or **Ctrl+Alt+R** on the PC keyboard |
| Recentre with a gamepad | **Back** on an Xbox pad (with **Controller and mouse** open in the PC app) |
| Open the in-headset menu | **Ctrl+Alt+M**, or **Back + Start** on an Xbox pad |
| Move around that menu | **Ctrl+Alt+Arrow keys**, or the D-pad |

Recentring corrects left and right only.

---

## How it works

```mermaid
flowchart LR
    subgraph PC[Your PC]
        G[Game] --> S[SteamVR]
        S --> D[PocketVR driver]
        D --> E[Hardware video encoder]
    end
    subgraph Phone[Your phone]
        V[Hardware video decoder] --> R[Lens correction and display]
        I[Motion sensors]
    end
    E -- video --> V
    I -- head movement --> D
```

1. **Your phone tracks your head.** Its gyroscope and accelerometer measure how you turn, hundreds of times a second, and send that to the PC.
2. **SteamVR sees a headset.** PocketVR appears as a normal VR headset, so games work as usual.
3. **The game draws both eyes.** PocketVR combines them into one side-by-side picture.
4. **Your graphics card compresses it.** Video is encoded in hardware as H.264 or HEVC, using AMD AMF, NVIDIA NVENC or Windows Media Foundation.
5. **The video travels to your phone.** It goes over USB or Wi-Fi, encrypted. Lost packets are repaired with error correction, so nothing has to wait for a resend.
6. **Your phone shows it.** The phone decodes the video and bends the picture to suit your lenses. It also shifts the image using your very latest head position, which keeps head turns feeling quick.

PocketVR adjusts bitrate on its own, and only lowers resolution if frames are really being lost.

### Is it secure?

Each session uses signed identities and fresh encryption keys, and the video and controls are encrypted. The PC only listens on your local network. The first phone connects while the PC app is open, and any other new phone needs one click on **Allow**. A phone on the USB cable is always accepted.

---

## Compatibility

PocketVR v1.01 has been tested on the reference configuration below. Validation on additional hardware is ongoing.

| Component | Reference configuration |
|---|---|
| Graphics | AMD Radeon RX 590 (AMF encoder) |
| Processor | AMD Ryzen 5 5600 |
| Phone | Google Pixel 4a, Android 11 |
| Headset | Shinecon G10 |
| Connection | USB |
| Software | SteamVR, War Thunder |

### Performance

Measured on the reference configuration with the **Locked High** profile (2160×1080, 100 Mbps, H.264) over USB.

| Metric | SteamVR Home | War Thunder (26-minute session) |
|---|---|---|
| Frame rate on the phone | 59.7 fps | 55 fps average, 37.8 fps lowest sample |
| Time at 58 fps or above | Throughout | About half of samples |
| End-to-end latency (median) | 47–82 ms | About 74 ms |
| Resolution or bitrate changes | None | None |
| Frames discarded by the load guard | Under 0.2% | 2.6% |

The War Thunder session was recorded **before** the final two frame-rate changes: the relaxed load guard and 60 fps on a warm phone. In that session 9 of 101 samples were capped at 45 fps, which those changes target. Those changes have not yet been measured in a full game session, so treat these figures as a baseline. The remaining dips come from the game and the encoder sharing one GPU, so lowering in-game graphics settings helps most.

### How v1.01 was tested

| Test | Where it ran | Result |
|---|---|---|
| Automated test suite (protocol, security, FEC, tracking, input, encoder guard, installer) | Windows | 221 of 221 passed |
| Dependency licence audit | Windows | Passed |
| On-device native tests | Pixel 4a | No failures |
| Streaming session | RX 590 to Pixel 4a over USB, SteamVR Home | 59.7 fps, stable |
| Game session | War Thunder, 26 minutes | Results above, no disconnects recorded |
| Volume up recentre | Real key presses on the Pixel, and during War Thunder | Each press reached the PC |

Automated tests use simulated loss, timing and malformed input. The two rows naming hardware were run on the reference configuration only.

### Known limitations

- **Phone heat:** a Pixel 4a reached 45 °C after about 25 minutes of War Thunder, and v1.01 keeps 60 fps at that level, so the phone runs warmer than it did in 0.1.0. Take it out of any case and let air reach it.
- **Double vision up close:** near objects such as cockpit sights can look doubled on some setups. See [Troubleshooting](#troubleshooting).
- **Off-centre views:** PocketVR's recentre is correct at the SteamVR level, but a game can keep its own forward direction. See [Troubleshooting](#troubleshooting).
- **NVIDIA and Intel graphics:** NVENC and Media Foundation encoders are implemented and awaiting hardware validation.
- **Video codec:** H.264 is recommended. HEVC is under evaluation.
- **OpenXR titles:** a title may display incorrectly on a system with no existing SteamVR room data. Please [report an issue](https://github.com/saimystry/PocketVR-Open/issues) if this occurs.
- **Tracking:** head rotation only (3DoF), which suits seated experiences.
- **Display and audio:** output is 60 Hz, and audio plays on the PC.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| The phone can't find the PC | Make sure SteamVR is running. Then open **Help** in the PC app and click **Repair firewall**. |
| The picture stays black | Open **Help** in the PC app and click **Restart SteamVR**. |
| The view points the wrong way | Press **Volume up** on the phone, or **Ctrl+Alt+R** on the PC. |
| The view is still off to one side after recentring | Use the game's own reset view control if it has one, and check the phone sits in the middle of the headset. If it persists, set **View centre shift** in the PC app: positive if you have to look right, negative if you have to look left. |
| Near objects look doubled, or you feel dizzy | In the PC app, lower **Eye distance** (try 58, then 54). Measure your headset's lenses centre to centre and enter that as **Space between lenses**. Take a break if you feel unwell. |
| The frame rate drops after a long session | The phone may be hot. Take it out of any case and let it cool. |
| The picture looks blocky | Use a USB cable. In the PC app, open **Settings** and choose **Sharp**. |
| The phone says it's a different PC | On the phone, open **Settings** and tap **Forget this PC**. |
| The phone says to update the app | The phone app and PC app must be the same version. Click **Install on phone**. |
| The phone app won't install over an older one | Uninstall the old app first. This erases its saved lens settings. |

To report a bug, open **Help** in the PC app, click **Save a support file**, and attach it to an [issue](https://github.com/saimystry/PocketVR-Open/issues).

---

## FAQ

**Can I play PC VR games on my phone?**
Yes. Your PC runs the game through SteamVR and streams it to your Android phone. Your PC still needs to be able to run the game.

**Do I need a real VR headset?**
No. Any Cardboard-style phone headset will do.

**Does it work wirelessly?**
Yes, over Wi-Fi. A USB cable is more reliable and is recommended. For Wi-Fi, use 5 GHz.

**Does it work with War Thunder?**
Yes. War Thunder has been tested on the reference configuration.

**Which games work?**
PocketVR is designed for SteamVR titles using OpenVR or OpenXR. Compatibility reports are welcome.

**Can I walk around?**
No. PocketVR tracks head rotation only (3DoF), which suits seated games such as flight and racing sims.

**Is it really free?**
Yes. It's Apache-2.0 open source, with no paid version or limits.

**How is it different from ALVR, VRidge or iVRy?**
PocketVR is a clean-room, open-source project designed specifically for phones in Cardboard-style headsets, with no accounts or usage limits.

**Does it work on iPhone?**
No, only Android 10 or newer.

---

## Build it yourself

- [Development guide](docs/DEVELOPMENT.md): tools and build steps
- [spec.md](spec.md): what it does, its status and what's left
- [Decisions](docs/DECISIONS.md): why things work the way they do
- [Protocol](docs/PROTOCOL.md): how the PC and phone talk

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

If you find PocketVR useful, please consider starring the repository.

## Licence

PocketVR is licensed under [Apache-2.0](LICENSE). See [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the components it uses.

PocketVR is an independent project. It isn't affiliated with Valve, Google, AMD, NVIDIA or Gaijin Entertainment.
