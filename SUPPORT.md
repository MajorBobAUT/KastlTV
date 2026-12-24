# Kastl Support

Need help with **Kastl** on macOS, iOS, iPadOS, or tvOS? You're in the right place.

> **Important Notice:** Kastl is a standalone media player client. **Kastl does not provide, host, sell, or include any TV channels, movies, series, streams, or playlists.** You connect your own media servers or playlists. See our [Terms of Use](./TERMS.md) and [Privacy Policy](./PRIVACY.md).

---

## Contact Support

- **Email:** [majorbobdev@gmail.com](mailto:majorbobdev@gmail.com)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/MajorBobAUT/KastlTV/issues)

When reporting an issue, please include:
1. Your device and OS version (e.g., macOS 15, iOS 18, tvOS 18)
2. Your Kastl version and build number (found in **Settings → Help & Info**)
3. Source type (Plex, Jellyfin, Emby, WebDAV, M3U, or Xtream Codes)
4. Playback engine used (AVPlayer or mpv)
5. Steps to reproduce the issue (please do **not** share passwords, API keys, or private stream URLs)

---

## Quick Start

### Supported Platforms
- **macOS 14.0+**
- **iOS 18.0+**
- **iPadOS 18.0+**
- **tvOS 18.0+**

### Supported Media Sources
- **Plex** media servers
- **Jellyfin** media servers
- **Emby** media servers
- **WebDAV** shares (e.g., NAS / cloud WebDAV)
- **M3U / IPTV** playlists (with optional EPG)
- **Xtream Codes** accounts

### Test Playback Without an Account
On first launch, tap **Play a Sample Video** on the Home welcome screen. Kastl plays Apple's public HLS test stream so you can immediately verify playback, seeking, audio/subtitle track selection, and Picture in Picture before adding your own sources.

### Adding Your First Source
1. Open **Settings → Sources** (or tap **Add a Source** on the welcome screen).
2. Choose your source type (Plex, Jellyfin, Emby, WebDAV, M3U Playlist, or Xtream Codes).
3. Enter your server address or playlist URL and sign in if required.
4. Return to **Home**, **Library**, or **Live TV** to browse and play your media.

### Optional Metadata & Watch History Services
- Configure **TMDB** (posters, descriptions, cast, trailers) or **OMDb** (ratings) under **Settings → Metadata** (called **Accounts & Metadata** when a Trakt or Simkl key is available).
- **Trakt** and **Simkl** sync your watch history and scrobble playback. They appear only when a corresponding key is available.
- **IntroDB** intro/credits times are off by default; turn them on under **Settings → Player → Advanced → IntroDB**.

---

## Troubleshooting & FAQ

### 1. Local Network Permission (Can't reach Plex / Jellyfin / Emby / NAS)
To reach home media servers on local IP addresses (such as `http://192.168.x.x:8096`), Apple requires **Local Network** permission:
- **iOS / iPadOS:** Open **Settings → Privacy & Security → Local Network** and enable **Kastl**.
- **macOS:** Open **System Settings → Privacy & Security → Local Network** and enable **Kastl**.
- **tvOS:** Open **Settings → Apps → Kastl** (or accept the prompt on first server access).

Also make sure your device and media server are on the same network (or reachable via your VPN) and that any server firewall allows incoming connections on the configured port.

### 2. iCloud Sync Not Updating Across Devices
- Ensure all devices are signed into the **same Apple Account** with **iCloud Drive** enabled.
- Verify that iCloud sync is turned on under **Kastl → Settings → iCloud & Transfer**.
- **New device:** With iCloud sync on, a new installation sets itself up from iCloud on its own, without asking. This can take a few minutes; Home says while the setup is still on its way. If a source is missing its sign-in, Home names it: open **Sources** and select **Reconnect**.
- **Passwords and playlist addresses are not part of the synced list of sources.** This includes account sign-ins, Trakt and Simkl keys, and M3U playlist and guide addresses. (Your TMDB and OMDb keys are part of iCloud sync.) The others reach your other Macs, iPhones, and iPads through **Sync passwords and keys with iCloud Keychain**: from build 49 on it is on by default (check that it was not turned off; on earlier builds turn it on), and iCloud Keychain has to be on for your Apple Account on each device. Apple TV does not use iCloud Keychain: see the next point.
- **Sign-ins on Apple TV:** From build 52 on they arrive by themselves, encrypted for that Apple TV. You need: build 52 or later on the Apple TV and on your iPhone, iPad, or Mac; **Sync with iCloud** on for both; **Sync passwords and keys with iCloud Keychain** on for the iPhone, iPad, or Mac. Open Kastl on the Apple TV, then on your iPhone, iPad, or Mac, and give iCloud a moment. If a sign-in still does not arrive: open **Sources** on the Apple TV and select **Reconnect**, or move a configuration file exported with **Include credentials (unencrypted)** and delete the file afterwards.
- **Channels are listed but don't start:** Many IPTV providers allow only one stream at a time. Stop playback on your other devices, wait a moment, and try again.
- **"The playlist address isn't on this device":** Edit the source under **Settings → Sources** and enter the address again.
- **After an update:** Credentials that were synced before stay in iCloud Keychain and remain usable. From build 49 on the iCloud Keychain switch is on unless you had turned it off; open Kastl once on a device that already has your passwords so they reach the others.
- **Trakt and Simkl:** With iCloud Keychain on, your devices share the sign-in, so signing out on one device signs you out on the others that use it.

