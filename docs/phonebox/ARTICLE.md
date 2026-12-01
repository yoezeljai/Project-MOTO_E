# My 12-year-old Moto E is now a desk panel for my Mac

*Draft. Part two of the Moto E project. Images are in `screenshots/`. Before publishing, check that no serial number, key, token, IP address or Wi-Fi name appears in any of them.*

## Why another project on the same phone?

My first-generation Moto E (XT1022) already had a second life. It runs LineageOS 14.1 (Android 7.1.2), switches my
lights and TV, and sits on the desk as a clock and photo frame. Then I found **PhoneBox**, an open-source project by
Ersin Koç (MIT license) that turns an old Android phone into a touch panel for your computer: CPU and memory, music,
calendar, shortcuts, and even the status of AI coding sessions.

This post is how I set it up on a phone with 1 GB of RAM, a dead speaker and no working buttons, and what I checked
on the security side before letting it talk to my Mac.

## The hardware

- Motorola Moto E, 1st generation (2014): Snapdragon 200, 1 GB RAM, 4 GB storage, 540 × 960 screen
- LineageOS 14.1 (Android 7.1.2), rooted. The power button and loudspeaker are broken, so it lives on a USB cable
- Before starting: about 900 MB free on /data, system WebView 69

## What PhoneBox actually is

One thing to understand before you start: PhoneBox is not a standalone app. It has two halves.

- A **desktop agent** that runs on the computer (Windows, Linux or macOS). It collects the data and serves a settings
  page at `http://127.0.0.1:8765` with a drag-and-drop layout editor.
- A **full-screen Android app** that shows the panel. It talks only to the agent.

So the phone is a screen for the computer. When the Mac sleeps, the panel has nothing to show. That is fine for a
desk panel, but it is not a replacement for the home remote I built earlier.

## Will it run on a Moto E?

| Check | Moto E | PhoneBox needs | Result |
|---|---|---|---|
| Android version | 7.1.2 (LineageOS 14.1) | Android 5.0+ (6+ recommended) | OK |
| RAM | 1 GB | Light: heavy work runs on the computer | OK, panel may be slow |
| Free storage | about 800 MB | One APK | OK |
| Connection | USB to the Mac | USB (adb) or Wi-Fi | USB chosen |
| System WebView | Chromium 69 | 80 to run, 105+ to scale widgets | **Blocker** |

## The first snag: two servers wanted the same port

PhoneBox's USB mode uses an `adb reverse` tunnel on the phone's port **8765**. My home-remote server (the Python
server in Termux that drives the lights and TV) was already listening on that exact port. Two programs cannot share a
port, so one had to move.

I had two choices:

1. **Wi-Fi mode:** leave the home remote alone and let the Mac open port 8766 on my home network.
2. **USB mode:** move my home-remote server to port 8775 and keep the phone on the Mac's cable.

I went with USB. Nothing new listens on my Wi-Fi, the phone is charged by the Mac, and the panel wakes up when the
cable connects. The change was small: one port number in the server, its config file and the four home-screen apps
(Lights, TV, Clock, Stand), which I rebuilt and reinstalled.

![Lights app still working after the port move](screenshots/01-lights-after-port-move.png)

## The second snag: a WebView from 2018

The PhoneBox app draws its panel in Android's WebView, the built-in browser engine. LineageOS 14.1 on my Moto E still
had WebView 69. PhoneBox refuses to run below Chromium 80 and needs 105 for widgets to scale.

The fix is in PhoneBox's own troubleshooting guide: LineageOS publishes prebuilt WebView APKs, and **119.0.6045.134 is
the last Chromium that runs on Android 7** (from 120 on it needs Android 8). Because the phone is rooted, the new APK can
replace the one in `/system/app/webview/`. A normal `adb install` won't work, because the new APK is signed with a different key.

What I did:

1. Downloaded the ARM APK (commit `6d883cf` of LineageOS's `android_external_chromium-webview_prebuilt_arm`, stored with
   Git LFS) and checked its SHA-256 against the LFS object ID. `aapt` confirmed `com.android.webview`, 119.0.6045.134,
   armeabi-v7a.
2. Checked there was no WebView update in `/data` and enough room on `/system` (259 MB free; the new APK is 84 MB, the
   old one 54 MB).
