# Privacy Policy — Kastl

**Effective Date:** December 24, 2026  
**App Name:** Kastl (macOS, iOS, iPadOS, tvOS)  
**Developer:** Oleksandr Chernysh  
**Contact:** [majorbobdev@gmail.com](mailto:majorbobdev@gmail.com)  
**Repository:** [https://github.com/MajorBobAUT/KastlTV](https://github.com/MajorBobAUT/KastlTV)

---

## 1. Overview & Data Not Collected by the Developer

Kastl is designed with privacy first. **The app sends no personal data to the developer.**

- Kastl has **no developer-operated backend servers**.
- Kastl contains **no analytics SDKs**, **no third-party crash-reporting SDKs**, **no advertising networks**, and **no cross-app or cross-site tracking** (`NSPrivacyTracking = false`).
- Kastl does not require you to create an account with the developer.
- Kastl's privacy manifest (`PrivacyInfo.xcprivacy`) declares no collected data types.
- If you contact the developer yourself (email or a GitHub issue), the developer receives what you send, for example your email address or GitHub name and the text of your message, and uses it to answer and to fix problems. GitHub's own privacy statement applies to issues.

If you have opted in to share crash reports or diagnostics with developers through your Apple device's system privacy settings, Apple may provide anonymized crash logs via App Store Connect / Xcode Organizer. No third-party crash SDK is embedded in Kastl.

---

## 2. Local On-Device Storage & Apple Keychain

Playback state and app configuration are stored on your device:

- **On-device files, database & preferences:** Watch history, Continue Watching progress, favorites, profiles, custom shelves, channel lists, EPG data, artwork/metadata caches, playback settings, and offline downloads.
- **Error log:** A short log of recent errors, with logins and tokens in addresses masked where Kastl recognizes them (*Settings → Help & Info → Diagnostics*, where you can read and clear it). Kastl does not send it anywhere.
- **Apple Keychain:** Server passwords and access tokens, M3U playlist and guide addresses, API keys, and Trakt/Simkl sign-in tokens; on an Apple TV also the private key with which it opens the sign-ins sent to it (see section 3). The Keychain also holds what Kastl needs to continue or show a download (original addresses, private request headers, resume data) and to repeat a speed test; those entries are never synced.

**Logins in stream addresses are kept out of the database.** Many IPTV stream addresses (Xtream or M3U) contain a login or access token. Kastl removes these from the addresses of the channel list and from saved IPTV titles before they are written to the database and keeps them in the Keychain of this device only (never in iCloud Keychain); it puts them back in when a channel is played or a request is made. When updating from an earlier version, Kastl rewrites the addresses already stored and compacts the database file, so that no login remains in it. Saved IPTV movie and series listings are no longer kept in the database. On iPhone and iPad the database files are protected with the iOS file protection class *Complete Until First User Authentication* (readable after the first unlock, so playback and background downloads keep working). If a playlist uses more distinct logins than the Keychain holds for one source (2,048), its addresses keep their login; in that case Kastl leaves the database out of device backups.

**What can still contain credentials locally:** Kastl channels (stream and artwork addresses, including the server token for Plex, Jellyfin, or Emby), cached home rows (also with server tokens), and a login that you type directly into a server address. The saved Plex, Jellyfin, and Emby titles of your library are stored in the database without the server token; when updating from an earlier version, Kastl removes the tokens already stored there. The operating system's download service also keeps its own record of running downloads. These files are protected by your device's own security and may be part of your device backups. Keychain entries that are not in iCloud Keychain are bound to this device. A device that is restored from a backup therefore has the channel list but not the logins from stream addresses, and it has passwords and keys only if they arrive through iCloud Keychain: refresh the playlist or sign in again.

**Apple TV safety copy.** tvOS may clear the app's storage folder when the Apple TV runs low on space, which would remove sources, profiles, settings, the library, and the channel list. To avoid losing them, Kastl keeps a small copy (at most about 240 KB, compressed) in the Keychain of the Apple TV: the list of sources (without passwords and tokens, which are in the Keychain anyway; a login you typed into a server address would be part of it), profiles, settings, shelves, channel folders, watch progress, watchlist, favorites, and starred channels. It is never synced and never leaves the device. If tvOS has cleared the storage, Kastl fills in at launch what is missing from this copy, never overwrites data that exists, and tells you when it restored something or when data is gone and no copy exists. After you delete and reinstall Kastl, the copy is only a reserve: if iCloud sync is on and your iCloud holds Kastl data, that data is used and the copy is not; the copy is used only if iCloud sync is off or iCloud has nothing. Channels and the TV guide are loaded again from your sources.

---

## 3. iCloud Sync, iCloud Keychain & Backup Files

Everything in this section uses your own private Apple account. The developer has no access to it. Apple's [Privacy Policy](https://www.apple.com/legal/privacy/) applies.

### iCloud sync and iCloud backup

- **When it is active:** When iCloud is available to Kastl, sync is **on until you turn it off** (*Settings → iCloud & Transfer → Sync with iCloud*). Turning it off stops further syncing; it does not delete what is already in iCloud. *Sync to iCloud → Upload* additionally saves a backup file to iCloud Drive when you use it (Mac, iPhone, iPad).
- **What it contains:** Settings; source names, server addresses, and user names; profiles; home rows; watch progress, watched history, watchlist, and favorites with basic title details; channel folders, favorite channels, and Kastl channels; your TMDB and OMDb API keys; for each Apple TV its public key and the source sign-ins encrypted for it (see *Sign-ins for Apple TV*); which profile was used last; a list of what has been uploaded and notes of what you removed (so that it is not brought back); and the name of the device and a random identifier of the installation that wrote the data. It uses Apple's iCloud Key-Value Store (`NSUbiquitousKeyValueStore`) and, on Mac, iPhone, and iPad, the private iCloud Drive container `iCloud.com.oleksandrchernysh.kastl` (Apple TV has no iCloud Drive).
- **What is left out** (never stored there in readable form; the encrypted copies for Apple TV described below are the only exception, and only for source sign-ins)**:** Passwords, access tokens, Trakt and Simkl keys and sign-ins (OAuth tokens), M3U playlist and guide addresses, IPTV movie and episode playback addresses, and logins written into addresses as `user:password@` or as common login or token parameters. Detection is based on these forms; a secret placed elsewhere in a server or image address is not recognized.
- **Profile photos:** A profile photo is chosen through the system photo picker (Kastl gets only the picture you pick, without its location or other metadata) and is stored only on your device and – while iCloud sync is on – in your own iCloud; it is never sent to the developer.
- **On another device:** With iCloud sync on, a new installation takes over what is in your iCloud on its own, without asking, and selects the profile used last. Where a password or playlist address is missing and does not arrive through iCloud Keychain (on Apple TV: as described below), Kastl shows which source lacks its sign-in so that you can connect it again.
- **Data from earlier versions:** Earlier versions could write M3U addresses and server tokens to iCloud. An updated device replaces the synced copies when it next syncs. A backup file uploaded earlier keeps its content until you upload again or delete it, and a device still running an earlier version can upload such data again.

### Sign-ins for Apple TV

- **What it is for:** Apple TV receives nothing through iCloud Keychain. From build 52 on, your iPhone, iPad, or Mac hands it the sign-ins of your sources (Xtream, M3U, Jellyfin, Emby, Plex, WebDAV): password, access token, or playlist and guide address.
- **How:** Each Apple TV creates a key pair. The private key stays in that Apple TV's Keychain, for that device only; the public key, with a random identifier, goes into your iCloud Key-Value Store. Your iPhone, iPad, or Mac encrypts each sign-in for that key (HPKE, with Apple's CryptoKit) and puts only the encrypted result there. Only that Apple TV can open it.
- **When it is active:** When *Sync with iCloud* is on, on the Apple TV and on the sending device, and *Sync passwords and keys with iCloud Keychain* is on on the sending device (both are on by default). It happens when Kastl runs on these devices; there is nothing to confirm. It needs build 52 or later on both.
- **What it relies on:** The Apple TV's public key reaches your other devices through your iCloud. This protects your sign-ins as long as your Apple Account is yours alone: someone who can change the data in your iCloud could put their own key there and would then receive copies they can open.
- **How to turn it off:** Turn off the iCloud Keychain switch on your iPhone, iPad, and Mac (each removes the copies it wrote; new and changed passwords then stay on that device), or turn off *Sync with iCloud* on the Apple TV (its public key and the copies for it are removed). Removing a source removes its copies. Sign-ins an Apple TV has already received stay on it until you remove the source.
- **Not included:** Trakt and Simkl sign-ins, API keys (your TMDB and OMDb keys are part of iCloud sync as listed above), and logins taken out of stream addresses. An Apple TV that has not run Kastl for 180 days is forgotten and announces itself again the next time.