### 3. Apple TV Configuration & Backup Transfer
Typing long URLs or playlist details on Apple TV is tedious, so Kastl includes a local-network transfer tool:
1. On Apple TV, go to **Settings → iCloud & Transfer → Receive from iPhone or computer**.
2. Keep this screen open—Apple TV displays a local URL and a **6-digit PIN**.
3. On an iPhone, iPad, or computer connected to the **same Wi-Fi/LAN**, open the URL in a browser, enter the 6-digit PIN, and upload your backup file.
4. For security, after 5 wrong codes a new 6-digit code is generated, and after 3 used-up codes (15 failed attempts) receiving ends. The local server also shuts down as soon as you leave the screen. The transfer is not encrypted, so use it only on a network you trust, especially for a file that includes credentials.

### 4. Switching Playback Engines (AVPlayer / mpv) & Subtitles / Audio
Kastl supports multiple playback engines so you get the best compatibility and HDR rendering:
- **Separate defaults:** Choose the engine for **Movies & series** under **Settings → Player** and the **Player** for Live TV / IPTV under **Settings → Channels & Guide**.
- **Automatic fallback:** If AVPlayer cannot open a container or codec (such as MKV, DTS, or certain live IPTV streams), Kastl falls back to **mpv** automatically.
- **On-the-fly switching:** During playback, use the engine row in the player panel; on a Mac you can also press **⌘E** to toggle between AVPlayer and mpv.
- **Earlier versions:** KSPlayer is no longer included. If it was selected before, Kastl uses mpv instead.
- **HDR & Dolby Vision:** MP4/MOV/HLS streams played with **AVPlayer** support native HDR10, HLG, and Dolby Vision profiles on compatible displays. MKV and Live TV streams played with **mpv** output HDR10/HDR10+/HLG or tone-map cleanly to SDR.
- **Subtitles & Audio:** Switch audio and subtitle tracks directly from the player overlay (or press **A** / **S** on macOS, and **G** / **H** for subtitle timing offset). External subtitles and bundled clean sans-serif subtitle fonts (Arimo, Inter, Lato, Noto Sans, Open Sans) are supported.

### 5. Picture in Picture (PiP), Background Audio & AirPlay
- **Picture in Picture:** Available during video playback with the **AVPlayer** engine (open the player panel). It is not available while **mpv** is playing.
- **Background Audio & Now Playing:** Audio continues playing when you lock your device or switch apps, with Lock Screen and Control Center controls integrated via `MPNowPlayingInfoCenter` and `MPRemoteCommandCenter` for both AVPlayer and mpv.
- **AirPlay:** With **AVPlayer**, video can be sent to an Apple TV through the system's AirPlay controls. With **mpv**, the AirPlay button in the player panel routes the **sound** (for the picture, use the system's screen mirroring); use the audio delay trim control if needed to fine-tune lip-sync.

### 6. Offline Downloads
- **Sources:** Downloads are available only from **Plex, Jellyfin, Emby, and WebDAV**, on Mac, iPhone, and iPad. IPTV (M3U / Xtream Codes) can only be streamed.
- **Earlier IPTV downloads:** Finished files stay and can be played. Unfinished ones can't be continued; you can remove them in Downloads.
- **macOS:** Downloaded movies and episodes are saved to `~/Downloads/Kastl` so you can view, copy, or delete them directly in Finder.
- **iOS / iPadOS:** Downloads are accessible in the **Files** app under **On My iPhone / On My iPad → Kastl → Downloads** and are excluded from iCloud/device backups.

---

## Legal & Policies

- [Privacy Policy](./PRIVACY.md)
- [Terms of Use](./TERMS.md)
- [Open Source Licenses & Attributions](./LICENSES.md)
