# MacroDroid macros for Xiaomi HyperOS

Five [MacroDroid](https://www.macrodroid.com) macros, made for a Xiaomi 15T Pro (HyperOS 3, Android 17) and used
daily. All five together used **0.4 % of the battery** over 11 hours (batterystats: 11 mAh of 2737 mAh).

**Where to find what**

| What | Where |
|---|---|
| 📖 Guide with all background (HyperOS fixes, Shizuku, mobile data) | [XDA thread](https://xdaforums.com/t/guide-xiaomi-15t-pro-hyperos-3-android-17-shizuku-that-survives-reboots-no-more-5g-but-no-internet-and-a-few-more-fixes-no-root.4811338/) |
| 💬 Discussion / questions about the macros | Reddit r/macrodroid (link follows) · MacroDroid forum (link follows) |
| 🔧 Shizuku that starts by itself on HyperOS (needed by macros 2, 4, 5) | [shizuku-hyperos-autostart](https://github.com/Zmuggi/shizuku-hyperos-autostart) |
| 🔑 ShizuKey – ESP32 key for starting Shizuku without a PC | [shizukey](https://github.com/Zmuggi/shizukey) |

## Download

Download a `.macro` file and open it on the phone with MacroDroid (or *MacroDroid → Import*). All macros are
imported **disabled** – adapt them first (see below), then switch them on.

| File | Macro |
|---|---|
| [`macros/Home_WiFi_Smart.macro`](macros/Home_WiFi_Smart.macro) | Home Wi-Fi – Smart (location + car Bluetooth) |
| [`macros/Cellular_Diagnosis_Rescue.macro`](macros/Cellular_Diagnosis_Rescue.macro) | Cellular – diagnosis and rescue |
| [`macros/Car_Spotify.macro`](macros/Car_Spotify.macro) | Car – Spotify |
| [`macros/Shizuku_Watchdog.macro`](macros/Shizuku_Watchdog.macro) | Shizuku watchdog |
| [`macros/5G_only_screen_on.macro`](macros/5G_only_screen_on.macro) | 5G only when the screen is on (experiment) |

## The macros

**1. Home Wi-Fi – Smart (location + car Bluetooth)** – Wi-Fi on within 150 m of home, off beyond 250 m. Checks the
location immediately when the car's Bluetooth disconnects (Wi-Fi connected **6 s** after leaving the car – the old
version needed 4 minutes). Never switches off while connected to your home Wi-Fi or to a ShizuKey. Uses the
*MacroDroid Connectivity Helper*.

**2. Cellular – diagnosis and rescue** – checks real internet access (HTTP 204) after leaving Wi-Fi and on network
changes. After two failed checks: signal too weak (< −118 dBm) → only a log entry; IP works but DNS doesn't → reconnect
the VPN once; otherwise step 1 data off/on, step 2 airplane mode for 3 s (with Shizuku, only without Wi-Fi/call/hotspot,
with a safety check so airplane mode never stays on).

**3. Car – Spotify** – on connecting: volume 100 %, waits 2 s; if anything is already playing (e.g. the head unit
resumed a podcast) it does nothing, otherwise it starts Spotify. Pauses when disconnecting.

**4. Shizuku watchdog** – tests with a real shell command (`id -u`) whether Shizuku works; if not, sends the start
broadcast to the patched Shizuku app, tests again after 20 s and notifies you once if Shizuku stays down.

**5. 5G only when the screen is on (experiment)** – 30 s after the screen turns off (no call, no hotspot) only LTE/3G,
5G again as soon as the screen is on. 2G stays off. Needs Shizuku.

## What you have to adapt

- **Home Wi-Fi name:** `MeinWLAN` → your SSID (macro 1: condition *Wi-Fi connected*, macro 4: trigger *connected to Wi-Fi*).
- **Home location:** macro 1 uses `0.000000` as latitude/longitude in the distance formula. Replace both with your
  coordinates and replace `111195` in the longitude part with `111195 × cos(latitude)`.
- **Car:** Bluetooth device `MEIN AUTO` / `00:00:00:00:00:00` → select your car (macros 1 and 3).
- **ShizuKey:** `ShizuKey-XXXX` → your key's Wi-Fi name, or remove it.

## Requirements

MacroDroid (Pro recommended) 6.2.9 or newer, Connectivity Helper (macro 1), Shizuku (macros 2, 4, 5).

## Thanks

- **ArloSoft** for [MacroDroid](https://www.macrodroid.com).
- **RikkaW** and all contributors for [Shizuku](https://github.com/RikkaApps/Shizuku).

---

## Deutsch (Kurzfassung)

Fünf MacroDroid-Makros für Xiaomi HyperOS: WLAN Zuhause (Standort + Auto-Bluetooth), Mobilfunk-Diagnose und
-Rettung, Spotify im Auto, Shizuku-Wächter, 5G nur bei Display an. Alle werden **deaktiviert** importiert – vorher
anpassen: Heim-WLAN `MeinWLAN`, Koordinaten `0.000000`, Auto `MEIN AUTO`, ShizuKey `ShizuKey-XXXX`.
Anleitung und Hintergründe: [XDA-Thread](https://xdaforums.com/t/guide-xiaomi-15t-pro-hyperos-3-android-17-shizuku-that-survives-reboots-no-more-5g-but-no-internet-and-a-few-more-fixes-no-root.4811338/) · Fragen: Reddit (link follows) / MacroDroid-Forum (link follows) ·
Shizuku mit Autostart: [shizuku-hyperos-autostart](https://github.com/Zmuggi/shizuku-hyperos-autostart) · ShizuKey: [shizukey](https://github.com/Zmuggi/shizukey).
