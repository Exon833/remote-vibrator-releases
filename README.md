`There is a test server at 212.142.75.88:7777 if any of you want to test it`

# Remote Vibrator

This repository only hosts release downloads; the source code is private.

Hold a button on one phone and every other phone connected to the same server with the same password vibrates, with the same timing. Phones in a group can also send each other text messages, which arrive as notifications, vibration patterns you design in the app, and view-once photos and voice clips.

- **Server:** C++20, with a text UI built on [FTXUI](https://github.com/ArthurSonzogni/FTXUI). It relays messages between connected phones.
- **Client:** an Android app (Android 10 or newer) built with Kotlin and Jetpack Compose. It uses Material You colours and stays connected in the background through a foreground service.

## Security

- **End-to-end encryption:** vibrations, patterns and messages are encrypted on the phone with a key derived from the group password, so the server only relays data it can't read. The server never sees the password either. The app derives the keys itself: PBKDF2-HMAC-SHA256 (600,000 iterations) on the password, then HKDF splits that into a login token (the only thing sent to the server) and the group key. Each frame is AES-256-GCM with a random nonce and is padded to a fixed size, so the server can't tell a vibration from a message. A per-sender counter stops the server from replaying frames within a session, and the app remembers which photos and clips it has received, so a replay after a restart can't bring one back.
- **What the server can still see:** IP addresses, which connections share a group, how many phones are in it, and when frames are sent, which reveals the rhythm of a live hold (a pattern goes out as one frame). Photos travel in larger frames, so the server can tell that a photo was sent and roughly how big it is, but not what it shows. A malicious server operator can also try to guess weak group passwords offline from the login token, so use a long, random password for a private group. The open group (empty password) has a key anyone can compute, so it isn't private from the server.
- **Transport:** all traffic also uses TLS 1.3 only. On its first run the server creates its own self-signed certificate (`cert.pem` and `key.pem` in its working directory).
- **Certificate checking:** the app remembers the server's certificate on the first connection (trust on first use). It refuses to connect if the certificate later changes. Check the fingerprint the app pins against the one shown at the top of the server's screen.
- **Passwords:** the app never sends, logs or stores passwords in plain text (saved ones are encrypted, see below). The server groups phones by a salted hash of the login token and allows 5 login attempts per IP per minute.
- **Limits:** the server accepts at most 128 app connections, and 8 per IP; browsers on ports 80/443 have a separate budget. It drops clients that are idle or never log in, and rejects lines over 512 bytes. Each IP can relay at most 1 MiB of small frames a minute, so one phone can't flood its group off the server.
- **Server updates:** the server downloads updates only after checking an Ed25519 signature made with a key that never leaves the release machine, and the SHA-256 of the binary it names.
- **Versions:** end-to-end encryption needs app and server 1.5.0 or newer. The 1.5 app shows "This server doesn't support end-to-end encryption" on an older server, and a 1.5 server refuses older apps (they update themselves when opened).

## Running

1. **Server:** download `rv_server.exe` (Windows) or `rv_server-linux-x86_64` (Linux; run `chmod +x` on it first) from the [releases](../../releases) and run it as `rv_server [port] [--no-update]`. The default port is 7777. The server updates itself: it checks this repository when it starts and every 30 minutes, and when there's a newer release it downloads it, verifies its signature, replaces its own file and restarts (phones reconnect within seconds). This uses the `curl` command, which Windows 10 and 11 include and most Linux systems have, and needs write access to the folder the server is in. Start it with `--no-update` to turn this off. The server also listens on ports 80 and 443 when it can, and redirects web browsers to this page. On Linux those ports need root, so the server skips them and logs a note. Allow the port through your firewall, and set up port forwarding on your router if phones connect from outside your network. Press `q` to quit.
   On Linux, download the file itself (a release page or `/blob/` link gives you an HTML page, and running that fails with `syntax error near unexpected token 'newline'`):
   ```sh
   curl -LO https://github.com/Exon833/remote-vibrator-releases/releases/latest/download/rv_server-linux-x86_64
   chmod +x rv_server-linux-x86_64 && ./rv_server-linux-x86_64 7777
   ```
2. **App:** install `RemoteVibrator-*.apk` (allow installs from unknown sources). Enter the server's address, port and a shared password. Allow notifications when asked.

**Tools panel:** voice clips, photos, patterns and your nickname live in a panel on the right. Tap the tab on the right edge of the screen, or pull it to the left, to open it; tap outside it, swipe it back or press Back to close it. Received photos and clips stay on the main screen. At the bottom of the panel, **Phones** lists the other phones in your group by nickname, each with three bars for how good its connection is (from its round trip to the server), a shaking vibration icon while it's sending vibrations, and an icon showing its battery level and whether it's charging. Bars and battery show for phones with app 1.8.6 and 1.8.5 or newer; each phone sends its own readings end-to-end encrypted whenever they change.

**Nickname:** type a name in the panel and tap **Set**. Other phones then show it, instead of "Remote Vibrator", on your messages, photos and clips, and on their **View photo from …** buttons. It's sent end-to-end encrypted, so the server can't read it; clear the field and tap **Set** to stop showing one. Up to 32 bytes; phones before 1.8.2 ignore it.

**Patterns:** the panel's Patterns row is a quick menu. Tap a pattern to send it, long-press it to edit, or tap **+ New**. In the editor, press **Record** and tap a rhythm on the pad, or adjust each step's vibrate and pause times with the sliders; **Preview** plays it on your phone. A pattern goes out as one message and each phone plays it locally, so its timing stays exact even when the connection is slow or uneven, as it often is over Tor. Patterns can have up to 24 steps and last up to 30 seconds.

**Photos:** tap **Send photo** in the panel and pick one. The app shrinks it (to at most 1280 pixels and 256 KB) and re-encodes it, which also removes metadata such as location. Each other phone connected at that moment gets one view: the photo appears as **View photo (once)** and as a notification, and once opened it's deleted. Under the button you see how many of those phones opened your last photo. Photos are kept in memory only, never saved, and the viewer blocks screenshots and screen recording; nothing stops someone photographing the screen with another device, though. A phone that joins later doesn't get the photo. Photos need app 1.7.0 on both phones and a 1.7.0 server.

**Voice clips:** in the panel, tap the microphone circle to record (up to a minute; the waveform next to it shows what the microphone hears), tap it again to stop, then tap the send arrow. Like photos, each other phone connected at that moment can play the clip once, and you see how many heard it. The app asks for microphone access the first time. Clips are compressed to about 25 kbit/s (around 200 KB a minute); the recording is written to the app's private cache only while it's being made and deleted as soon as it stops, and received clips are played from memory. Voice clips need app 1.8.0 on both phones; a 1.7.0 phone in the group counts toward the total but can't play them. Up to 4 photos or clips can be sent a minute.

**Game controllers:** with a Bluetooth controller connected (tested with an Xbox Wireless Controller), a card under the Hold button lets the controller vibrate for incoming buzzes and patterns, sets how strongly with an **Intensity** slider (you feel a short test buzz when you let go of it), and can turn the phone's own vibration off. The controller vibrates in the background too. Its buttons work as the Hold button: A, B, X, Y, the bumpers, the stick clicks and the triggers (past halfway); Start, Select and the home button keep their usual jobs. Android only sends controller buttons to the app on screen, so they work as Hold only while the app is open.

Tick **Save** to keep the server as a profile, or **Auto-connect** to also connect to it automatically when the app opens, after a reboot, and after the app is updated or killed. Saved passwords are encrypted with a key held in the Android Keystore. When it starts, and then every hour while it's running (it keeps running in the background while connected), the app checks the latest release in [remote-vibrator-releases](https://github.com/Exon833/remote-vibrator-releases). If there's a newer version, it downloads the APK and Android asks you to confirm the install. Android only accepts the update if it's signed with the same key as the installed app.

Tick **Connect through Tor** to route the connection through Tor, which is built into the app: there's no need for Orbot, and it works alongside another VPN such as WireGuard. TLS and the certificate pin still apply end to end. Every connection and reconnect uses fresh SOCKS credentials, so Tor builds a new circuit each time. Tor resolves the server's name, so the phone does no DNS lookup. `.onion` addresses always go through Tor. The first time you connect to a server over Tor, the app shows its certificate fingerprint and asks you to confirm it; compare it with the fingerprint the server prints when it starts. If Tor can't connect, the app won't fall back to a direct connection. Tor exit relays can't reach private addresses (such as 192.168.x.x or 10.x.x.x), so use the server's public address or domain. While any profile uses Tor, update checks also go through Tor. Bundling Tor makes the APK about 29 MB.

The app keeps a permanent notification while it's connected. It keeps the phone partly awake, which uses battery, and reconnects automatically if the connection drops. If your phone's battery saver kills it anyway, set the app's battery usage to "Unrestricted".

## Protocol

The protocol is text with one command per line (`\n`), sent over TLS. A line can be at most 512 bytes, or 24 KiB once a phone has sent `CAP img`.

| Client to server | Server to client |
|---|---|
| `AUTH2 <token>`: 64 lowercase hex characters, derived from the password on the phone | `OK`, `ERR auth`, `ERR rate` |
| `CAP img`: only after the server sent `CAPS img`; the phone can take photo frames | `CAPS img` after `OK` (1.7.0+), `IMGPEERS <n>`: other phones here that take photos |
| `E <base64>`: a sealed frame, relayed to the rest of the group (frames over 480 characters, up to 21904, only between `CAP img` phones) | `E <sender id> <base64>`, `PEERS <n>`, `LEFT <sender id>` when a phone disconnects |
| `PING` | `PONG` |

Inside a sealed frame (end-to-end, the server can't read it) the body is one of `ON <ms>`, `OFF <ms>` (the sender's clock, so receivers replay the exact timing), `MSG <text>`, `PAT <vibrate>,<pause>,<vibrate>,...` (milliseconds), `IMG <id> <index> <count> <base64>` (one piece of a photo), `VOC <id> <index> <count> <base64>` (one piece of a voice clip), `SEEN <id>` (a phone opened that photo or clip) `NAME <nickname>` (the sender's nickname; a bare `NAME` clears it) `BAT <percent> <0|1>` (the sender's battery level and whether it's charging) or `NET <1-3>` (the sender's connection quality in bars).