### iCloud Keychain (separate switch, on by default)

- On Mac, iPhone, and iPad, *Settings → iCloud & Transfer → Sync passwords and keys with iCloud Keychain* stores server passwords and tokens, M3U addresses, API keys, and account sign-ins (such as Trakt and Simkl) in your iCloud Keychain. From build 49 on it is **on unless you turn it off** (earlier builds: off unless you turned it on); if you turned it off before, it stays off. While it is off, new and changed values are stored on the device only. Apple TV never writes to iCloud Keychain; how it gets the sign-ins of your sources is described above. Logins contained in stream addresses, download data, and the Apple TV safety copy are never synced.
- A local copy of source sign-ins and API keys also stays in this device's Keychain; Kastl uses it when the iCloud Keychain entry is not available. Trakt and Simkl sign-ins keep no such copy while the switch is on: your devices share that entry, so signing out of Trakt or Simkl on one device signs you out on your other devices that use iCloud Keychain.
- Updating Kastl loses nothing: existing iCloud Keychain entries remain. Where the switch becomes on with the update, what is stored on the device is handed to iCloud Keychain (a newer entry there is kept).
- Turning the switch off removes nothing from iCloud Keychain; the encrypted copies this device wrote for Apple TV are removed. When you yourself remove a source or an API key, or disconnect your only connected account, this device's entry and the iCloud Keychain entry are deleted at once. Local copies on your other devices are removed when the removal reaches them through iCloud sync (for a source, after the 30 days described below); Trakt and Simkl API keys have to be removed on each device. Trakt and Simkl sign-ins share one entry: with the switch off, disconnecting just one of two connected accounts changes this device only.
- **Sources removed automatically:** If a source disappears because it was removed on another device (through iCloud sync) or because you import a configuration without it, its sign-in stays in this device's Keychain for 30 days, so that it is still signed in if it comes back. Kastl deletes it the first time it starts after that. Such an automatic removal of a source never deletes anything from iCloud Keychain.

