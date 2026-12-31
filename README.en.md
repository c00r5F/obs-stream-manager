# Stream Manager for OBS on Linux

*[Deutsche Version](README.md)*

A self-built streaming system for Twitch and YouTube: one shared chat, custom scenes and alerts, retro filters for picture and sound, and an old phone as a control deck. It runs on your own PC.

**See it live:** [Twitch](https://www.twitch.tv/c00r5_) · [YouTube](https://www.youtube.com/@c00r5_)

> [!NOTE]
> This is a **project showcase**. The source code is not published at the moment. The interface is in German, and all names in the pictures are made up.

![Start scene with clock, game and live chat](bilder/szene-start.jpg)

## Why
It began with a cluttered OBS, two chats in two windows, flashy overlays from third-party services and a YouTube stream that had to be started separately. That led to four goals:

1. **Everything in one place:** one chat, one settings page
2. **Its own look:** dark and calm, no ads or third-party logos
3. **Local:** external services only where there is no other way
4. **Easy to use:** no need to touch the code

## What it does

### One chat for both platforms
Twitch and YouTube in one window, with viewer counts, events and a warning when the microphone is muted. Unanswered questions stay at the top, and you can keep a note on any viewer. Replies, deletions, timeouts and bans happen right there, and so do title and game.

![Chat window with the title and game panel open](bilder/titel.jpg)

### Scenes and alerts
Chat, alerts, the current song and an avatar that moves its mouth with the microphone sit below the game, so they cover nothing. Start, break and ending have their own scenes, the last one with a recap and thanks.

![Game scene with chat, alert, song and avatar in the lower strip](bilder/szene-spiel.jpg)
![Ending scene with stream statistics](bilder/szene-ende.jpg)

### Retro filters for picture and sound
Six looks, written as an OBS plugin. Each has a matching sound, from a warbling tape to a rattling projector. When the stream starts, the picture switches on like an old device, and it switches off the same way at the end. The microphone has six voices, such as telephone, two-way radio or warehouse announcement.

![The six looks compared](bilder/filter.jpg)

### Viewers join in
| Command | What happens |
|---|---|
| `!tts text` | A voice reads the text aloud on stream |
| `!stimme weiblich` | Changes your own voice, every viewer has a fixed one |
| `!sr song` | Song request via Spotify, Twitch only |
| `!skip` | Votes to skip the song |
| `!song` | Names the current song |

With **channel points**, viewers on Twitch switch on a picture filter or voice effect for a short time:
- **The filter hits the streamer too.** It covers the real main monitor on top of the running game and is visible on stream at the same time, without being applied twice.
- **Everyone sees who did it.** An alert appears on stream, and a voice tells the streamer on the headphones.
- **Filters the streamer picks** stay on stream only. Their own monitor remains untouched.
- **If something fails,** viewers get their points back.

### Control without leaving the game
Each of these can be switched on and off separately:
- **Voice control:** “Computer, Pause” changes the scene, “Computer, nächster Song” skips the song. A command only counts if it is the whole sentence, so normal talk triggers nothing.
- **Captions:** speech is sent to Twitch as optional captions, the picture itself stays the same.
- **Chat in your ear:** a voice reads out questions and new viewers, on the headphones only.
- **Scene follows the game:** when a game starts, OBS switches from the desktop to the game, and back afterwards. If you switch to the desktop yourself, it stays there.

Speech recognition and announcements run on your own PC, without a cloud. No recordings are kept for this.

### Fewer mishaps
- **One click** starts Twitch and YouTube together. If YouTube fails, Twitch keeps running.
- **Start check and dress rehearsal** test logins, sources, sound and a short recording before the stream.
- **Against YouTube hiccups:** the program creates the broadcast before the first frame arrives. If YouTube still gets stuck, it reconnects by itself.
- **Watchdog:** if an overlay hangs during the stream, the program reloads it.
- **HDR lock:** HDR is switched off when the stream starts and back on afterwards, so colors look right on stream.
- **Panic button:** instant break scene, everything except music muted.
- **Privacy guard:** password managers, messengers, notifications and other sensitive windows stay visible on the monitor but are missing from every screen capture.
- **Chapter marks** for the YouTube description are created along the way.

![Start check with two notices and buttons to fix them](bilder/startcheck.jpg)

### Old phone as a control deck
A retired smartphone controls scenes, microphone, volume, clips and effects over USB, without leaving the game.

![Control deck with scenes and switches](bilder/pult.jpg)
![Picture and voice effects on the control deck](bilder/pult-effekte.jpg)

### Everything on one settings page
From the title to alerts, voices, filters and devices, sorted into five groups.

![Settings page with the menu on the left, text-to-speech section](bilder/einstellungen.jpg)

## How it works
A small program collects everything and turns it into web pages that only this PC can see. OBS shows them as browser sources.

```mermaid
flowchart LR
  T[Twitch] <--> P[Local server<br>Python, aiohttp]
  Y[YouTube] <--> P
  S[Spotify] <--> P
  G[Google voices] <--> P
  P <--> C[Chat window]
  P <--> E[Settings page]
  H[Phone control deck] <--> O
  H --> P
  P <--> O[OBS with custom plugins]
  O --> Z[Stream on Twitch and YouTube]
```

| Part | Technology |
|---|---|
| Server | Python 3, aiohttp, WebSockets, reachable only at `127.0.0.1` |
| Pages | HTML, CSS and JavaScript without a framework, fog as a WebGL2 shader |
| OBS plugins | C and C++: second stream output, picture and sound filters, Qt control panel |
| Control | obs-websocket |
| Speech | Parakeet and Silero via sherpa-onnx, Piper for announcements, all local on the CPU |
| Monitor | KWin effect in C++ for redeemed filters, KWin script for the privacy guard |
| System | Linux, KDE Plasma on Wayland |

That is about 10,000 lines of custom code plus more than 300 automated checks. The tests run against simulated services and an invisible second OBS, and never go live.

## What I learned
- **Browser docks in OBS** do not work on Wayland, so the control panel is a Qt plugin of its own.
- **Do not rely on feedback:** after hours, OBS pages sometimes stopped answering. The server now runs the alert timing itself.
- **Measure instead of guessing:** games looked far too bright in OBS. A simple test cube showed that a brightness curve was applied twice. A small filter now removes the extra one.
- **Less is more:** two finished demos, a monster hunt for the chat and a 3D room as a backdrop, were left out because they would have cluttered the picture.
- **YouTube deletes what you leave out:** changing only the title would otherwise wipe description and tags.

## Status
A private hobby project, created in late December 2026 and used in streams lasting several hours. Channel points and the automatic YouTube reconnect have been through their first real stream. Voice control, captions and the privacy guard are tested but not yet proven live, and so are the newest parts: the filter on the streamer's own monitor, the alert and announcement for redemptions, the YouTube broadcast created in advance, and the HDR lock.

Developed with the help of [Claude Code](https://claude.com/claude-code).

## Rights
Text and images on this page: all rights reserved. Twitch, YouTube, Spotify and OBS are trademarks of their owners, and this project is not affiliated with any of them. Font: Outfit (SIL Open Font License).