3. Backed up the old `/system/app/webview/` to the Mac and checked the hash of the backup.
4. As root: remounted `/system` read-write, copied the new APK over the old one, set `644`, `root:root` and the SELinux
   label with `restorecon`, then remounted read-only and rebooted.

The phone booted in about a minute, `WebViewFactory` loaded 119.0.6045.134, and my Lights, TV and Stand apps still worked.
To undo it, copy the backed-up APK back the same way.

![Lights on WebView 119](screenshots/02-lights-webview119.png)

Lesson: don't use `adb shell monkey -p <app> 1` to open an app for a screenshot. It sends one random input event,
which can land on a button. Use `am start -n <package>/<activity>` instead.

## Security review before installing

PhoneBox can run commands on the computer and answer AI coding prompts, so I read the code before running it. What I
found:

**What it does well**
- The settings server listens only on `127.0.0.1`, and it rejects requests whose `Host` is not localhost (which stops
  DNS rebinding), cross-site browser requests and foreign `Origin` headers.
- The USB link runs over TLS with a pinned certificate and a per-phone key that the agent reads over adb. The key is
  exposed by the app only to the adb shell.
- Wi-Fi mode is off by default. When on, it uses HTTPS with a pinned certificate, a paired key and constant-time key
  checks.
- Clipboard sharing, notification mirroring and AI permission prompts are all off until you turn them on.
- No accounts, telemetry or cloud service of its own.

**Where the risk is, and what I did about it**
- **Command widgets run any shell command as you on the computer.** Anyone who can touch the phone can tap them. I only
  add widgets that are harmless (open an app, media keys), never anything that deletes, sends or logs in.
- **The one-line installer (`curl ... | bash`) runs the newest script from `main`.** I skipped it. I downloaded the
  v0.9.32 release zip and APK by hand and checked both against the release's `SHA256SUMS` file. I also compared the
  release against the code I had reviewed: the only security-relevant change since that release is in the Wi-Fi code,
  which I keep off.
- **My phone is rooted.** Any app with root can read PhoneBox's USB key, so root stays limited to the apps I already
  trust.
- **The phone app can ask for contacts, microphone and notification access.** Each is asked only when a feature that
  needs it is switched on, so I grant only what the widgets I use need.
- **Wi-Fi stays off**, and I never put a proxy in front of port 8765 (the project's own security notes warn that this
  would give everyone on the network the settings page).

## Installing it

**On the Mac (Apple silicon):** unzip `PhoneBoxAgent-0.9.32-osx-arm64.zip` and run `./PhoneBoxAgent`. The release
includes .NET, so nothing else is needed. The settings page opens at `http://127.0.0.1:8765`. I checked with `lsof`
that it listens only on loopback: 8765 for the settings page, plus a random loopback port for the USB tunnel. Nothing
listens on 8766 or on my network.

**On the phone:** `adb install PhoneBox-0.9.32.apk`. With the cable plugged in, the agent found the phone, set up
`adb reverse tcp:8765` and opened the panel by itself. The app has only its install-time permissions (internet,
vibrate, boot, network state). I didn't grant contacts, microphone or notification access.

Heads-up: on connection the agent turned the phone's screen saver off and set "stay awake while charging". That's
right for a desk panel, but it's worth knowing.

## Locking down the settings

What I turned off or hid before using it:

- **Claude Code "Ask on the phone"** was the one risky option on by default. I turned it off, so nobody can approve a
  coding agent's action from the phone. The Claude Code and Codex hooks are not installed.
- **Hidden pages:** Processes (it can end processes on the Mac) and Shortcuts (its defaults open Terminal), plus AI
  quotas, Sessions, Focus and World, which I don't need yet.
- **Wi-Fi/LAN, clipboard and notification bridges:** off.
- **No command or shell widgets** on any page I show.
- **Start at login** through the same LaunchAgent the official Mac installer writes (`~/Library/LaunchAgents/net.oxog.phonebox.agent.plist`), running a checksum-matched copy from `~/Library/Application Support/PhoneBox/app/`. Programs started at login may be blocked from reading `~/Documents` by macOS privacy rules, so the copy lives there instead.

Pages I kept: **Home** (clock and weather, media, CPU/GPU/RAM/network tiles), **System** (charts) and **Music**.

