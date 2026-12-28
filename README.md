# RDNative

An experimental graphics driver for AMD Radeon RX 5000 (RDNA1) cards on Windows.

It is used by one game folder at a time, on top of the AMD driver that is installed. Nothing is installed in Windows, and no other program sees it.

**This is a test version. It can lose the graphics card:** the screen goes black for a moment and the game closes. If that happens, restart the PC before you play or save any work.

## What it needs

| | |
|---|---|
| Card | Radeon RX 5000 series. Tested on the RX 5700 XT and, by one tester, the RX 5600 XT |
| AMD driver | 26.12.1 (32.0.21045.35002) or 26.11.2 (32.0.21045.29003) |
| Games | Tested with one game only |

On any other card or AMD driver RDNative switches itself off, and the game runs on AMD's driver as usual.

## What to expect

On our test PC (RX 5700 XT, i5-10600K), compared with AMD's driver, on short test routes:

| Setting | Frame rate |
|---|---|
| 1440p, native | about 0 to 10 % higher, depending on the place |
| Upscaled to 1440p, or 1080p | about the same, sometimes a few percent lower |

## Download and install

Take `RDNative.zip` from the [releases](https://github.com/SonicRaT/RDNative/releases) page. The steps are in `RDNative\README.txt` inside the zip.

## Other software

Switch off overlays, frame counters, recorders, capture tools, mod loaders and other graphics mods while you use RDNative. Any of them can stop it from loading, cost speed or cause a crash.

## Report a problem

Open an issue and say what card, AMD driver and Windows version you have, and what you did. After a crash, attach:

- the `.log` file in `%LOCALAPPDATA%\RDNative`
- `%LOCALAPPDATA%\RDNative\lost.txt`, if it is there
- the game's own log, if it has one

These files can hold your Windows user name in file paths. Look through them before you attach them.

## Licence

RDNative is free to use, but it is not open source. Please link to this page instead of passing the files on. See [LICENSE.txt](LICENSE.txt), [NOTICE.txt](NOTICE.txt) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