### Backup files

A configuration file you export leaves out credentials unless you choose **Include credentials (unencrypted)**. With that option, passwords, tokens, keys, and playlist addresses are readable by anyone who has the file.

---

## 4. User-Configured Media Sources

Kastl is a client application for media sources that you choose to connect, including:

- **Plex**, **Jellyfin**, and **Emby** media servers
- **WebDAV** shares (e.g., NAS devices)
- **Xtream Codes** panels and **M3U / IPTV** playlists

Your device connects **directly** to the servers and addresses you configure; channel logos, artwork, guides, and trailers are loaded from the addresses those sources supply. Some addresses use unencrypted HTTP. Kastl does not proxy your traffic through any developer server. These sources receive the login you enter for them, what you request and play, your IP address, and an app identification such as `Kastl/1.0 (iOS)` (for IPTV you can choose a different User-Agent). Your relationship with any media server or IPTV provider is governed by that service's own privacy practices.

- **What Plex, Jellyfin, and Emby servers receive:** your sign-in credentials or token, what you request and play (including playback progress), the app name, version, and platform, a random identifier for this installation, and a device name. On a Mac this is the **computer name**; on iPhone, iPad, and Apple TV only the **device type**.
- **Plex sign-in:** Signing in to Plex contacts **plex.tv** (including `clients.plex.tv`) with the same app, installation, and device information, and retrieves the list of your servers. You approve the sign-in in your browser (`app.plex.tv`) or by entering a code at `plex.tv/link`. Privacy Policy: [https://www.plex.tv/about/privacy-legal/](https://www.plex.tv/about/privacy-legal/)
- **Offline downloads** are available only from Plex, Jellyfin, Emby, and WebDAV. IPTV content (M3U/Xtream) can only be streamed. Files saved by earlier versions stay on your device.

---

## 5. Other Third-Party Services

Your device communicates **directly over HTTPS** with the services below. As with any internet connection, each service receives your IP address.

Kastl contains no API keys of its own for TMDB, OMDb, Trakt, or Simkl: these services work only with keys that you enter yourself in *Settings*, and then under your own account with them.

- **The Movie Database (TMDB):** Posters, backdrops, descriptions, cast information, trailers, and discovery rows, when a TMDB key is available. TMDB receives the key, your metadata language, what you search for in Kastl, and the titles, years, or IDs of movies and shows to be looked up, including titles from your own sources. The *Genres* row on Home asks TMDB for its genre list and for popular titles of each genre (genre IDs, language) and, for themed genres such as Anime or Zombies, public TMDB keyword IDs; a genre page asks for more of them. The *Awards* row needs no request of its own: the list of award winners is part of the app, and only the TMDB IDs of its titles are looked up for posters when you open an award's page. None of this involves your viewing history or your sources.  
  *This product uses the TMDB API but is not endorsed or certified by TMDB.*  
  Privacy Policy: [https://www.themoviedb.org/privacy-policy](https://www.themoviedb.org/privacy-policy)
- **OMDb (Open Movie Database):** Optionally used to fetch episode ratings, when an OMDb key is available. OMDb receives the key, the IMDb ID of the show, and the season number.  
  Website: [https://www.omdbapi.com/](https://www.omdbapi.com/) — Terms of Use: [https://www.omdbapi.com/legal.htm](https://www.omdbapi.com/legal.htm) (we found no separate privacy policy)
- **Trakt** and **Simkl:** Optional, with your own account. Once you connect one, Kastl sends it what you play with the playback progress (scrobbling) and what you mark as watched or unwatched, identified by title IDs (and, for movies, title and year). Trakt additionally receives changes to your watchlist, and Kastl imports your watched history and paused playback from Trakt. They appear in the app only when a corresponding key is available.  
  Privacy Policies: [https://trakt.tv/privacy](https://trakt.tv/privacy), [https://simkl.com/about/policies/privacy/](https://simkl.com/about/policies/privacy/)
- **IntroDB (`api.introdb.app`):** Intro, recap, and credits times. **Off by default** (*Settings → Player → Advanced → IntroDB*). Only when you turn it on, Kastl sends the IMDb ID of the movie or show you play, with season and episode number.  
  Terms: [https://introdb.app/docs/terms](https://introdb.app/docs/terms) (we found no published privacy policy as of December 1, 2026)
- **Cloudflare speed test (`speed.cloudflare.com`):** Only when you run the speed test, Kastl downloads test data from Cloudflare. The same test also downloads part of a recently played stream from your own server, if there is one.  
  Privacy Policy: [https://www.cloudflare.com/privacypolicy/](https://www.cloudflare.com/privacypolicy/)
- **YouTube trailers:** Only when you open a YouTube trailer. Kastl does not play it itself: it opens outside the app, in the YouTube app if it is installed and otherwise in your browser (Apple TV: the YouTube app). Kastl has no embedded web player. Google receives the video request from that app or browser and may process further data under its policy: [https://policies.google.com/privacy](https://policies.google.com/privacy)
- **Apple sample video (`devstreaming-cdn.apple.com`):** Only when you play the sample.

The developer does not receive or store data transmitted between your device and these services.

---

## 6. Apple TV Local Network Configuration Transfer

On Apple TV (tvOS), Kastl includes an optional backup/configuration transfer tool (*Settings → iCloud & Transfer → Receive from iPhone or computer*):

- It starts a temporary local-network-only HTTP upload endpoint exclusively while that screen is open.
- Access is protected by a rotating **6-digit PIN** displayed on the Apple TV screen. After 5 wrong codes a new PIN is generated; after 3 used-up PINs (15 failed attempts) receiving ends.
- The transfer stays on your local network (LAN) and does not reach any external server. It is not encrypted, so use it only on a network you trust.


### Local server during playback with AetherEngine (iPhone, iPad, Apple TV)

While a movie or series plays with the player AetherEngine, Kastl runs a small web server on your device. It exists so that the system player (AVPlayer) and AirPlay can fetch the stream that Kastl prepares from the file you play.

- It runs only during such a playback and stops with it.
- It accepts connections on the local network, on the IPv4 addresses of your device (not only on the device itself), on a random port. The traffic is **not encrypted**. The address contains a random token; there is no other sign-in.
- It serves only the video being played. It is not an upload endpoint and gives access to no other file or data.
- Because of it, no data is sent to the developer or to any external server. Other devices on the same network that know the address, port, and token could fetch the stream while it runs, so use a network you trust.

---

## 7. Data Deletion & Your Rights

All app data resides on your device or in your private Apple account, so you control it:

- **Clear Caches & Downloads:** Clear metadata/image caches in **Kastl → Settings**; delete offline downloads in Kastl's Downloads screen (or in Finder at `~/Downloads/Kastl` on macOS, or the **Files** app on iOS/iPadOS).
- **Remove Sources & Profiles:** Delete individual media sources, profiles, or watch history inside Kastl.
- **Data held by third parties:** For data in a Plex, Jellyfin, Emby, Trakt, Simkl, or other account or server, use that service or ask its operator.
- **Disconnect Optional Services:** Disconnect **Trakt** or **Simkl** and remove API keys in **Kastl → Settings**.
- **iCloud:** Turn off iCloud sync in **Kastl → Settings**; remove Kastl's iCloud data in your device's **Settings → Apple Account → iCloud**.
- **Deleting the App:** Deleting Kastl removes its local app data. Data in iCloud, Keychain entries, and files in `~/Downloads/Kastl` on a Mac can remain. To remove Keychain entries, remove your sources, keys, and accounts in Kastl first.

---

## 8. Children's Privacy

The app sends no personal data to the developer, so the developer does not knowingly collect personal information from children under the age of 13 (or the applicable age of digital consent in your jurisdiction) through the app.

---

## 9. Changes to This Privacy Policy

This Privacy Policy may be updated from time to time to reflect changes in Kastl or applicable legal requirements. Any updates will be published at this URL with a revised **Effective Date**.

---

## 10. Contact

If you have questions or requests regarding privacy, please contact:

- **Developer:** Oleksandr Chernysh
- **Email:** [majorbobdev@gmail.com](mailto:majorbobdev@gmail.com)
- **GitHub:** [https://github.com/MajorBobAUT/KastlTV/issues](https://github.com/MajorBobAUT/KastlTV/issues)

---

## Datenschutzhinweis (Kurzfassung auf Deutsch)

**Gültig ab:** 24. Dezember 2026  
**App:** Kastl (macOS, iOS, iPadOS, tvOS) — **Entwickler:** Oleksandr Chernysh ([majorbobdev@gmail.com](mailto:majorbobdev@gmail.com))

- **Keine Datenerhebung durch den Entwickler:** Kastl betreibt keine eigenen Server und enthält weder Analytics- noch Werbe- oder Tracking-SDKs (`NSPrivacyTracking = false`). Die App sendet keine personenbezogenen Daten an den Entwickler. Wenn du ihm selbst schreibst (E-Mail oder GitHub-Issue), erhält er, was du sendest, und nutzt es zum Antworten und zur Fehlerbehebung.
- **Lokale Speicherung & Schlüsselbund (Keychain):** Wiedergabeverlauf, Profile, Einstellungen, Senderlisten, Caches und Offline-Downloads liegen auf deinem Gerät. Server-Passwörter und -Tokens, M3U-Playlist- und EPG-Adressen, API-Schlüssel und Trakt/Simkl-Anmeldungen liegen im Schlüsselbund; auf einem Apple TV auch der private Schlüssel, mit dem er die an ihn geschickten Anmeldungen öffnet. **Logins in Stream-Adressen liegen nicht in der Datenbank:** Viele IPTV-Adressen (Xtream/M3U) enthalten ein Login oder Token. Kastl nimmt diese aus den Adressen der Senderliste und gemerkter IPTV-Titel heraus, bevor sie in die Datenbank geschrieben werden, und legt sie nur im Schlüsselbund dieses Geräts ab (nie im iCloud-Schlüsselbund); beim Abspielen und bei Anfragen werden sie wieder eingesetzt. Beim Update schreibt Kastl bereits gespeicherte Adressen um und verdichtet die Datenbankdatei, sodass kein Login darin zurückbleibt. Gespeicherte IPTV-Film- und Serienlisten werden nicht mehr in der Datenbank gehalten. Auf iPhone und iPad sind die Datenbankdateien mit der iOS-Dateischutzklasse „Complete Until First User Authentication“ geschützt (nach dem ersten Entsperren lesbar, Wiedergabe und Hintergrund-Downloads laufen weiter). Nutzt eine Playlist mehr verschiedene Logins, als der Schlüsselbund für eine Quelle aufnimmt (2.048), behalten ihre Adressen das Login; dann nimmt Kastl die Datenbank aus den Geräte-Backups aus. **Weiterhin lokal mit möglichen Zugangsdaten:** Kastl-Kanäle (bei Plex/Jellyfin/Emby samt Server-Token), zwischengespeicherte Startseiten-Reihen (ebenfalls mit Server-Token) und ein in die Server-Adresse eingetippter Login. Außerdem führt Kastl lokal ein kurzes Fehlerprotokoll, in dem erkannte Logins und Tokens maskiert sind. Die gemerkten Plex-, Jellyfin- und Emby-Titel der Bibliothek liegen ohne Server-Token in der Datenbank; beim Update entfernt Kastl dort bereits gespeicherte Tokens. Auch der Download-Dienst des Betriebssystems führt eigene Daten zu laufenden Downloads. Diese Dateien können Teil deiner Geräte-Backups sein. Schlüsselbund-Einträge, die nicht im iCloud-Schlüsselbund liegen, gehören zu diesem Gerät: Auf einem aus dem Backup wiederhergestellten Gerät fehlen deshalb die Logins aus Stream-Adressen, und Passwörter und Schlüssel sind nur da, wenn sie über den iCloud-Schlüsselbund ankommen; dann Playlist neu laden oder neu anmelden. **Apple-TV-Sicherheitskopie:** tvOS kann den App-Speicher bei Platzmangel leeren (Quellen, Profile, Einstellungen, Bibliothek, Senderliste). Deshalb legt Kastl auf der Apple TV eine kleine Kopie (höchstens etwa 240 KB, komprimiert) im Schlüsselbund ab: Quellenliste (ohne Passwörter und Tokens; ein in eine Server-Adresse eingetippter Login wäre darin enthalten), Profile, Einstellungen, Reihen, Kanalordner, Wiedergabestände, Merkliste, Favoriten und markierte Sender. Sie wird nie synchronisiert und verlässt das Gerät nicht. Hat tvOS den Speicher geleert, füllt Kastl beim Start Fehlendes daraus auf, überschreibt nie vorhandene Daten und meldet, wenn etwas wiederhergestellt wurde oder Daten fehlen und keine Kopie existiert. Nachdem du Kastl gelöscht und neu installiert hast, ist die Kopie nur eine Reserve: Ist der iCloud-Sync an und liegen Kastl-Daten in deiner iCloud, gelten diese und die Kopie wird nicht verwendet; sie wird nur genutzt, wenn der iCloud-Sync aus ist oder in iCloud nichts liegt.
- **iCloud-Sync und iCloud-Backup:** Ist iCloud verfügbar, ist der Sync **eingeschaltet, bis du ihn ausschaltest**. Er enthält Einstellungen, Quellen (Name, Server-Adresse, Benutzername), Profile, Reihen, Wiedergabestände, Listen, Kanalordner, Favoriten-Sender, Kastl-Kanäle, deine TMDB- und OMDb-Schlüssel, das zuletzt genutzte Profil, eine Liste des Hochgeladenen und Vermerke über Entferntes (damit es nicht zurückkommt) sowie Gerätenamen und eine zufällige Installationskennung. Ausschalten stoppt den weiteren Abgleich, löscht aber nichts in iCloud. Nie in lesbarer Form enthalten (einzige Ausnahme sind die unten beschriebenen verschlüsselten Kopien der Quellen-Anmeldungen für Apple TV) sind Passwörter, Tokens, Trakt/Simkl-Schlüssel und -Anmeldungen, M3U-Adressen, IPTV-Wiedergabeadressen sowie Logins in der Form `benutzer:passwort@` oder als übliche Login-/Token-Parameter; Geheimnisse an anderer Stelle einer Server- oder Bildadresse werden nicht erkannt. Backup-Dateien früherer Versionen in iCloud behalten ihren Inhalt, bis du neu hochlädst oder sie löschst. Eine neue Installation übernimmt bei eingeschaltetem Sync den Stand aus deiner iCloud von selbst, ohne Rückfrage, und wählt das zuletzt genutzte Profil; fehlt einer Quelle die Anmeldung, zeigt Kastl das an.
- **Profilfoto:** Ein Profilfoto wählst du über die Systemauswahl (Kastl erhält nur das gewählte Bild, ohne Standort und andere Metadaten); es wird nur auf dem Gerät und – wenn der iCloud-Sync an ist – in deiner eigenen iCloud gespeichert und nie an den Entwickler übertragen.
- **Anmeldungen für den Apple TV:** Apple TV bekommt nichts über den iCloud-Schlüsselbund. Ab Build 52 gibt dein iPhone, iPad oder Mac ihm die Anmeldungen deiner Quellen (Xtream, M3U, Jellyfin, Emby, Plex, WebDAV): Passwort, Zugriffstoken oder Playlist- und Programmadresse. Jeder Apple TV erzeugt ein Schlüsselpaar; der private Schlüssel bleibt im Schlüsselbund dieses Geräts, der öffentliche kommt mit einer zufälligen Kennung in deinen iCloud-Key-Value-Speicher. Das sendende Gerät verschlüsselt jede Anmeldung für diesen Schlüssel (HPKE mit Apples CryptoKit) und legt nur das Verschlüsselte dort ab; öffnen kann es nur dieser Apple TV. **Aktiv,** wenn „Mit iCloud abgleichen“ auf dem Apple TV und auf dem sendenden Gerät an ist und dort auch der Abgleich über den iCloud-Schlüsselbund (beides ab Werk an); es geschieht, wenn Kastl auf diesen Geräten läuft, ohne Bestätigung. **Voraussetzung:** Der öffentliche Schlüssel erreicht deine anderen Geräte über deine iCloud. Geschützt sind deine Anmeldungen, solange nur du Zugriff auf deinen Apple Account hast: Wer die Daten in deiner iCloud ändern kann, könnte dort seinen eigenen Schlüssel ablegen und bekäme dann Kopien, die er öffnen kann. **Abschalten:** den iCloud-Schlüsselbund-Schalter auf iPhone, iPad und Mac ausschalten (jedes Gerät entfernt seine Kopien; neue und geänderte Passwörter bleiben dann auf diesem Gerät) oder auf dem Apple TV „Mit iCloud abgleichen“ ausschalten (sein öffentlicher Schlüssel und die Kopien für ihn werden entfernt). Wird eine Quelle entfernt, verschwinden ihre Kopien; bereits empfangene Anmeldungen bleiben auf dem Apple TV, bis du die Quelle entfernst. Nicht dabei: Trakt- und Simkl-Anmeldungen, API-Schlüssel und Logins aus Stream-Adressen. Ein Apple TV, auf dem Kastl 180 Tage nicht lief, wird vergessen und meldet sich beim nächsten Mal neu an.
- **iCloud-Schlüsselbund (eigener Schalter, abschaltbar; Mac, iPhone, iPad):** Ab Build 49 **standardmäßig an** (ältere Builds: standardmäßig aus); wer ihn ausgeschaltet hat, bei dem bleibt er aus. Apple TV schreibt nie in den iCloud-Schlüsselbund. Abgeglichen werden Server-Passwörter und -Tokens, M3U-Adressen, API-Schlüssel und Anmeldungen wie Trakt und Simkl; nie abgeglichen werden Logins aus Stream-Adressen, Download-Daten und die Apple-TV-Sicherheitskopie. Von Quellen-Anmeldungen und API-Schlüsseln bleibt zusätzlich eine lokale Kopie im Schlüsselbund dieses Geräts, die Kastl nutzt, wenn der iCloud-Eintrag nicht verfügbar ist. Trakt- und Simkl-Anmeldungen haben bei eingeschaltetem Schalter keine solche Kopie: Wer sich auf einem Gerät abmeldet, ist auch auf den anderen Geräten mit iCloud-Schlüsselbund abgemeldet. Beim Update geht nichts verloren: Die auf dem Gerät gespeicherten Werte werden an den iCloud-Schlüsselbund übergeben (ein dort neuerer Eintrag bleibt). Ausschalten löscht nichts aus dem iCloud-Schlüsselbund; die verschlüsselten Kopien, die dieses Gerät für Apple TV geschrieben hat, werden entfernt. Entfernst du selbst eine Quelle oder einen API-Schlüssel oder trennst dein einziges verbundenes Konto, werden der Eintrag dieses Geräts und der im iCloud-Schlüsselbund sofort gelöscht. Lokale Kopien auf deinen anderen Geräten verschwinden, wenn das Entfernen sie über den iCloud-Sync erreicht (bei Quellen nach den folgenden 30 Tagen); Trakt- und Simkl-API-Schlüssel musst du auf jedem Gerät entfernen. Trakt und Simkl teilen sich einen Eintrag: Bei ausgeschaltetem Schalter wirkt das Trennen nur eines von zwei Konten nur auf diesem Gerät. **Automatisch entfernte Quellen:** Verschwindet eine Quelle, weil sie auf einem anderen Gerät entfernt wurde (iCloud-Sync) oder weil du eine Konfiguration ohne sie importierst, bleibt ihre Anmeldung 30 Tage im Schlüsselbund dieses Geräts, damit sie bei einer Rückkehr noch angemeldet ist; beim ersten Start danach löscht Kastl sie. Ein solches automatisches Entfernen einer Quelle löscht nie etwas aus dem iCloud-Schlüsselbund.
- **Backup-Dateien:** Exporte enthalten Zugangsdaten nur, wenn du das ausdrücklich wählst (dann unverschlüsselt).
- **Eigene Medienquellen:** Dein Gerät verbindet sich direkt mit deinen Servern. Plex, Jellyfin und Emby erhalten Anmeldung/Token, deine Anfragen und den Wiedergabestand, App-Name/-Version/Plattform, eine zufällige Installationskennung und einen Gerätenamen (Mac: Computername; iPhone, iPad, Apple TV: nur der Gerätetyp). Die Plex-Anmeldung läuft über **plex.tv**. Alle Quellen erhalten deine dort eingegebenen Zugangsdaten, deine Anfragen, deine IP-Adresse und eine App-Kennung. Offline-Downloads gibt es nur von Plex, Jellyfin, Emby und WebDAV; IPTV wird nur gestreamt.
- **Weitere Dienste** (direkt per HTTPS, sie sehen deine IP-Adresse): TMDB (erhält Schlüssel, Sprache, deine Suchbegriffe und nachzuschlagende Titel bzw. IDs, auch aus deinen Quellen; für die Reihe „Genres“ zusätzlich Genre-IDs und TMDB-Schlagwort-IDs (für Themen wie Anime oder Zombies), für „Awards“ nur die TMDB-IDs der Gewinnertitel – die Gewinnerliste selbst ist Teil der App) und OMDb (IMDb-ID, Staffel) für Metadaten; Trakt/Simkl optional (nur sichtbar, wenn ein Schlüssel vorliegt; erhalten nach dem Verbinden Wiedergabestand und Gesehen-Markierungen, Trakt auch die Merkliste); **IntroDB** (`api.introdb.app`) nur nach Einschalten – übermittelt IMDb-ID, Staffel und Folge; **Cloudflare-Speedtest** (`speed.cloudflare.com`) nur, wenn du den Test startest; **YouTube-Trailer** nur, wenn du einen öffnest (er öffnet außerhalb von Kastl: in der YouTube-App, sonst im Browser, auf Apple TV nur in der YouTube-App; Kastl hat keinen eingebetteten Web-Player). *Dieses Produkt nutzt die TMDB-API, wird jedoch nicht von TMDB unterstützt oder zertifiziert.*
- **Apple-TV-Transfer im lokalen Netzwerk:** Läuft nur im LAN, nur solange der Bildschirm geöffnet ist, unverschlüsselt und durch eine rotierende 6-stellige PIN geschützt (nach 5 falschen Codes neue PIN; nach 3 verbrauchten PINs, also 15 Fehlversuchen, endet der Empfang).
- **Lokaler Server bei der Wiedergabe mit AetherEngine (iPhone, iPad, Apple TV):** Solange ein Film oder eine Serie mit dem Player AetherEngine läuft, betreibt Kastl auf deinem Gerät einen kleinen Webserver, damit der System-Player (AVPlayer) und AirPlay den aufbereiteten Stream abrufen können. Er läuft nur während dieser Wiedergabe, nimmt Verbindungen im lokalen Netzwerk an (IPv4-Adressen des Geräts, zufälliger Port, unverschlüsselt, zufälliges Token in der Adresse) und liefert nur das gerade laufende Video. Dadurch gehen keine Daten an den Entwickler oder an externe Server; andere Geräte im selben Netzwerk, die Adresse, Port und Token kennen, könnten den Stream während der Wiedergabe abrufen.
- **Löschung & Rechte:** Caches, Downloads, Quellen, Profile und Konten entfernst du in der App; iCloud-Daten in den Geräteeinstellungen. Beim Löschen der App können iCloud-Daten, Schlüsselbund-Einträge und am Mac die Dateien in `~/Downloads/Kastl` bestehen bleiben. Bei Fragen wende dich an [majorbobdev@gmail.com](mailto:majorbobdev@gmail.com).
