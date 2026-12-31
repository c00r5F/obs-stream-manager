# Stream-Manager für OBS unter Linux

*[English version](README.en.md)*

Ein eigenes Streaming-System für Twitch und YouTube: ein gemeinsamer Chat, eigene Szenen und Alerts, Retro-Filter für Bild und Ton und ein altes Handy als Bedienpult. Es läuft auf dem eigenen PC.

**Live zu sehen:** [Twitch](https://www.twitch.tv/c00r5_) · [YouTube](https://www.youtube.com/@c00r5_)

> [!NOTE]
> Dies ist eine **Projektvorstellung**. Der Quellcode ist zurzeit nicht veröffentlicht. Alle Namen in den Bildern sind erfunden.

![Startszene mit Uhrzeit, Spiel und Live-Chat](bilder/szene-start.jpg)

## Warum
Am Anfang standen ein unübersichtliches OBS, zwei Chats in zwei Fenstern, grelle Overlays von fremden Diensten und ein YouTube-Stream, der extra gestartet werden musste. Daraus wurden vier Ziele:

1. **Alles an einem Ort:** ein Chat, eine Einstellungsseite
2. **Eigener Look:** dunkel und ruhig, ohne Werbung und fremde Logos
3. **Lokal:** fremde Dienste nur dort, wo es nicht anders geht
4. **Einfach bedienbar:** nichts im Code ändern müssen

## Was es kann

### Ein Chat für beide Plattformen
Twitch und YouTube in einem Fenster, mit Zuschauerzahlen, Ereignissen und Warnung bei stummem Mikro. Unbeantwortete Fragen bleiben oben stehen, und zu jedem Zuschauer lässt sich eine Notiz merken. Antworten, Löschen, Timeout und Bannen gehen direkt dort, ebenso Titel und Spiel.

![Chat-Fenster mit aufgeklapptem Feld für Titel und Spiel](bilder/titel.jpg)

### Szenen und Alerts
Der Chat, die Alerts, das laufende Lied und ein Avatar, der den Mund zum Mikrofon bewegt, sitzen unter dem Spiel. So verdecken sie nichts. Für Start, Pause und Ende gibt es eigene Szenen, am Schluss mit Rückblick und Dank.

![Spielszene mit Chat, Alert, Lied und Avatar im unteren Streifen](bilder/szene-spiel.jpg)
![Endszene mit Zahlen zum Stream](bilder/szene-ende.jpg)

### Retro-Filter für Bild und Ton
Sechs Looks, geschrieben als OBS-Plugin. Jeder hat einen passenden Klang, vom leiernden Band bis zum ratternden Projektor. Beim Start des Streams schaltet sich das Bild ein wie ein altes Gerät, beim Beenden geht es genauso aus. Für das Mikrofon gibt es sechs Stimmen, zum Beispiel Telefon, Funkgerät oder Lagerhallen-Durchsage.

![Die sechs Looks im Vergleich](bilder/filter.jpg)

### Zuschauer machen mit
| Befehl | Was passiert |
|---|---|
| `!tts Text` | Eine Stimme liest den Text im Stream vor |
| `!stimme weiblich` | Wechselt die eigene Stimme, jeder Zuschauer hat eine feste |
| `!sr Lied` | Songwunsch über Spotify, nur auf Twitch |
| `!skip` | Stimmt über das Überspringen ab |
| `!song` | Nennt das laufende Lied |

Mit **Kanalpunkten** schalten Zuschauer auf Twitch für kurze Zeit einen Bildfilter oder einen Stimmeffekt ein:
- **Der Filter trifft auch den Streamer.** Er liegt auf dem echten Hauptbildschirm über dem laufenden Spiel und ist zugleich im Stream zu sehen, ohne sich zu verdoppeln.
- **Jeder sieht, wer es war.** Im Stream erscheint ein Alert, und eine Stimme sagt es dem Streamer auf dem Kopfhörer.
- **Selbst gewählte Filter** bleiben dagegen nur im Stream. Der eigene Bildschirm bleibt frei.
- **Klappt etwas nicht,** gehen die Punkte zurück.

### Steuern, ohne das Spiel zu verlassen
Jede dieser Funktionen lässt sich einzeln ein- und ausschalten:
- **Sprachsteuerung:** „Computer, Pause“ wechselt die Szene, „Computer, nächster Song“ das Lied. Befehle gelten nur, wenn der ganze Satz einer ist, damit normales Reden nichts auslöst.
- **Untertitel:** Gesprochenes geht als zuschaltbare Untertitel an Twitch, im Bild ändert sich nichts.
- **Chat im Ohr:** Eine Stimme liest Fragen und neue Zuschauer vor, nur auf dem Kopfhörer.
- **Szene folgt dem Spiel:** Startet ein Spiel, wechselt OBS vom Desktop zum Spiel und danach zurück. Wer selbst zum Desktop wechselt, bleibt dort.

Spracherkennung und Ansagen laufen auf dem eigenen PC, ohne Cloud. Aufnahmen werden dafür nicht gespeichert.

### Weniger Pannen
- **Ein Klick** startet Twitch und YouTube zusammen. Fällt YouTube aus, läuft Twitch weiter.
- **Startcheck und Generalprobe** prüfen vor dem Stream Anmeldungen, Quellen, Ton und eine kurze Probeaufnahme.
- **Gegen Hänger bei YouTube:** Das Programm legt die Sendung an, bevor das erste Bild ankommt. Bleibt YouTube trotzdem hängen, verbindet es von selbst neu.
- **Aufsicht:** Hängt eine Einblendung während des Streams, lädt das Programm sie neu.
- **HDR-Sperre:** HDR geht beim Streamstart aus und danach wieder an, damit die Farben im Stream stimmen.
- **Panik-Knopf:** sofort Pause, alles außer Musik stumm.
- **Privatschutz:** Passwortmanager, Messenger, Benachrichtigungen und andere heikle Fenster bleiben auf dem Monitor sichtbar, fehlen aber in jeder Bildschirmaufnahme.
- **Kapitelmarken** für die YouTube-Beschreibung entstehen nebenbei.

![Startcheck mit zwei Hinweisen und Knöpfen zur Lösung](bilder/startcheck.jpg)

### Altes Handy als Bedienpult
Ein ausgemustertes Smartphone steuert per USB-Kabel Szenen, Mikrofon, Lautstärke, Clips und Effekte, ohne das Spiel zu verlassen.

![Bedienpult mit Szenen und Schaltern](bilder/pult.jpg)
![Auswahl der Bild- und Stimmeffekte auf dem Bedienpult](bilder/pult-effekte.jpg)

### Alles auf einer Seite einstellbar
Vom Titel über Alerts und Stimmen bis zu Filtern und Geräten, geordnet in fünf Gruppen.

![Einstellungsseite mit Menü links, Bereich Vorlesen](bilder/einstellungen.jpg)

## So funktioniert es
Ein kleines Programm sammelt alles ein und stellt daraus Webseiten bereit, die nur dieser PC sieht. OBS blendet sie als Browser-Quellen ein.

```mermaid
flowchart LR
  T[Twitch] <--> P[Lokaler Server<br>Python, aiohttp]
  Y[YouTube] <--> P
  S[Spotify] <--> P
  G[Google-Stimmen] <--> P
  P <--> C[Chat-Fenster]
  P <--> E[Einstellungsseite]
  H[Handy-Bedienpult] <--> O
  H --> P
  P <--> O[OBS mit eigenen Plugins]
  O --> Z[Stream auf Twitch und YouTube]
```

| Teil | Technik |
|---|---|
| Server | Python 3, aiohttp, WebSockets, nur unter `127.0.0.1` erreichbar |
| Seiten | HTML, CSS und JavaScript ohne Framework, Nebel als WebGL2-Shader |
| OBS-Plugins | C und C++: zweiter Stream-Ausgang, Bild- und Tonfilter, Bedienfeld in Qt |
| Steuerung | obs-websocket |
| Sprache | Parakeet und Silero über sherpa-onnx, Piper für die Ansagen, alles lokal auf dem Prozessor |
| Bildschirm | KWin-Effekt in C++ für die eingelösten Filter, KWin-Skript für den Privatschutz |
| System | Linux, KDE Plasma unter Wayland |

Das sind rund 10.000 Zeilen eigener Code und dazu über 300 automatische Prüfungen. Die Tests laufen gegen nachgebaute Dienste und ein unsichtbares zweites OBS, sie gehen nie live.

## Was ich dabei gelernt habe
- **Browser-Docks in OBS** gehen unter Wayland nicht. Deshalb ist das Bedienfeld ein eigenes Qt-Plugin.
- **Nicht auf Rückmeldungen verlassen:** Nach Stunden antworteten OBS-Seiten manchmal nicht mehr. Seitdem steuert der Server den Ablauf der Alerts selbst.
- **Messen statt raten:** Spiele kamen in OBS viel zu hell an. Ein einfacher Testwürfel zeigte, dass eine Helligkeitskurve doppelt angewendet wurde. Seitdem rechnet ein kleiner Filter sie wieder heraus.
- **Weniger ist mehr:** Zwei fertige Demos, eine Monsterjagd für den Chat und ein 3D-Zimmer als Kulisse, blieben draußen, weil sie das Bild überladen hätten.
- **YouTube löscht, was man nicht mitschickt:** Wer nur den Titel ändert, verliert sonst Beschreibung und Tags.

## Stand
Privates Hobbyprojekt, entstanden Ende Dezember 2026 und in mehrstündigen Streams benutzt. Kanalpunkte und das automatische Neuverbinden mit YouTube haben ihren ersten echten Stream hinter sich. Getestet, aber noch nicht gezielt live erprobt sind Sprachsteuerung, Untertitel und Privatschutz sowie die neuesten Teile: der Filter auf dem eigenen Bildschirm, Alert und Ansage beim Einlösen, die vorab angelegte YouTube-Sendung und die HDR-Sperre.

Entwickelt mit Unterstützung von [Claude Code](https://claude.com/claude-code).

## Rechte
Texte und Bilder dieser Seite: alle Rechte vorbehalten. Twitch, YouTube, Spotify und OBS sind Marken ihrer Inhaber, dieses Projekt gehört zu keinem davon. Schrift: Outfit (SIL Open Font License).
