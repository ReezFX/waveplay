<p align="center">
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/hero-de.webp" width="100%" alt="Waveplay. Musik, die man sehen kann. Der Player zeigt die Szene Orbit, ein schwarzes Loch in den Farben des Covers."></a>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp; <b>Deutsch</b>
</p>

Waveplay ist ein kostenloser Musikplayer für Windows und Linux. Er spielt deine Dateien ohne Konto und ohne Internet, auf Wunsch auch Spotify, und macht aus jedem Titel ein Bild, das auf die Musik hört.

<p align="center">
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/laden-windows.webp" width="31%" alt="Für Windows laden"></a>
  &nbsp;
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/laden-debian.webp" width="31%" alt="Für Debian und Ubuntu laden"></a>
  &nbsp;
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/laden-arch.webp" width="31%" alt="Für Arch Linux laden"></a>
</p>

> [!IMPORTANT]
> **1.0.0-rc1 ist eine Vorabversion und noch nicht stabil.** Es kann noch haken. [Fehler und Wünsche](https://github.com/ReezFX/waveplay/issues) sind willkommen.

## Vier Szenen, live berechnet

<p align="center">
  <img src="assets/scene-seide.webp" width="49%" alt="Seide: Lichtfäden bilden Wellen, die der Musik folgen">
  <img src="assets/scene-orbit.webp" width="49%" alt="Orbit: ein schwarzes Loch mit leuchtender Scheibe">
</p>
<p align="center">
  <img src="assets/scene-polar.webp" width="49%" alt="Polarlicht: Nordlichter über einem See mit Hütte">
  <img src="assets/scene-wave.webp" width="49%" alt="Wave: ein Wagen fährt nachts im Regen am Hafen entlang">
</p>

Das sind Aufnahmen aus der App. Waveplay zerlegt den Ton hundertmal in der Sekunde in Bass, Mitten, Höhen und Stimme. Jede Szene macht daraus etwas Eigenes.

| Szene | Was die Musik bewegt |
| --- | --- |
| **Seide** | Lichtfäden schwingen mit dem Titel. |
| **Orbit** | Ein schwarzes Loch biegt das Licht seiner leuchtenden Scheibe. |
| **Polarlicht** | Nordlichter ziehen über einen See und spiegeln sich darin. |
| **Wave** | Der Bass treibt einen Wagen durch die verregnete Nacht. |

Wer es lieber ruhig hat, schaltet mit *Ruhig* die Reaktion auf die Musik ab.

## Das Cover gibt die Farben vor

<img src="assets/farben.webp" width="100%" alt="Derselbe See in sechs Farbstimmungen, jeweils mit dem Cover, aus dem sie stammen">

Waveplay liest die Farben aus dem Cover des laufenden Titels und malt damit die ganze Szene. Der See oben ist sechsmal derselbe.

## Dein Wagen, dein Lack

<img src="assets/wagen.webp" width="100%" alt="Die sieben Wagen der Szene Wave in verschiedenen Farben">

In Wave stehen sieben Wagen bereit. Lack und Felgen nehmen jede Farbe an, von matt bis metallic. Regen, Scheinwerfer und Neonlicht werden live berechnet, auf Wunsch mit Raytracing, wenn die Grafikkarte es kann.

## Ein Player, der sich zurücknimmt

<img src="assets/fenster.webp" width="100%" alt="Mediathek im hellen Erscheinungsbild und der Player mit großem Cover">

- Spielt MP3, FLAC, AAC, ALAC, Ogg Vorbis, WAV und AIFF aus deinem Musikordner
- Helles und dunkles Erscheinungsbild, dunkles, durchscheinendes Glas
- Medientasten wirken auch im Hintergrund, <kbd>F1</kbd> zeigt alle Tastenkürzel
- Nach drei Sekunden ohne Mausbewegung bleibt nur die Szene
- Keine eigene Telemetrie, kein eigener Server, keine Werbung

## Installation

Alle Dateien liegen auf der [Seite mit den Releases](https://github.com/ReezFX/waveplay/releases). Die Prüfsummen stehen in `SHA256SUMS`.

### Windows

`Waveplay.exe` laden und starten, eine Installation braucht es nicht. Die Datei ist noch nicht signiert, deshalb kann Windows beim ersten Start nachfragen. Die Prüfsumme lässt sich vorher vergleichen:

```powershell
Get-FileHash .\Waveplay.exe -Algorithm SHA256
```

### Debian und Ubuntu

Ab Debian 12 und ab Ubuntu 22.04, 64 Bit:

```sh
sudo apt install ./waveplay_1.0.0-rc1_amd64.deb
```

### Arch Linux

```sh
sudo pacman -U ./waveplay-1.0.0rc1-1-x86_64.pkg.tar.zst
```

### macOS

Eine Fassung für den Mac ist geplant. Einen Termin gibt es noch nicht.

## Voraussetzungen

| | |
| --- | --- |
| **Grafik** | Eine Grafikkarte mit aktuellem Treiber. Entwickelt und gemessen wurde auf einer GeForce RTX 5070. Raytracing ist optional. |
| **Linux** | X11 oder Wayland, PipeWire oder PulseAudio. |
| **DLSS** | Experimentell, nur unter Windows auf RTX-Karten. Die Dateien von NVIDIA liegen nicht bei. |

## Spotify

Spotify ist freiwillig und braucht Premium. Spotify begrenzt kleine Projekte auf wenige freigeschaltete Konten je App. Ist deins nicht dabei, geht es mit einer eigenen App:

1. Im [Spotify-Dashboard](https://developer.spotify.com/dashboard) eine App anlegen.
2. `http://127.0.0.1:8899/callback` als Redirect-URI eintragen.
3. Die Client-ID der App in Waveplay eintragen.

Unter Windows läuft die Wiedergabe über die WebView2-Laufzeit von Microsoft. Unter Linux braucht sie Google Chrome oder Firefox. Unter Ubuntu bitte Chrome nehmen, Firefox als Snap wird nicht unterstützt.

## Bekannte Grenzen der Vorabversion

- Die Oberfläche gibt es nur auf Deutsch.
- Ogg Vorbis und AIFF sind noch wenig erprobt.
- Die Linux-Pakete wurden in frischen Containern unter X11 und Wayland installiert und gestartet, aber noch nicht auf vielen echten Rechnern.
- Kräftige Lichtpulse sind auf höchstens drei je Sekunde begrenzt. Eine medizinische Zusage ist das nicht. Wer auf Lichtreize empfindlich reagiert, sollte vorsichtig sein.

## Mitwirkende

Wagen, Räder, Straßenbeläge und der Nachthimmel stammen von anderen Urhebern, darunter thelightning, ANDREO12, Lionsharp Studios, JK3Dstudio, Martin Trafas, Lexyc16, temich und Poly Haven. Namen, Links, Lizenzen und Änderungen stehen in [CREDITS.md](CREDITS.md). Die Lizenztexte der Rust-Bibliotheken liegen jedem Release bei.

## Lizenz

Waveplay ist kostenlos. Der Quellcode ist nicht öffentlich, dieses Repository enthält nur die Releases und diese Seite. Zwei der Wagenmodelle sind nur für nicht kommerzielle Nutzung lizenziert, bitte nutze und verbreite Waveplay deshalb nicht kommerziell.

Waveplay ist ein unabhängiges Projekt und steht in keiner Verbindung zu Spotify, NVIDIA, Microsoft oder den gezeigten Automarken. Alle Namen gehören ihren Inhabern.
