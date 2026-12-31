# Stream-Manager für OBS unter Linux

> [!IMPORTANT]
> **Transparenz: Der Code dieses Projekts ist zu 100 % von einer KI geschrieben, von Claude (Anthropic) in [Claude Code](https://claude.com/claude-code).** Das gilt für Server, Webseiten, OBS-Plugins, KWin-Effekt, Handy-App und Tests, ebenso für die Texte dieser Seite. Von mir kommen Ideen, Entscheidungen, Geschmack und das Ausprobieren in echten Streams. OBS, Bibliotheken und Sprachmodelle stammen von ihren jeweiligen Entwicklern.

*[English version](README.en.md)*

Ein eigenes Streaming-System für Twitch und YouTube: ein gemeinsamer Chat, eigene Szenen und Alerts, Retro-Filter für Bild und Ton, Sprachsteuerung und ein altes Huawei P40 Pro als Bedienpult. Es läuft auf dem eigenen PC.

**Live zu sehen:** [Twitch](https://www.twitch.tv/c00r5_) · [YouTube](https://www.youtube.com/@c00r5_)

> [!NOTE]
> Dies ist eine **Projektvorstellung**. Der Quellcode ist zurzeit nicht veröffentlicht. Alle Namen in den Bildern sind erfunden.

![Startszene mit Uhrzeit, Spiel und Live-Chat](bilder/szene-start.jpg)

## Inhalt
- [Warum](#warum)
- [So funktioniert es](#so-funktioniert-es)
- [Alle Funktionen](#alle-funktionen): [Chat](#chat-fenster) · [Titel und Spiel](#titel-und-spiel) · [Szenen](#szenen) · [Alerts](#alerts) · [Avatar und Eingaben](#avatar-webcam-und-eingaben) · [Filter](#retro-filter) · [Vorlesen](#vorlesestimme) · [Songwünsche](#songwünsche) · [Kanalpunkte](#kanalpunkte) · [Sprache](#sprachsteuerung-untertitel-chat-im-ohr) · [YouTube](#youtube-zusammen-mit-twitch) · [Sicherheit](#pannenschutz) · [Privatsphäre](#privatsphäre) · [Kapitel und Clips](#kapitelmarken-und-clips) · [Bedienfeld](#bedienfeld-in-obs) · [Einstellungen](#einstellungsseite) · [Wartung](#wartung)
- [Huawei P40 Pro als Bedienpult](#huawei-p40-pro-als-bedienpult)
- [Technik und Tests](#technik-und-tests)
- [Stand](#stand)

## Warum
Am Anfang standen ein unübersichtliches OBS, zwei Chats in zwei Fenstern, grelle Overlays von fremden Diensten und ein YouTube-Stream, der extra gestartet werden musste. Daraus wurden vier Ziele:

1. **Alles an einem Ort:** ein Chat, eine Einstellungsseite
2. **Eigener Look:** dunkel und ruhig, ohne Werbung und fremde Logos
3. **Lokal:** fremde Dienste nur dort, wo es nicht anders geht
4. **Einfach bedienbar:** nichts im Code ändern müssen

## So funktioniert es
Ein kleines Programm sammelt alles ein und stellt daraus Webseiten bereit, die nur dieser PC sieht. OBS blendet sie als Browser-Quellen ein.

```mermaid
flowchart LR
  T[Twitch] <--> P[Lokaler Server<br>Python, aiohttp]
  Y[YouTube] <--> P
  S[Spotify] <--> P
  G[Google-Stimmen] <--> P
  M[Spracherkennung<br>lokal] <--> P
  P <--> C[Chat-Fenster]
  P <--> E[Einstellungsseite]
  P <--> O[OBS mit eigenen Plugins]
  P --> K[KWin: Filter und Privatschutz<br>auf dem Monitor]
  H[Huawei P40 Pro] <-->|USB| U[Pult-Server]
  U <--> O
  U <--> P
  O --> Z[Stream auf Twitch und YouTube]
```

**Vom Öffnen bis zum Ende eines Streams:**
1. **OBS geht auf.** Ein Skript in OBS startet den Server, das Chat-Fenster öffnet sich, und das Handy wechselt auf seine OBS-Seite.
2. **Der Startcheck** prüft Anmeldungen, Schlüssel und Plugins. Die Generalprobe macht auf Wunsch eine kurze Probeaufnahme.
3. **Ein Klick auf „Stream starten“.** HDR geht aus, die YouTube-Sendung wird angelegt, das Bild schaltet sich ein wie ein altes Gerät. Twitch und YouTube starten zusammen.
4. **Während des Streams** laufen Chat, Alerts, Kanalpunkte und Songwünsche zusammen. Eine Aufsicht sieht alle 5 Sekunden nach, ob etwas hängt.
5. **Beenden.** Bild und Musik gehen aus wie bei einem alten Gerät, beide Streams enden, HDR kommt zurück. Mit OBS schließt sich auch der Server.

## Alle Funktionen

### Chat-Fenster
- **Twitch und YouTube in einem Fenster,** mit Emotes von 7TV und BTTV, Zuschauerzahlen und Stream-Dauer
- **Schreiben** an beide Plattformen oder nur an eine
- **Moderieren:** Antworten (Twitch), Löschen, Timeout von 1 Minute bis 24 Stunden, Bannen, dazu 20 Sekunden lang „Rückgängig“
- **Offene Fragen** bleiben oben stehen, bis sie beantwortet oder abgehakt sind
- **Zuschauer-Gedächtnis:** seit wann und in wie vielen Streams jemand da war, dazu eigene Notizen
- **„Neu hier“** markiert Leute, die zum ersten Mal auf Twitch schreiben
- **Ereignisliste** mit Followern, Subs, Bits und Raids. Jeder Alert lässt sich wiederholen oder von Hand auslösen.
- **Warnung bei stummem Mikrofon,** wenn man redet und niemand etwas hört
- Bots ausblenden, Hinweiston, Schriftgröße, Demo mit Beispielnachrichten

![Chat-Fenster mit aufgeklapptem Feld für Titel und Spiel](bilder/titel.jpg)

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- **Lesen geht ohne Anmeldung:** Den Twitch-Chat liest der Server über den offiziellen Chat-Server anonym mit. Bei YouTube nutzt er die inoffizielle Schnittstelle der Webseite und sucht alle 30 Sekunden nach einem laufenden Stream.
- **Eine Anmeldung** braucht es nur zum Schreiben, Moderieren und Ändern des Titels.
- **Stumm-Warnung:** OBS meldet den Pegel des Mikrofons auch vor der Stummschaltung. Daran erkennt das Programm, dass jemand ins Leere spricht.
- **Notizen und Besuche** liegen nur auf dem PC. Einmalige Besucher ohne Notiz werden nach 180 Tagen vergessen.
</details>

### Titel und Spiel
- Titel für beide Plattformen gemeinsam oder getrennt, Spiel für Twitch mit Suche und den zuletzt gewählten
- **Kategorie von selbst:** Startet ein Steam-Spiel, wird die Twitch-Kategorie gesetzt. Auf Wunsch kommt stattdessen nur ein Vorschlag, samt letztem Titel für dieses Spiel.
- **YouTube-Titel vormerken:** Er wird beim Livegehen gesetzt.

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Alle 5 Sekunden sieht das Programm nach, ob Steam ein Spiel gestartet hat, und holt den Namen aus den Steam-Dateien. Gesetzt wird nur eine Kategorie mit genau gleichem Namen. Sonst fragt es einmal nach und merkt sich die Antwort.
- YouTube löscht bei einer Titeländerung alles, was man nicht mitschickt. Deshalb liest das Programm Beschreibung und Tags vorher aus und schickt sie wieder mit.
</details>

### Szenen
- **Fünf Szenen:** Start, Spiel, Desktop, Pause und Ende
- **Untere Leiste statt Overlay:** Chat, Alerts, Lied, Eingaben und Avatar sitzen unter dem Spiel und verdecken nichts. Wird etwas ausgeblendet, rückt der Rest nach.
- **Start, Pause und Ende** mit Uhrzeit, Chat, eigenen Texten, wechselnder Infozeile und bewegten oder eigenen Hintergründen
- **Rückblick am Ende:** Dauer, Nachrichten, Zuschauer, Follower, Subs und Dank
- **Lied-Anzeige** aus dem laufenden Musikprogramm
- **Szene folgt dem Spiel:** Startet ein Spiel, wechselt OBS vom Desktop zum Spiel und danach zurück. Wer selbst zum Desktop wechselt, bleibt dort.
- **Farben und Nebel** frei wählbar

![Spielszene mit Chat, Alert, Lied und Avatar im unteren Streifen](bilder/szene-spiel.jpg)
![Endszene mit Zahlen zum Stream](bilder/szene-ende.jpg)

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Der Nebel ist ein Shader, also ein kleines Programm auf der Grafikkarte, und kein Video.
- Beim Nachrücken verschiebt der Server die Quellen in OBS in 27 kleinen Schritten, das dauert knapp eine halbe Sekunde.
- Ob ein Spiel läuft, erkennt das Programm daran, dass es sein Bild an OBS liefert. Das klappt deshalb auch ohne Steam. Start, Pause und Ende verlässt es nie von selbst.
- **Richtige Helligkeit:** Spiele kamen in OBS viel zu hell an, weil eine Helligkeitskurve doppelt angewendet wurde. Ein eigener Filter rechnet sie heraus. Die gemessene Abweichung sank von 52 auf unter 1 von 255 Stufen.
</details>

### Alerts
- **Für** Follower, Subs, verschenkte Subs, Bits, Super Chats, Mitglieder, Raids und eingelöste Kanalpunkte
- **Eigene Videos, GIFs und Sounds** hochladen, mit Ausschnitt, Größe, Position und Lautstärke
- **Alle Texte änderbar,** ebenso die Schilder für Mods, VIPs und Bots
- **Letzter Follower, Sub und Gönner** stehen dort, wo sonst die Alerts erscheinen

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Der Server führt die Warteschlange und bestimmt Anfang und Ende jedes Alerts. Auf Rückmeldungen der Seiten in OBS verlässt er sich nicht, weil sie nach Stunden manchmal ausblieben.
- Neue Follower fragt er alle 15 Sekunden bei Twitch ab, ein fremder Bot ist dafür nicht nötig.
- Hochgeladene Clips werden gekürzt und auf gleiche Lautstärke gebracht.
</details>

### Avatar, Webcam und Eingaben
- **Webcam, Avatar oder nichts,** umschaltbar im laufenden Stream
- **Avatar** aus vier eigenen Bildern: Er blinzelt, wippt und bewegt den Mund zum Mikrofon.
- **Eingabe-Anzeige** für Controller oder Tastatur und Maus, auf Wunsch automatisch

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Der Mund folgt dem Mikrofonpegel aus OBS, die Schwelle ist einstellbar.
- Von der Tastatur werden nur wenige Spieltasten weitergegeben. Jede andere Taste blendet die Anzeige kurz aus, damit nichts Getipptes im Stream landet.
</details>

### Retro-Filter
| Look | Bild | Klang |
|---|---|---|
| VHS-Kassette | unscharf, verrutschte Farben, Störband | Rauschen, Brummen, leiernde Musik |
| Röhrenfernseher | gewölbt, Zeilen, Farbpunkte | kleiner Lautsprecher im Holzkasten |
| Super-8-Film | Sepia, Kratzer, Staub, wackelt | ratternder Projektor, Knistern |
| Überwachungskamera | grünlich, körnig | Gegensprechanlage |
| Handheld 1989 | vier Grüntöne, grobe Pixel | 8-Bit-Stufen, winziger Lautsprecher |
| Film noir | schwarzweiß, harte Schatten | alter Kinoton mit Knacken |

- **Getrennt wählbar** für Start, Pause und Ende und für Spiel und Desktop, jeweils mit Stärke
- **Weitere Klänge:** Schallplatte, Bahnsteig-Durchsage und Ansageband
- **Umschalten und Ausschalten** wie beim echten Gerät: Der Röhrenfernseher fällt zur Linie zusammen, der Super-8-Film brennt durch, bei Film noir schließt sich die Blende.
- **Sechs Stimmen fürs Mikrofon:** Lagerhalle, altes Telefon, Funkgerät, Megafon, Radio der Vierziger, leere Halle. Sie sind nur in Stream und Aufnahme zu hören.

![Die sechs Looks im Vergleich](bilder/filter.jpg)

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Ein eigenes OBS-Plugin berechnet das Bild als Shader und den Ton in C. Gemessen kostet das höchstens etwa 1 ms pro Bild.
- Der Klick auf „Stream beenden“ wird abgefangen: Erst läuft der Effekt, dann endet der Stream. Ein zweiter Klick beendet sofort, und ohne Antwort des Servers endet der Stream trotzdem.
- Bleibt das Bild aus irgendeinem Grund schwarz, kommt es nach spätestens 30 Sekunden zurück.
- Der Mikrofon-Effekt ist nach jedem OBS-Start aus, damit niemand versehentlich als Durchsage spricht.
</details>

### Vorlesestimme
| Befehl | Was passiert |
|---|---|
| `!tts Text` | Eine Stimme liest den Text im Stream vor |
| `!ttsname Name` | So nennt einen die Stimme |
| `!stimme` | Zeigt die eigene Stimme, `!stimme liste` alle |
| `!stimme weiblich`, `männlich`, `zufall`, *Name*, `standard` | Wechselt die eigene Stimme |

- Jeder Zuschauer hat eine feste Stimme. Auf Wunsch liest sie auch Nachrichten bei Subs und Bits vor.
- **Einstellbar:** wer darf, Länge, Tempo, Lautstärke, Wartezeit und Plätze pro Person
- **Schutz:** gesperrte Wörter, auch in Schreibweisen wie `w0rt` oder `w o r t`. Links werden nicht gelesen.

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Die Stimmen kommen von Google. Der Server zählt die Zeichen mit und verstummt vor der eingestellten Monatsgrenze, damit nichts kostet.
- Wird eine Nachricht gelöscht oder jemand gebannt, bricht das Vorlesen sofort ab.
</details>

### Songwünsche
| Befehl | Was passiert |
|---|---|
| `!sr Lied` | Wünscht ein Lied über Spotify, als Link oder Titel |
| `!skip` | Stimmt über das Überspringen ab |
| `!song` | Nennt das laufende Lied |

- **Einstellbar:** wer darf, Länge, Wünsche pro Person, nötige Stimmen, explizite Lieder, gesperrte Künstler und Titel
- **Warteliste** im Chat-Fenster mit Entfernen und Weiter

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Spotify kann Lieder nicht wieder aus der Warteschlange nehmen. Deshalb liegt dort immer nur ein Wunsch, der Rest wartet im eigenen Programm.
- Wünsche von YouTube werden normalerweise ignoriert, weil die Musik dort nicht zu hören ist.
</details>

### Kanalpunkte
- **Sechs Bildfilter und sechs Stimmeffekte** auf Zeit, dazu „Erster!“, Songwunsch und Vorlesen. Jede Belohnung lässt sich einzeln abschalten, mit eigenem Namen, Preis, Text, Dauer und Abklingzeit.
- **Der Filter trifft auch den Streamer.** Er liegt auf dem echten Hauptbildschirm über dem laufenden Spiel und ist zugleich im Stream zu sehen, ohne sich zu verdoppeln.
- **Selbst gewählte Filter** bleiben dagegen nur im Stream. Der eigene Bildschirm bleibt frei.
- **Der Ton passt zum Bild:** Solange ein Bildfilter läuft, klingen auch Spiel, Musik und Alerts danach. Mikrofon und Discord bleiben normal, damit man sich weiter versteht.
- **Stimmeffekte gelten für alle, die sprechen:** für das Mikrofon und für die Freunde in Discord. Zu hören sind sie nur im Stream und in Aufnahmen.
- **Jeder sieht und hört, wer es war:** Eine große Karte mit eigenem Piktogramm erscheint in der Bildmitte, und eine Stimme sagt es im Stream an.
- **Demo ohne Stream** und ein Stopp-Knopf

![Karte beim Einlösen, daneben die Piktogramme der Belohnungen](bilder/kanalpunkte.jpg)

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Das Programm legt die Belohnungen bei Twitch selbst an und zeigt sie nur im Stream und nur, wenn sie gerade funktionieren.
- Einlösungen kommen über eine ausgehende Verbindung zu Twitch, am PC muss dafür nichts nach außen offen sein.
- Klappt etwas nicht, gehen die Punkte zurück. Nach einem Verbindungsabbruch holt das Programm Einlösungen bis 2 Minuten nach, ältere gibt es zurück.
- Den Bildschirm verändert ein eigener Effekt im Fenstermanager KWin. Er nutzt denselben Shader wie OBS und hat eine eigene Uhr, endet also auch, wenn der Server abstürzt.
- Die Ansage entsteht auf dem eigenen PC, ohne Cloud. Sie gehört fest zur Karte, so passen beide auch dann zusammen, wenn mehrere Einlösungen warten. Wer mit `!ttsname` einen Namen gewählt hat, wird so genannt.
- Kommen sehr viele Einlösungen, spricht die Stimme höchstens sechsmal pro Minute. Die Karten erscheinen trotzdem alle.
- Stürzt das Programm mitten in einem Effekt ab, räumt es beim nächsten Verbinden mit OBS hängen gebliebene Klänge auf.
- War schon ein selbst gewählter Filter an, ersetzt der eingelöste ihn für die Dauer. Filmt OBS gerade den Monitor, lässt es seinen eigenen Filter weg, sonst läge er doppelt darüber.
</details>

### Sprachsteuerung, Untertitel, Chat im Ohr
Drei Funktionen mit je einem eigenen Schalter, anfangs alle aus:
- **Regie per Stimme,** jeweils mit „Computer“ davor. Eine Probestufe zeigt nur an, was sie verstanden hat.
  - Szenen: „Pause“, „zeig das Spiel“ und die übrigen Szenen
  - Musik: „nächster Song“, „welcher Song läuft“, „Musik aus“, „Musik an“
  - Mikrofon: „Mikro aus“, „Mikro an“
  - Chat: „Fragen“ liest eine offene Frage vor, „erledigt“ hakt sie ab
  - Stream: „wie viele Zuschauer“, „wie lange bin ich live“, „Moment merken“
  - Notfall: „Filter aus“, „Panik“
- **Untertitel:** Gesprochenes geht als zuschaltbare Untertitel an Twitch, im Bild ändert sich nichts.
- **Chat im Ohr:** Eine Stimme liest Fragen und neue Zuschauer vor, nur auf dem Kopfhörer und höchstens viermal pro Minute.

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Spracherkennung und Ansagen laufen auf dem Prozessor des eigenen PCs, ohne Cloud. Ein Befehl braucht rund 75 ms. Es wird nichts gespeichert.
- **Kein Auslösen im Gespräch:** „Computer“ muss nach einer Pause am Satzanfang stehen, und der ganze Satz muss der Befehl sein.
- Panik aufheben und Stream beenden gehen absichtlich nicht per Stimme.
- Vor jeder privaten Ansage prüft das Programm, ob OBS diese Tonausgabe aufnimmt. Wenn ja, bleibt es stumm.
- Sind Regie und Untertitel aus, wird das Mikrofon dafür gar nicht ausgewertet.
</details>

### YouTube zusammen mit Twitch
- **Ein Klick** startet und beendet beide. Fällt YouTube aus, läuft Twitch weiter.
- **Eigene Qualität für YouTube:** Auflösung, Encoder (AV1, HEVC, H.264) und Datenrate
- **Einzeln neu starten:** jede Plattform für sich, ohne die andere zu unterbrechen

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Ein eigenes OBS-Plugin sendet den zweiten Stream und verbindet nach Abrissen neu.
- **Warum YouTube manchmal hing:** Sehr wahrscheinlich legte YouTube die Sendung erst an, als das Bild schon lief, und startete sie dann nicht mehr.
- **Vorbeugen:** Das Programm legt die Sendung jetzt an, bevor das erste Bild ankommt. Das Plugin wartet darauf höchstens 12 Sekunden.
- **Reparieren:** Hängt YouTube trotzdem, trennt das Programm nur YouTube für knapp eine Minute und verbindet neu, bis zu viermal mit längeren Pausen. Eine laufende Sendung trennt es nie.
</details>

### Pannenschutz
- **Startcheck:** meldet abgelaufene Anmeldungen, fehlende Schlüssel und nicht geladene Plugins, jeweils mit Lösung
- **Generalprobe:** prüft Konten, Sendeserver, Szenen, Speicherplatz und Titel und macht eine Probeaufnahme von 8 Sekunden. Sie geht nie live.
- **Aufsicht:** lädt hängende Einblendungen neu und meldet eine schwache Leitung oder einen überlasteten PC
- **Panik-Knopf:** in etwa 0,2 Sekunden auf Pause, alles außer Musik stumm. Beim Aufheben kommt der Ton genau so zurück, wie er war.
- **HDR-Sperre:** HDR geht beim Streamstart aus und danach wieder an, damit die Farben im Stream stimmen.

![Startcheck mit zwei Hinweisen und Knöpfen zur Lösung](bilder/startcheck.jpg)

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Die Aufsicht behebt nur, was dabei nichts kaputtmachen kann. Alles andere meldet sie mit einer Anleitung.
- Die Probeaufnahme wird wirklich ausgewertet: Bild nicht schwarz, Ton vorhanden, Mikrofon weder zu leise noch übersteuert, keine verlorenen Bilder.
- Panik schneidet hart um, denn beim Überblenden wäre der Bildschirm noch kurz zu sehen. Der Zustand übersteht auch einen Neustart.
- Mitten im Stream schaltet die HDR-Sperre nicht um, weil das Bild kurz schwarz werden kann. Dann kommt nur ein Hinweis.
- Stürzt der Server ab, startet er nach 2 Sekunden neu.
</details>

### Privatsphäre
- **Privatschutz:** Passwortmanager, Messenger, Mail, Bezahlseiten und Benachrichtigungen bleiben auf dem Monitor sichtbar, fehlen aber in der Bildschirmaufnahme.
- **Nur lokal erreichbar:** Server und Einstellungsseite sind von außen nicht zu sehen.
- **Zugangsdaten** liegen in einer Datei, die nur der eigene Benutzer lesen kann, und werden nach dem Speichern nie wieder angezeigt.

<details>
<summary><b>Was im Hintergrund passiert</b></summary>

- Ein Skript im Fenstermanager nimmt die Fenster aus jeder Aufnahme heraus, solange OBS offen ist. Welche das sind, steht in einer Liste, die man ändern kann.
- Beim Browser verschwindet das ganze Fenster, solange ein passender Tab vorne ist.
</details>

### Kapitelmarken und Clips
- **Kapitelmarken** für die YouTube-Beschreibung entstehen nebenbei aus Spielwechseln, Raids und eigenen Momenten. Danach nur noch anpassen und kopieren.
- **Moment merken** setzt die Marke 20 Sekunden vor dem Klick, denn man drückt immer zu spät.
- **Clip speichern** sichert die letzten Sekunden aus OBS.

### Bedienfeld in OBS
Ein eigenes Dock direkt in OBS: Webcam oder Avatar, Eingaben, Filter mit Stärke, Mikrofon-Effekt, Panik, Clip, Moment, Generalprobe, Vorlesen, Songwünsche, Discord-Ton, letzter Alert, nächstes Lied und Stream beenden. Punkte zeigen, ob Twitch, YouTube und Mikrofon laufen.

### Einstellungsseite
Zwanzig Bereiche in fünf Gruppen: Grundlagen, Hilfe beim Streamen, Mitmachen im Chat, Alerts, Bild und Klang. Fast alles gilt sofort. Mikrofon, Webcam, Szenen und Musikprogramm wählt man aus Listen.

![Einstellungsseite mit Menü links, Bereich Vorlesen](bilder/einstellungen.jpg)

### Wartung
- **Plugins bauen sich neu:** Nach einem Update von OBS, Qt oder KWin übersetzt das Programm die eigenen Erweiterungen von selbst. Die OBS-Plugins baut es nur ein, wenn sich alle bauen und laden lassen, sonst bleiben die alten.
- **Tägliche Sicherung** des ganzen Setups. Jedes Archiv wird danach gelesen und geprüft, die letzten 14 bleiben.
- **Wiederherstellen** mit einem Befehl, auch unter anderem Benutzernamen

## Huawei P40 Pro als Bedienpult
Ein ausgemustertes P40 Pro steht fest neben dem PC und ist nur per USB-Kabel verbunden, ohne Konten und ohne Cloud. Es steuert den Stream und den PC, ohne dass man das Spiel verlässt.

![Bedienpult mit Szenen und Schaltern](bilder/pult.jpg)

### Was es kann
| Seite | Inhalt |
|---|---|
| **System** | HDR, Temperatur, Last und Verbrauch der Grafikkarte, Prozessor, Speicher, Minecraft-Server, Neustart in Windows |
| **OBS** | fünf Szenen, Discord im Stream, Lautstärke, Effekte, Cliplänge, Moment, Panik, Avatar oder Webcam. Ist OBS zu, lässt es sich hier starten |
| **Spiele** | die acht zuletzt gespielten Steam-Spiele, direkt startbar |
| **Aussehen** | 15 Farbpaletten für den ganzen Desktop und eine Tagesfarbe |

- **Immer sichtbar:** Uhr, OBS-Status, Temperaturen, „Mikro überall“, „Mikro in OBS“ und „Clip“
- **Lautstärke:** Regler für Mikrofon, Spiel, Discord, Browser und Musik im Stream. Nur Ziehen ändert etwas, ein Tippen nicht.
- **Effekte:** sechs Stimmen und sechs Bildfilter mit einem Tipp. Ist die eigene Stimme verstellt, warnt auf jeder Seite ein heller Balken. Ein Tipp darauf schaltet den Effekt aus.
- **Clips auch ohne Stream:** Ohne OBS nimmt ein sparsamer Recorder auf, auch in HDR und nur mit dem Ton des Spiels. Die Länge reicht von 20 Sekunden bis 5 Minuten.
- **Momente:** Zeitstempel für den späteren Schnitt, im Stream zugleich als Kapitelmarke
- **Seite folgt OBS:** Geht OBS auf, erscheint die OBS-Seite. Geht es zu, kommt die Systemseite zurück.
- **Quer und hochkant.** Quer passt alles ohne Scrollen auf den Bildschirm. Nach 2 Minuten dunkelt das Handy ab, nach 10 fast ganz.

**Effekte,** hier mit verstellter Stimme und dem Warnbalken oben:
![Auswahl der Bild- und Stimmeffekte auf dem Bedienpult](bilder/pult-effekte.jpg)

**Lautstärke im Stream:**
![Fünf Regler für Mikrofon, Spiel, Discord, Browser und Spotify](bilder/pult-lautstaerke.jpg)

**System,** HDR und Windows sind während des Streams gesperrt:
![Temperaturen, Speicher und Minecraft-Server auf dem Bedienpult](bilder/pult-system.jpg)

**Aussehen:** Die gewählte Farbe gilt für den Desktop und das Pult.
![Fünfzehn Farbpaletten und die Tagesfarbe](bilder/pult-aussehen.jpg)

### Wie es funktioniert
```mermaid
flowchart LR
  A[Eigene Android-App<br>Vollbild] <-->|USB-Kabel, WebSocket| U[Pult-Server<br>Python auf dem PC]
  U <--> O[OBS<br>Szenen, Ton, Clips]
  U <--> P[Stream-Manager<br>Effekte, Panik, Momente]
  U --> R[Recorder<br>Clips ohne OBS]
  U --> D[Desktop<br>HDR, Farben, Spiele]
```

- **Verbindung:** Das Android-Werkzeug `adb` leitet eine Adresse des Handys durch das USB-Kabel zum PC. Die mittlere Antwortzeit liegt bei 3,5 ms, WLAN ist nicht nötig.
- **App:** Rund 60 Zeilen Java, die nur die Seite des PCs im Vollbild zeigen. Alle anderen Adressen sind gesperrt. Reißt die Verbindung ab, versucht sie es alle 2 Sekunden neu.
- **Anstecken genügt:** Der Server startet mit dem Desktop, richtet die Verbindung ein und öffnet die App. Beendet sich der Server, geht der Handy-Bildschirm aus.
- **Echter Zustand statt Vermutung:** Das Pult zeigt, was OBS und der Stream-Manager melden, und prüft nach dem Umschalten, ob es geklappt hat. Kommt ein Tipp nicht durch, steht da „Nicht angekommen“.

### Was im Hintergrund passiert
- **Nur feste Aktionen:** Das Handy kann keine beliebigen Befehle schicken. Jede Auswahl wird gegen eine Liste geprüft, fremde Webseiten werden abgewiesen.
- **Schutz vor Versehen:** HDR, Programme, Spiele und Windows brauchen einen langen Druck. Bei laufendem Stream oder laufender Aufnahme sind HDR und der Neustart in Windows gesperrt.
- **Clips wechseln die Quelle selbst:** Ist OBS zum Streamen offen, kommt der Clip aus OBS mit dem ganzen Stream-Ton, sonst vom Recorder. Geht OBS währenddessen auf, übernimmt es binnen etwa 10 Sekunden.
- **„Clip gespeichert“** erscheint erst, wenn die Datei wirklich fertig ist.
- **Falscher Tonkanal:** Landet der Ton eines Spiels nicht im Spielkanal, fragt das Pult nach und ordnet ihn dauerhaft zu.
- **Ohne Handy:** Der Recorder stoppt nach 10 Minuten von selbst.
- **Panik mit Rückfallebene:** Antwortet der Stream-Manager nicht, schaltet das Pult selbst auf Pause und das Mikrofon stumm.

### Der Weg dorthin
1. **Ausgemistet:** 32 vorinstallierte Apps entfernt, ohne Root und mit der Möglichkeit, sie zurückzuholen.
2. **Kein anderes System:** Huawei gibt die Codes zum Entsperren nicht mehr heraus, also blieb das originale Android.
3. **Eigene App statt Browser:** Der mitgelieferte Browser verlangte die Zustimmung zur Datensammlung.
4. **Alte Technik:** Die eingebaute Web-Anzeige entspricht Chromium 88. Neuere CSS-Funktionen fehlen, die Oberfläche kommt ohne sie aus.
5. **Verlorener erster Tipp:** Nach jedem Neustart verpuffte der erste Knopfdruck. Schuld war die Komprimierung der Verbindung, ohne sie klappt es.
6. **Bewusst weggelassen:** Chat, Zuschauerzahl, Musiktasten, Bildschirmsperre und das Handy als Webcam

## Technik und Tests
| Teil | Technik |
|---|---|
| Server | Python 3, aiohttp, WebSockets, nur unter `127.0.0.1` erreichbar |
| Seiten | HTML, CSS und JavaScript ohne Framework, Nebel als WebGL2-Shader |
| OBS-Plugins | C und C++: zweiter Stream-Ausgang, Bild- und Tonfilter, Bedienfeld in Qt |
| Steuerung | obs-websocket, dazu ein Lua-Skript für Start und Überblendungen |
| Sprache | Parakeet und Silero über sherpa-onnx, Piper für die Ansagen, alles lokal auf dem Prozessor |
| Bildschirm | KWin-Effekt in C++ für die eingelösten Filter, KWin-Skript für den Privatschutz |
| Bedienpult | Python-Server, HTML-Oberfläche, Android-App in Java, `adb` über USB |
| System | Linux, KDE Plasma unter Wayland |

Das sind rund 10.000 Zeilen Code, das Bedienpult eingerechnet, und dazu über 300 automatische Prüfungen. Die Tests laufen gegen nachgebaute Dienste und ein unsichtbares zweites OBS, sie gehen nie live.

## Was dabei herauskam
- **Browser-Docks in OBS** gehen unter Wayland nicht. Deshalb ist das Bedienfeld ein eigenes Qt-Plugin.
- **Nicht auf Rückmeldungen verlassen:** Nach Stunden antworteten OBS-Seiten manchmal nicht mehr. Seitdem steuert der Server den Ablauf der Alerts selbst.
- **Messen statt raten:** Erst ein einfacher Testwürfel zeigte, warum Spiele in OBS zu hell waren.
- **Weniger ist mehr:** Zwei fertige Demos, eine Monsterjagd für den Chat und ein 3D-Zimmer als Kulisse, blieben draußen, weil sie das Bild überladen hätten.

## Stand
Privates Hobbyprojekt, entstanden Ende Dezember 2026 und in mehrstündigen Streams benutzt.

- **Im echten Stream benutzt:** Chat, Szenen, YouTube zusammen mit Twitch, Kanalpunkte und das automatische Neuverbinden mit YouTube
- **Getestet, aber noch nicht gezielt live erprobt:** Sprachsteuerung, Untertitel, Privatschutz, der eingelöste Filter auf dem eigenen Bildschirm, Karte, Ansage und Tonfilter beim Einlösen, die vorab angelegte YouTube-Sendung und die HDR-Sperre
- **Bedienpult:** Szenen, Ton, Clips, Effekte und Panik sind am echten OBS geprüft. Der Moment-Knopf im echten Stream und der Neustart in Windows stehen noch aus.

## Rechte
Texte und Bilder dieser Seite: alle Rechte vorbehalten. Twitch, YouTube, Spotify, OBS und Huawei sind Marken ihrer Inhaber, dieses Projekt gehört zu keinem davon. Schrift: Outfit (SIL Open Font License).
