# Stream Manager for OBS on Linux

> [!IMPORTANT]
> **Transparency: 100% of this project's code was written by an AI, Claude (Anthropic) in [Claude Code](https://claude.com/claude-code).** That covers the server, web pages, OBS plugins, KWin effect, phone app and tests, as well as the text on this page. The ideas, decisions, taste and testing in real streams are mine. OBS, libraries and speech models come from their respective developers.

*[Deutsche Version](README.md)*

A self-built streaming system for Twitch and YouTube: one shared chat, custom scenes and alerts, retro filters for picture and sound, voice control, and an old Huawei P40 Pro as a control deck. It runs on your own PC.

**See it live:** [Twitch](https://www.twitch.tv/c00r5_) · [YouTube](https://www.youtube.com/@c00r5_)

> [!NOTE]
> This is a **project showcase**. The source code is not published at the moment. The interface is in German, and all names in the pictures are made up.

![Start scene with clock, game and live chat](bilder/szene-start.jpg)

## Contents
- [Why](#why)
- [How it works](#how-it-works)
- [All features](#all-features): [Chat](#chat-window) · [Title and game](#title-and-game) · [Scenes](#scenes) · [Alerts](#alerts) · [Avatar and inputs](#avatar-webcam-and-inputs) · [Filters](#retro-filters) · [Text-to-speech](#text-to-speech) · [Song requests](#song-requests) · [Channel points](#channel-points) · [Voice](#voice-control-captions-chat-in-your-ear) · [YouTube](#youtube-together-with-twitch) · [Safety net](#safety-net) · [Privacy](#privacy) · [Chapters and clips](#chapter-marks-and-clips) · [Dock](#control-panel-in-obs) · [Settings](#settings-page) · [Maintenance](#maintenance)
- [Huawei P40 Pro as a control deck](#huawei-p40-pro-as-a-control-deck)
- [Technology and tests](#technology-and-tests)
- [Status](#status)

## Why
It began with a cluttered OBS, two chats in two windows, flashy overlays from third-party services and a YouTube stream that had to be started separately. That led to four goals:

1. **Everything in one place:** one chat, one settings page
2. **Its own look:** dark and calm, no ads or third-party logos
3. **Local:** external services only where there is no other way
4. **Easy to use:** no need to touch the code

## How it works
A small program collects everything and turns it into web pages that only this PC can see. OBS shows them as browser sources.

```mermaid
flowchart LR
  T[Twitch] <--> P[Local server<br>Python, aiohttp]
  Y[YouTube] <--> P
  S[Spotify] <--> P
  G[Google voices] <--> P
  M[Speech recognition<br>local] <--> P
  P <--> C[Chat window]
  P <--> E[Settings page]
  P <--> O[OBS with custom plugins]
  P --> K[KWin: filters and privacy guard<br>on the monitor]
  H[Huawei P40 Pro] <-->|USB| U[Deck server]
  U <--> O
  U <--> P
  O --> Z[Stream on Twitch and YouTube]
```

**From opening OBS to the end of a stream:**
1. **OBS opens.** A script inside OBS starts the server, the chat window appears, and the phone switches to its OBS page.
2. **The start check** looks at logins, keys and plugins. The dress rehearsal makes a short test recording if you want one.
3. **One click on “Start Streaming”.** HDR is switched off, the YouTube broadcast is created, and the picture comes on like an old device. Twitch and YouTube start together.
4. **During the stream** chat, alerts, channel points and song requests come together. A watchdog checks every 5 seconds whether something is stuck.
5. **Ending.** Picture and music switch off like an old device, both streams end, and HDR comes back. The server closes along with OBS.

## All features

### Chat window
- **Twitch and YouTube in one window,** with 7TV and BTTV emotes, viewer counts and stream duration
- **Write** to both platforms or just one
- **Moderate:** reply (Twitch), delete, timeouts from 1 minute to 24 hours, ban, plus “undo” for 20 seconds
- **Open questions** stay at the top until they are answered or ticked off
- **Viewer memory:** since when and in how many streams someone has been there, plus your own notes
- **“New here”** marks people writing on Twitch for the first time
- **Event list** with followers, subs, bits and raids. Any alert can be repeated or triggered by hand.
- **Muted microphone warning** when you talk and nobody can hear it
- Hide bots, notification sound, font size, demo with sample messages

![Chat window with the title and game panel open](bilder/titel.jpg)

<details>
<summary><b>What happens in the background</b></summary>

- **Reading needs no login:** the server reads Twitch chat anonymously from the official chat server. For YouTube it uses the website's unofficial interface and looks for a live stream every 30 seconds.
- **A login** is only needed for writing, moderating and changing the title.
- **Mute warning:** OBS also reports the microphone level before muting. That is how the program notices someone talking to nobody.
- **Notes and visits** stay on the PC. One-time visitors without a note are forgotten after 180 days.
</details>

### Title and game
- One title for both platforms or separate ones, and the Twitch game with search and recent choices
- **Automatic category:** when a Steam game starts, the Twitch category is set. It can also just suggest it, along with the last title used for that game.
- **Prepare the YouTube title:** it is set when you go live.

<details>
<summary><b>What happens in the background</b></summary>

- Every 5 seconds the program checks whether Steam has started a game and takes the name from Steam's files. It only sets a category with exactly the same name. Otherwise it asks once and remembers the answer.
- When the title changes, YouTube deletes everything you leave out. The program therefore reads description and tags first and sends them along.
</details>

### Scenes
- **Five scenes:** Start, Game, Desktop, Break and Ending
- **A lower strip instead of an overlay:** chat, alerts, song, inputs and avatar sit below the game and cover nothing. When one is hidden, the rest moves up.
- **Start, break and ending** with clock, chat, your own text, a rotating info line and moving or custom backgrounds
- **Recap at the end:** duration, messages, viewers, followers, subs and thanks
- **Song display** from the running music player
- **Scene follows the game:** when a game starts, OBS switches from the desktop to the game, and back afterwards. If you switch to the desktop yourself, it stays there.
- **Colors and fog** of your choice

![Game scene with chat, alert, song and avatar in the lower strip](bilder/szene-spiel.jpg)
![Ending scene with stream statistics](bilder/szene-ende.jpg)

<details>
<summary><b>What happens in the background</b></summary>

- The fog is a shader, a small program on the graphics card, not a video.
- To close gaps, the server moves the OBS sources in 27 small steps, which takes just under half a second.
- The program knows a game is running because it delivers its picture to OBS, so this works without Steam too. It never leaves Start, Break or Ending by itself.
- **Correct brightness:** games looked far too bright in OBS because a brightness curve was applied twice. A custom filter removes it. The measured deviation dropped from 52 to below 1 out of 255 levels.
</details>

### Alerts
- **For** followers, subs, gifted subs, bits, Super Chats, members, raids and redeemed channel points
- **Your own videos, GIFs and sounds** with trimming, size, position and volume
- **All texts editable,** as are the badges for mods, VIPs and bots
- **Latest follower, sub and gifter** appear where the alerts are otherwise shown

<details>
<summary><b>What happens in the background</b></summary>

- The server runs the queue and decides when each alert starts and ends. It does not rely on feedback from the pages in OBS, because that sometimes stopped after hours.
- It asks Twitch for new followers every 15 seconds, so no third-party bot is needed.
- Uploaded clips are shortened and brought to the same loudness.
</details>

### Avatar, webcam and inputs
- **Webcam, avatar or nothing,** switchable during the stream
- **Avatar** made of four pictures of your own: it blinks, bobs and moves its mouth with the microphone.
- **Input display** for controller or keyboard and mouse, automatic if you like

<details>
<summary><b>What happens in the background</b></summary>

- The mouth follows the microphone level from OBS, with an adjustable threshold.
- Only a few gaming keys are passed on from the keyboard. Any other key briefly hides the display, so nothing you type ends up on stream.
</details>

### Retro filters
| Look | Picture | Sound |
|---|---|---|
| VHS tape | blurry, shifted colors, noise band | hiss, hum, warbling music |
| CRT television | curved, scanlines, color dots | small speaker in a wooden box |
| Super 8 film | sepia, scratches, dust, shaky | rattling projector, crackle |
| Security camera | greenish, grainy | intercom |
| Handheld 1989 | four shades of green, coarse pixels | 8-bit steps, tiny speaker |
| Film noir | black and white, hard shadows | old cinema sound with pops |

- **Chosen separately** for start, break and ending and for game and desktop, each with its own strength
- **More sounds:** vinyl record, station platform announcement and answering tape
- **Switching on and off** like the real device: the CRT collapses into a line, the Super 8 film burns through, and in film noir the iris closes.
- **Six microphone voices:** warehouse, old telephone, two-way radio, megaphone, 1940s radio, empty hall. They are only heard on stream and in recordings.

![The six looks compared](bilder/filter.jpg)

<details>
<summary><b>What happens in the background</b></summary>

- A custom OBS plugin computes the picture as a shader and the sound in C. It was measured at about 1 ms per frame at most.
- The click on “Stop Streaming” is intercepted: first the effect plays, then the stream ends. A second click ends it at once, and without an answer from the server the stream still ends.
- If the picture ever stays black, it comes back after 30 seconds at the latest.
- The microphone effect is off after every OBS start, so nobody talks like a loudspeaker by accident.
</details>

### Text-to-speech
| Command | What happens |
|---|---|
| `!tts text` | A voice reads the text aloud on stream |
| `!ttsname name` | What the voice calls you |
| `!stimme` | Shows your voice, `!stimme liste` lists all of them |
| `!stimme weiblich` (female), `männlich` (male), `zufall` (random), *name*, `standard` | Changes your voice |

- Every viewer has a fixed voice. It can also read messages that come with subs and bits.
- **Adjustable:** who may use it, length, speed, volume, waiting time and slots per person
- **Protection:** blocked words, even spelled like `w0rd` or `w o r d`. Links are not read.

<details>
<summary><b>What happens in the background</b></summary>

- The voices come from Google. The server counts the characters and goes silent before the monthly limit you set, so it costs nothing.
- If a message is deleted or someone is banned, reading stops immediately.
</details>

### Song requests
| Command | What happens |
|---|---|
| `!sr song` | Requests a song via Spotify, by link or title |
| `!skip` | Votes to skip |
| `!song` | Names the current song |

- **Adjustable:** who may request, length, requests per person, votes needed, explicit songs, blocked artists and titles
- **Queue** in the chat window with remove and next

<details>
<summary><b>What happens in the background</b></summary>

- Spotify cannot take songs back out of its queue. So only one request sits there at a time, and the rest wait in the program itself.
- Requests from YouTube are normally ignored because the music cannot be heard there.
</details>

### Channel points
- **Six picture filters and six voice effects** for a limited time, plus “First!”, song request and text-to-speech. Each reward can be switched off separately and has its own name, price, text, duration and cooldown.
- **The filter hits the streamer too.** It covers the real main monitor on top of the running game and is visible on stream at the same time, without being applied twice.
- **Filters the streamer picks** stay on stream only. Their own monitor remains untouched.
- **The sound matches the picture:** while a picture filter is running, game, music and alerts sound like it too. Microphone and Discord stay normal, so people can still understand each other.
- **Voice effects apply to everyone who talks:** to the microphone and to friends on Discord. They are only heard on stream and in recordings.
- **Everyone sees and hears who did it:** a large card with its own pictogram appears in the middle of the picture, and a voice announces it on stream.
- **Demo without a stream** and a stop button

![The card shown on a redemption, next to the reward pictograms](bilder/kanalpunkte.jpg)

<details>
<summary><b>What happens in the background</b></summary>

- The program creates the rewards on Twitch itself and shows them only during a stream and only while they work.
- Redemptions arrive over an outgoing connection to Twitch, so nothing on the PC has to be open to the outside.
- If something fails, viewers get their points back. After a lost connection the program catches up on redemptions up to 2 minutes old and refunds older ones.
- The monitor is changed by a custom effect in the window manager KWin. It uses the same shader as OBS and has its own clock, so it ends even if the server crashes.
- The announcement is generated on your own PC, without a cloud. It belongs to the card, so the two stay together even when several redemptions are waiting. Viewers who picked a name with `!ttsname` are called by it.
- If a lot of redemptions arrive, the voice speaks at most six times a minute. All cards still appear.
- If the program crashes in the middle of an effect, it cleans up leftover sounds the next time it connects to OBS.
- If a filter the streamer picked was already on, the redeemed one replaces it for that time. When OBS is capturing the monitor, it leaves out its own filter, which would otherwise be applied on top.
</details>

### Voice control, captions, chat in your ear
Three features, each with its own switch, all off at first:
- **Directing by voice** (in German), each starting with “Computer”. A trial level only shows what it understood.
  - Scenes: “Pause”, “zeig das Spiel” (show the game) and the other scenes
  - Music: next song, which song is playing, music off, music on
  - Microphone: off, on
  - Chat: read out an open question, tick it off
  - Stream: how many viewers, how long have I been live, mark a moment
  - Emergency: filter off, panic
- **Captions:** speech is sent to Twitch as optional captions, the picture itself stays the same.
- **Chat in your ear:** a voice reads out questions and new viewers, on the headphones only and at most four times a minute.

<details>
<summary><b>What happens in the background</b></summary>

- Speech recognition and announcements run on your own PC's processor, without a cloud. A command takes about 75 ms. Nothing is stored.
- **No triggering in conversation:** “Computer” has to come after a pause at the start of a sentence, and the whole sentence has to be the command.
- Ending panic mode and ending the stream are deliberately not possible by voice.
- Before each private announcement the program checks whether OBS records that audio output. If so, it stays silent.
- With voice control and captions both off, the microphone is not analyzed for this at all.
</details>

### YouTube together with Twitch
- **One click** starts and stops both. If YouTube fails, Twitch keeps running.
- **Separate quality for YouTube:** resolution, encoder (AV1, HEVC, H.264) and bitrate
- **Restart individually:** either platform on its own, without interrupting the other

<details>
<summary><b>What happens in the background</b></summary>

- A custom OBS plugin sends the second stream and reconnects after dropouts.
- **Why YouTube sometimes got stuck:** most likely YouTube created the broadcast only once the picture was already arriving, and then never started it.
- **Prevention:** the program now creates the broadcast before the first frame arrives. The plugin waits for this for 12 seconds at most.
- **Repair:** if YouTube still gets stuck, the program disconnects only YouTube for just under a minute and reconnects, up to four times with longer breaks. It never cuts a broadcast that is live.
</details>

### Safety net
- **Start check:** reports expired logins, missing keys and plugins that did not load, each with a solution
- **Dress rehearsal:** checks accounts, ingest servers, scenes, disk space and title, and makes an 8-second test recording. It never goes live.
- **Watchdog:** reloads stuck overlays and reports a weak connection or an overloaded PC
- **Panic button:** to the break scene in about 0.2 seconds, everything except music muted. When you lift it, the sound returns exactly as it was.
- **HDR lock:** HDR is switched off when the stream starts and back on afterwards, so colors look right on stream.

![Start check with two notices and buttons to fix them](bilder/startcheck.jpg)

<details>
<summary><b>What happens in the background</b></summary>

- The watchdog only fixes what cannot cause further damage. Everything else it reports with instructions.
- The test recording is really evaluated: picture not black, sound present, microphone neither too quiet nor clipping, no lost frames.
- Panic makes a hard cut, because a fade would show the screen for another moment. The state even survives a restart.
- The HDR lock does not switch in the middle of a stream because the picture can go black briefly. You only get a notice.
- If the server crashes, it restarts after 2 seconds.
</details>

### Privacy
- **Privacy guard:** password managers, messengers, mail, payment pages and notifications stay visible on the monitor but are missing from the screen capture.
- **Reachable locally only:** server and settings page cannot be seen from outside.
- **Credentials** are kept in a file only your own user can read, and are never shown again after saving.

<details>
<summary><b>What happens in the background</b></summary>

- A script in the window manager removes these windows from every capture while OBS is open. Which ones is set in a list you can edit.
- With a browser, the whole window disappears while a matching tab is in front.
</details>

### Chapter marks and clips
- **Chapter marks** for the YouTube description are created along the way from game changes, raids and your own moments. All that is left is to adjust and copy them.
- **Mark a moment** sets the mark 20 seconds before the click, because you always press too late.
- **Save clip** keeps the last few seconds from OBS.

### Control panel in OBS
A custom dock right inside OBS: webcam or avatar, inputs, filters with strength, microphone effect, panic, clip, moment, dress rehearsal, text-to-speech, song requests, Discord sound, last alert, next song and ending the stream. Dots show whether Twitch, YouTube and the microphone are running.

### Settings page
Twenty sections in five groups: basics, help while streaming, joining in the chat, alerts, picture and sound. Almost everything applies at once. Microphone, webcam, scenes and music player are picked from lists.

![Settings page with the menu on the left, text-to-speech section](bilder/einstellungen.jpg)

### Maintenance
- **Plugins rebuild themselves:** after an update of OBS, Qt or KWin, the program recompiles its own extensions. It only installs the OBS plugins if all of them build and load, otherwise the old ones stay.
- **Daily backup** of the whole setup. Every archive is read back and checked, and the last 14 are kept.
- **Restore** with one command, even under a different user name

## Huawei P40 Pro as a control deck
A retired P40 Pro sits next to the PC, connected only by USB cable, with no accounts and no cloud. It controls the stream and the PC without leaving the game.

![Control deck with scenes and switches](bilder/pult.jpg)

### What it can do
| Page | Contents |
|---|---|
| **System** | HDR, temperature, load and power draw of the graphics card, processor, memory, Minecraft server, reboot into Windows |
| **OBS** | five scenes, Discord on stream, volume, effects, clip length, moment, panic, avatar or webcam. If OBS is closed, it can be started here |
| **Games** | the eight most recently played Steam games, ready to launch |
| **Appearance** | 15 color palettes for the whole desktop and a color of the day |

- **Always visible:** clock, OBS status, temperatures, “mic everywhere”, “mic in OBS” and “clip”
- **Volume:** sliders for microphone, game, Discord, browser and music on stream. Only dragging changes anything, a tap does not.
- **Effects:** six voices and six picture filters with one tap. While your voice is altered, a bright bar warns you on every page. Tapping it turns the effect off.
- **Clips without a stream too:** without OBS, a lightweight recorder takes over, in HDR as well and with the game's sound only. The length ranges from 20 seconds to 5 minutes.
- **Moments:** timestamps for later editing, also saved as a chapter mark during a stream
- **The page follows OBS:** when OBS opens, the OBS page appears. When it closes, the system page comes back.
- **Landscape and portrait.** In landscape everything fits without scrolling. The phone dims after 2 minutes and goes almost dark after 10.

**Effects,** here with an altered voice and the warning bar at the top:
![Picture and voice effects on the control deck](bilder/pult-effekte.jpg)

**Volume on stream:**
![Five sliders for microphone, game, Discord, browser and Spotify](bilder/pult-lautstaerke.jpg)

**System,** with HDR and Windows locked during the stream:
![Temperatures, memory and Minecraft server on the control deck](bilder/pult-system.jpg)

**Appearance:** the chosen color applies to the desktop and the deck.
![Fifteen color palettes and the color of the day](bilder/pult-aussehen.jpg)

### How the deck works
```mermaid
flowchart LR
  A[Custom Android app<br>full screen] <-->|USB cable, WebSocket| U[Deck server<br>Python on the PC]
  U <--> O[OBS<br>scenes, sound, clips]
  U <--> P[Stream manager<br>effects, panic, moments]
  U --> R[Recorder<br>clips without OBS]
  U --> D[Desktop<br>HDR, colors, games]
```

- **Connection:** the Android tool `adb` forwards an address on the phone through the USB cable to the PC. The median response time is 3.5 ms, and no Wi-Fi is needed.
- **App:** about 60 lines of Java that only show the PC's page in full screen. All other addresses are blocked. If the connection drops, it retries every 2 seconds.
- **Just plug it in:** the server starts with the desktop, sets up the connection and opens the app. When the server stops, the phone screen turns off.
- **Real state instead of assumptions:** the deck shows what OBS and the stream manager report, and checks after switching whether it worked. If a tap does not get through, it says so.

### What happens behind the deck
- **Fixed actions only:** the phone cannot send arbitrary commands. Every choice is checked against a list, and foreign websites are rejected.
- **Protection against slips:** HDR, programs, games and Windows need a long press. During a stream or recording, HDR and the reboot into Windows are locked.
- **Clips pick their own source:** if OBS is open for streaming, the clip comes from OBS with the full stream sound, otherwise from the recorder. If OBS opens in the meantime, it takes over within about 10 seconds.
- **“Clip saved”** only appears once the file is really finished.
- **Wrong audio channel:** if a game's sound does not land in the game channel, the deck asks and assigns it permanently.
- **Without the phone:** the recorder stops by itself after 10 minutes.
- **Panic with a fallback:** if the stream manager does not answer, the deck switches to the break scene and mutes the microphone itself.

### How it came about
1. **Cleaned up:** 32 preinstalled apps removed, without root and with a way to bring them back.
2. **No other system:** Huawei no longer hands out unlock codes, so the original Android stayed.
3. **A custom app instead of a browser:** the built-in browser demanded consent to data collection.
4. **Old technology:** the built-in web view matches Chromium 88. Newer CSS features are missing, and the interface does without them.
5. **The lost first tap:** after every restart the first button press vanished. Compression on the connection was to blame, and without it everything works.
6. **Left out on purpose:** chat, viewer count, music keys, screen lock and using the phone as a webcam

## Technology and tests
| Part | Technology |
|---|---|
| Server | Python 3, aiohttp, WebSockets, reachable only at `127.0.0.1` |
| Pages | HTML, CSS and JavaScript without a framework, fog as a WebGL2 shader |
| OBS plugins | C and C++: second stream output, picture and sound filters, Qt control panel |
| Control | obs-websocket, plus a Lua script for startup and fades |
| Speech | Parakeet and Silero via sherpa-onnx, Piper for announcements, all local on the CPU |
| Monitor | KWin effect in C++ for redeemed filters, KWin script for the privacy guard |
| Control deck | Python server, HTML interface, Android app in Java, `adb` over USB |
| System | Linux, KDE Plasma on Wayland |

That is about 10,000 lines of code including the control deck, plus more than 300 automated checks. The tests run against simulated services and an invisible second OBS, and never go live.

## What came out of it
- **Browser docks in OBS** do not work on Wayland, so the control panel is a Qt plugin of its own.
- **Do not rely on feedback:** after hours, OBS pages sometimes stopped answering. The server now runs the alert timing itself.
- **Measure instead of guessing:** only a simple test cube showed why games were too bright in OBS.
- **Less is more:** two finished demos, a monster hunt for the chat and a 3D room as a backdrop, were left out because they would have cluttered the picture.

## Status
A private hobby project, created in late December 2026 and used in streams lasting several hours.

- **Used in real streams:** chat, scenes, YouTube together with Twitch, channel points and the automatic YouTube reconnect
- **Tested, but not yet proven live:** voice control, captions, privacy guard, the redeemed filter on the streamer's own monitor, card, announcement and sound filter for redemptions, the YouTube broadcast created in advance and the HDR lock
- **Control deck:** scenes, sound, clips, effects and panic have been checked with the real OBS. The moment button in a real stream and the reboot into Windows are still to be tested.

## Rights
Text and images on this page: all rights reserved. Twitch, YouTube, Spotify, OBS and Huawei are trademarks of their owners, and this project is not affiliated with any of them. Font: Outfit (SIL Open Font License).
