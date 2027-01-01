# RGB PC

All your PC lights in one window: fans, pump, strips, memory, headset, graphics card and motherboard.

**[Download for Windows](https://github.com/Naiker03/rgb-pc/releases/latest/download/Installer-RGB-PC.exe)** · **[Website and live 3D demo](https://naiker03.github.io/rgb-pc.html)**

- Free, Windows 10 or 11 (64-bit), no administrator rights needed.
- 8 effects, any colour, saved scenes, and a drawing of your hardware you can lay out like your own case.
- **[Android app](https://github.com/Naiker03/rgb-pc/releases/latest/download/RGB-PC-Android.apk)** to control your lights from your phone, on your own network. Off until you allow it, and paired with a code.
- English, French, Turkish, Dutch, German and Spanish.
- RGB PC tells you when a new version is available. You install it with one click, and the file is checked with SHA-256 first.
- RGB PC scans your PC and lists what it can control and what it cannot yet. The list stays on your PC.
- When you quit, every device gets its previous lighting back.

## Compatible hardware

| Hardware | How |
|---|---|
| Corsair devices visible in iCUE | through iCUE 5, which must stay open |
| ASRock Radeon RX 6900 XT (one specific model, detected automatically) | directly |
| MSI MPG B550 Gaming Plus motherboard | directly |

Tested with a Corsair pump, fans, LINK modules, LED strips, memory and a headset. Keyboards, mice and mouse mats use the same official Corsair kit but have not been tested on real devices yet. Any other graphics card or motherboard is left untouched.

RGB PC pauses a device while Polychrome, Mystic Light, SignalRGB or OpenRGB is using it.

## Installing

The program is not signed with a paid certificate, so Windows may show "Windows protected your PC". Choose "More info", then "Run anyway". The SHA-256 of the installer is in each [release](https://github.com/Naiker03/rgb-pc/releases).

The only network access is the update check: at start-up and once a day, RGB PC reads one small file on its website. It sends no information about you or your PC.

Phone control is off by default. Once you allow it, RGB PC accepts requests from paired phones on your local network only (TCP and UDP port 47821), and each request is signed.

RGB PC is provided as is, without warranty. It is not made or endorsed by Corsair, ASRock or MSI. Third-party licence: [LICENCES.txt](LICENCES.txt).

---

**Français.** Toutes les lumières du PC dans une seule fenêtre. [Télécharger pour Windows](https://github.com/Naiker03/rgb-pc/releases/latest/download/Installer-RGB-PC.exe), gratuit, en six langues. Présentation et démonstration : https://naiker03.github.io/rgb-pc.html
