<a href="https://frank2350.com/"><img src="https://raw.githubusercontent.com/rh1tech/frank/master/.github/frank-banner.svg" alt="FRANK: small boards that run old computers and consoles. frank2350.com, rh1.tech, by Mikhail Matveev" width="100%"></a>

<p align="center"><a href="https://frank2350.com/"><b>frank2350.com</b></a> · <a href="https://frank2350.com/firmware">All firmware</a> · <a href="https://rh1.tech/">rh1.tech</a></p>

# FRANK Archive

Archive of FRANK board revisions — schematics, layouts, and reference assets for each released and prototyped variant of the FRANK family. The current boards (FRANK Next rev B, FRANK PGA, FRANK PGA2, FRANK Mini, FRANK Nano) are in [rh1tech/frank](https://github.com/rh1tech/frank).

Each subdirectory corresponds to a specific board revision. The boards retired from the main repository in November 2026 keep their guide as the folder's `README.md` (`README.ru.md` in Russian) and their renders in `renders/`.

## Retired from the main repository (2026-11)

| Board | Folder | What it is |
|-------|--------|------------|
| FRANK Next rev A (1.xx) | [`frank_next`](./frank_next) | RP2350B + RP2350A, ESP8266EX WiFi, CH343P console, TLV320DAC3100 codec. Succeeded by FRANK Next rev B in the main repository. |
| FRANK PGA (first design) | [`frank_pga`](./frank_pga) | Pimoroni PGA2350, every output, native USB host with multiplexer, 4 layers. Succeeded by the 2-layer FRANK PGA. |
| MegaFRANK | [`megafrank`](./megafrank) | PGA2350, every output plus dual-AY TurboSound, DS3231 RTC and dual power input. |
| FRANK | [`frank`](./frank) | Socketed Pico / Pico 2 plus RP2040-Zero USB-to-PS/2 helper. |
| Old Skool FRANK | [`oldskool`](./oldskool) | PGA2350, HDMI and VGA, hardware PS/2, DB9 gamepad, 2 layers. |
| MiniFRANK | [`minifrank`](./minifrank) | RP2350A QFN, WiFi, VGA, HDMI, one gamepad port. Succeeded by FRANK Mini. |
| FRANK Core 2U | [`frank_core2u`](./frank_core2u) | RP2350B + RP2350A, video, sound, storage and USB. |
| FRANK Core 2 Proto | [`frank_core2_proto`](./frank_core2_proto) | Core 2U without the USB host side. |
| MicroFRANK | [`microfrank`](./microfrank) | RP2350A QFN, HDMI only, stacked USB host. |
| ZeroFRANK | [`zerofrank`](./zerofrank) | RP2350A QFN, HDMI only, USB host, I²S audio. |
| Nyx | [`nyx`](./nyx) | Pico 2 clone with RP2350B, 16 MB flash and 8 MB PSRAM. |
| XT8086 Alpha | [`xt8086_alpha`](./xt8086_alpha) | Intel 8086 with an RP2350B chipset (PGA2350), VGA and composite. |
| TurboSound | [`turbosound`](./turbosound) | Dual YM2149 / AY-3-8910 module. |
| Hecate | [`hecate`](./hecate) | RP2040 USB-to-PS/2 bridge; its firmware is in [`hecate/firmware`](./hecate/firmware) ([source](https://github.com/rh1tech/hecate)). |

## Older revisions and accessories

FRANK (`frank_m1`, `frank_m2`, `frank_rm1p2`, `frank_fastbeta_m1`), MicroFRANK (`microfrank_rm1p2`, `microfrank_rm1p2u`), MiniFRANK (`minifrank_m1`, `minifrank_rm1`, `minifrank_rm1p2`, `minifrank_rm1p2h`), TinyFRANK (`tinyfrank_rm1p1`), TurboFRANK (`turbofrank_m1p1`, `turbofrank_m1p2`), FRANK Z0 (`frank_z0`, the RP2350A Pi-Zero-size board), and the accessory boards HDMI-to-VGA (`hdmi2vga`) and USB-to-PS/2 (`usb2ps2`).

## License

© 2026 Mikhail Matveev, <xtreme@rh1.tech>

GPL v3.
