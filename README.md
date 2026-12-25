<p align="center">
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/hero-en.webp" width="100%" alt="Waveplay. Music you can see. The player shows the Orbit scene, a black hole in the colours of the cover."></a>
</p>

<p align="center">
  <b>English</b> &nbsp;·&nbsp; <a href="README.de.md">Deutsch</a>
</p>

Waveplay is a free music player for Windows, macOS and Linux. It plays your own files without an account and without an internet connection, connects to Spotify if you want it to, and turns every track into a live picture that listens to the music.

<p align="center">
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/laden-windows.webp" width="262" alt="Download for Windows"></a>
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/laden-macos.webp" width="262" alt="Download for macOS on Apple silicon"></a>
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/laden-debian.webp" width="262" alt="Download for Debian and Ubuntu"></a>
  <a href="https://github.com/ReezFX/waveplay/releases"><img src="assets/laden-arch.webp" width="262" alt="Download for Arch Linux"></a>
</p>

> [!IMPORTANT]
> **1.0.0-rc2 is a preview, not the stable version.** Expect rough edges and please [report what you find](https://github.com/ReezFX/waveplay/issues). The [release notes](https://github.com/ReezFX/waveplay/releases/tag/v1.0.0-rc2) list what is new.

## Four scenes, rendered live

<p align="center">
  <img src="assets/scene-seide.webp" width="49%" alt="Silk: threads of light form waves that follow the music">
  <img src="assets/scene-orbit.webp" width="49%" alt="Orbit: a black hole with a glowing disc">
</p>
<p align="center">
  <img src="assets/scene-polar.webp" width="49%" alt="Aurora: northern lights above a lake with a hut">
  <img src="assets/scene-wave.webp" width="49%" alt="Wave: a car drives along a harbour at night in the rain">
</p>

These are recordings from the app. Waveplay splits the sound into bass, mids, highs and voice a hundred times per second, and every scene does something different with it.

| Scene | What the music does |
| --- | --- |
| **Silk** | Threads of light swing with the track. |
| **Orbit** | A black hole bends the light of its glowing disc. |
| **Aurora** | Northern lights move above a lake and are mirrored in it. |
| **Wave** | The bass drives a car through a rainy night. |

If you prefer it calm, the setting *Calm* turns the reaction to the music off.

## The cover sets the colours

<img src="assets/farben.webp" width="100%" alt="The same lake in six colour moods, each with the cover it comes from">

Waveplay reads the colours from the cover of the current track and paints the whole scene with them. The lake above is the same one six times.

## Your car, your paint

<img src="assets/wagen.webp" width="100%" alt="The seven vehicles of the Wave scene in different colours">

Wave comes with seven cars. Paint and rims take any colour, from matte to metallic. Rain, headlights and neon are calculated live, with ray tracing if your graphics card supports it.

## A player that stays out of the way

<img src="assets/fenster-en.webp" width="100%" alt="Library in light mode and the player with a large cover">

- Plays MP3, FLAC, AAC, ALAC, Ogg Vorbis, WAV and AIFF from your music folder
- Light and dark appearance, dark translucent glass
- Interface in English and German
- Media keys work in the background on Windows and macOS, <kbd>F1</kbd> lists all shortcuts
- After three seconds without mouse movement only the scene remains
- No telemetry, no server of its own, no advertising

## Installation

All files are on the [releases page](https://github.com/ReezFX/waveplay/releases). `SHA256SUMS` contains the checksums.

### Windows

Download `Waveplay.exe` and start it. There is no installer. The file is not signed yet, so Windows may ask before the first start. You can compare the checksum beforehand:

```powershell
Get-FileHash .\Waveplay.exe -Algorithm SHA256
```

### Debian and Ubuntu

For Debian 12 and later and Ubuntu 22.04 and later, 64-bit:

```sh
sudo apt install ./waveplay_1.0.0-rc2_amd64.deb
```

### Arch Linux

```sh
sudo pacman -U ./waveplay-1.0.0rc2-1-x86_64.pkg.tar.zst
```

### macOS

For Macs with Apple silicon and macOS 14.2 or later. Unpack `Waveplay-1.0.0-rc2-macos-arm64.zip` and move Waveplay to Applications. The app is not notarised by Apple, so macOS blocks the first start. Allow it under **System Settings → Privacy & Security → Open Anyway**.

macOS asks for permission to record system audio. Waveplay needs it so the live scenes can react to Spotify.

## Requirements

- **Graphics:** A graphics card with a current driver. Development and measurements were done on a GeForce RTX 5070 and a MacBook Air with an M4. Ray tracing is optional, on the Mac it needs an M3 or later and macOS 15.
- **Linux:** X11 or Wayland, PipeWire or PulseAudio.
- **DLSS:** Experimental, Windows and RTX cards only. The NVIDIA files are not included.

## Spotify

Spotify is optional and needs a Premium account. Spotify limits small projects to a few approved accounts per app. If yours is not one of them, you can use Waveplay with an app of your own:

1. Create an app in the [Spotify dashboard](https://developer.spotify.com/dashboard).
2. Enter `http://127.0.0.1:8899/callback` as the redirect URI.
3. Enter the client ID of your app in Waveplay.

Playback uses [Spotify Soloist](https://developer.spotify.com/personal/documentation/soloist), Spotify's own player without a window. After signing in, **Settings → Account** leads you through the setup, once:

1. Download the player. Waveplay gets it directly from Spotify, it is not part of the releases.
2. Create your own key in the [Spotify dashboard](https://developer.spotify.com/dashboard/soloist) and paste it.
3. In the Spotify app, choose "Waveplay · *computer name*" as the device, on the same computer or on a phone in the same network.

On Linux, Soloist needs glibc 2.38, for example Ubuntu 24.04 or Debian 13. Older systems play your own files only.

## Known limits of the preview

- On Linux, media keys and the media display of the desktop do not work yet.
- The Mac version was developed and measured on one M4. Other Macs are untested.
- Ogg Vorbis and AIFF have had little testing.
- The Linux packages were installed and started in fresh containers under X11 and Wayland, but not yet on many real computers.
- Strong light pulses are limited to three per second. That is not a medical assurance. If you are sensitive to flashing light, please be careful.

## Credits

The cars, wheels, road surfaces and the night sky come from other authors, among them thelightning, ANDREO12, Lionsharp Studios, JK3Dstudio, Martin Trafas, Lexyc16, temich and Poly Haven. [CREDITS.md](CREDITS.md) lists names, links, licences and changes. The licence texts of the Rust libraries are attached to every release.

## Licence

Waveplay is free of charge. The source code is not public, this repository only holds the releases and this page. Two of the car models are licensed for non-commercial use only, so please do not use or pass on Waveplay commercially.

Waveplay is an independent project. It is not affiliated with Spotify, NVIDIA, Microsoft, Apple or the car makers shown. All names belong to their owners.
