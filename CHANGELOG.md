# Changelog

Changes of the HiBreak Pro Color port that you notice on the phone. Images are on
[SourceForge](https://sourceforge.net/projects/lineageos-hibreakpro-color/).

## v23.2-20261228

Downloads: [https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261228/](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261228/)

- GApps: [LineageOS-23.2-20261228-HBPC-GAPPS-EXT4-GSI.img.xz](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261228/LineageOS-23.2-20261228-HBPC-GAPPS-EXT4-GSI.img.xz/download)
- Vanilla: [LineageOS-23.2-20261228-HBPC-VANILLA-EXT4-GSI.img.xz](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261228/LineageOS-23.2-20261228-HBPC-VANILLA-EXT4-GSI.img.xz/download)

Changes since v23.2-20261206:

- **Fast video anti-flicker:** the composer and E-Ink daemon can now write the kernel
  `eink_debug` controls `anti_flicker`, `eink_animation` and `clean_a2`, and
  auto-clean is mirrored to `clean_a2`. The nodes were previously read-only, so the
  writes failed and fast-waveform video could flicker, show a white veil or moiré.
  See [hbpc/EINK-DISPLAY.md](hbpc/EINK-DISPLAY.md).
- **Reliable foreground app detection:** the E-Ink service resolves the per-app target
  from `ActivityTaskManager` root tasks on the default display instead of the package
  name in accessibility window-state events. App switches, recents, picture-in-picture
  and split screen now follow the visible foreground app. See
  [hbpc/EINK-DISPLAY.md](hbpc/EINK-DISPLAY.md).
- **Stock-aligned E-Ink presets and rendering:** Default, Magazine, Comic and Video
  presets; new color enhancement and image brightness controls; a stock-generated
  color lookup table; Magazine 48×48 ordered dithering; per-layer Regal metadata with
  IME precedence; and stock-aligned boot defaults. See
  [hbpc/EINK-DISPLAY.md](hbpc/EINK-DISPLAY.md).

## v23.2-20261206

Downloads: [https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261206/](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261206/)

- GApps: [LineageOS-23.2-20261206-HBPC-GAPPS-EXT4-GSI.img.xz](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261206/LineageOS-23.2-20261206-HBPC-GAPPS-EXT4-GSI.img.xz/download)
- Vanilla: [LineageOS-23.2-20261206-HBPC-VANILLA-EXT4-GSI.img.xz](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261206/LineageOS-23.2-20261206-HBPC-VANILLA-EXT4-GSI.img.xz/download)

Changes since v23.2-20261031:

- **November security update:** LineageOS 23.2 sources refreshed to the 2026-11-21
  heads. The system reports Android security patch level `2026-11-01`; the stock
  vendor firmware is unchanged.
- **No periodic radio restarts:** the phone no longer power-cycles the cellular radio
  while a SIM stays out of service. The optional one-shot registration refresh is
  unchanged; see [hbpc/NRM-RECONNECT.md](hbpc/NRM-RECONNECT.md).
- **E-Ink sleep screen removed:** the picture/clock sleep page and its E-Ink app
  setting are gone. A short power press shows the normal static keyguard and PIN;
  stored custom images and settings are ignored.
- **Keyguard reaches the panel before screen off:** after a normal sleep request the
  display is held off for 600 ms so the keyguard frame finishes on the E-Ink panel.
  `persist.debug.hibreak.screen_off_delay` overrides the delay; `0` disables it.
  Proximity screen-off is unchanged. See [hbpc/EINK-DISPLAY.md](hbpc/EINK-DISPLAY.md).

## v23.2-20261031

Downloads: [https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261031/](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261031/)

- GApps: [LineageOS-23.2-20261031-HBPC-GAPPS-EXT4-GSI.img.xz](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261031/LineageOS-23.2-20261031-HBPC-GAPPS-EXT4-GSI.img.xz/download)
- Vanilla: [LineageOS-23.2-20261031-HBPC-VANILLA-EXT4-GSI.img.xz](https://sourceforge.net/projects/lineageos-hibreakpro-color/files/23.2/20261031/LineageOS-23.2-20261031-HBPC-VANILLA-EXT4-GSI.img.xz/download)

Changes since v23.2-20261024:

- **VoLTE (4G calling):** the MediaTek IMS service is now part of the image, so VoLTE
  works without installing anything, and 4G Calling is offered on every carrier.
  Wi-Fi Calling is not forced on. See [hbpc/MTK-VOLTE.md](hbpc/MTK-VOLTE.md).
- **Incoming VoLTE calls ring:** the IMS service is patched so incoming VoLTE calls
  reach the phone.
- **No 5G while on Wi-Fi:** while Wi-Fi is the default network the phone stays on LTE
  and returns to 5G when Wi-Fi goes away. This fixes incoming calls that were missed
  on 5G SA with Wi-Fi on. Can be turned off; see
  [hbpc/NR-OFF-ON-WIFI.md](hbpc/NR-OFF-ON-WIFI.md).
- **Incoming call screen for E-Ink:** a static white page with two buttons (Answer,
  Decline) instead of the swipe gesture, plain buttons for "Reject with message" and
  "Answer and end ongoing call", no animations. See [hbpc/DIALER.md](hbpc/DIALER.md).
- **TrebleApp IMS settings:** the IMS download button is hidden (the image already has
  the IMS service), and the 4G Calling switch no longer turns on Wi-Fi Calling.
- LineageOS 23.2 sources refreshed to the 2026-10-31 heads.