![The Home panel on the Moto E](screenshots/03-panel-home-blog.png)

![The layout editor on the Mac](screenshots/04-settings-editor-large.png)

## How it runs on 1 GB of RAM

Honestly: it works as a dashboard you glance at, but it isn't smooth. The clock and numbers update fine. Charts and page
swipes stutter, at about 110 ms a frame (roughly 9 fps). The panel uses about 150 MB of RAM and 13% CPU, with about
37 MB of RAM left free. A Snapdragon 200 running Chromium 119 is about as old as hardware gets for this.

Power was the other catch. With the screen forced on, the Mac's USB port barely kept up, and the phone sat at 10%. On a
phone with a broken power button, a flat battery means it can't be switched back on, so I turned the brightness down to about 30%. It then charged at roughly 0.25 A: 10% to 12% in nine minutes, so about four to five hours to full from the Mac's USB port.

## Cutting the cable: switching to Wi-Fi

After two days I wanted the phone off the Mac's cable. What that took:

1. **New keys first.** I generated a new Wi-Fi key and webhook key in Settings, because the old ones had appeared in a
   log while I was checking the config.
2. **Turned on** General › Wi-Fi & Tailscale › *Let the phone connect without the USB cable*, saved, then restarted the
   agent. It now listens on port 8766 (HTTPS with a pinned certificate) on every network the Mac joins.
3. **macOS firewall:** the first Wi-Fi connection hung until I clicked *Allow* on "accept incoming network
   connections". Until then, the phone just timed out.
4. **Pairing without the camera:** with the phone still on the cable, the agent handed it the new key and the Mac's
   addresses. No QR scan was needed, which helps with a fixed-focus camera.
5. **Power:** the screen stays on, so the phone moved to a wall charger. It charges faster there than on the Mac's USB port.

The trade-off: port 8766 is open on any Wi-Fi the MacBook joins, including cafés. It still needs TLS and the paired
key, but it's worth knowing. And if the router gives the Mac a new IP address, the phone needs one plug-in to learn it
again, so I'm giving the Mac a fixed IP in the router.

## The surprise: automatic updates

PhoneBox installs new releases by itself every 6 hours by default, on the Mac and on the phone over USB. In two days
it went from 0.9.32 to 0.10.4 without asking. I checked: every file matched the official release checksums, and the
security-relevant code hadn't weakened. But this agent can control my Mac, so I turned automatic updates off. Now I
read the changelog and update by hand.

## Making the widgets actually work

On Wi-Fi, a few widgets were blank. None of it was caused by Wi-Fi; each needed something extra on the Mac:

| Widget | Problem | Fix |
|---|---|---|
| Now Playing | "Nothing playing" | `brew install nowplaying-cli`. It even picks up a YouTube tab in Chrome |
| Volume | "n/a" | My sound goes to a monitor over DisplayPort, and macOS has no volume for that. `brew install m1ddc` lets PhoneBox *read* the monitor's level, but not change it |
| GitHub | "can't start gh" | Install `gh` and sign in, using a **read-only fine-grained token** (Pull requests, Commit statuses, Actions: read). The default `gh auth login` grants write access to every repo, far more than a status tile needs |
| AI quotas | "unavailable" | PhoneBox only uses the Claude Code *command-line* sign-in, not the desktop app's. I didn't want to install it for one tile, so I hid that page |
| Spotify key | did nothing | Spotify isn't installed. I pointed the key at `music.youtube.com` instead |

Two things I'd tell anyone doing this: copy GitHub tokens with the copy button, then load them with
`pbpaste | gh auth login --with-token`, because a hand-pasted token gave me a 401. And check every macOS permission
prompt before clicking Allow: I allowed one I didn't need ("control Terminal") and had to switch it off again under
Privacy & Security › Automation.

## Lessons

1. Check what the phone needs before anything else. Here it was the WebView version, not RAM or Android version.
2. Look for port clashes with things you already run.
3. Read the installer, then skip `curl | bash`: download the release and check its checksum.
4. Turn off anything that lets the panel act on the computer until you actually need it.
5. Check the auto-update setting on day one, not day three.
6. Give every integration the smallest sign-in that works, such as a read-only token, not your full account.
