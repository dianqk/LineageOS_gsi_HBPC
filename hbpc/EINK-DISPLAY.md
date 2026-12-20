# E-Ink display profiles and refresh rate

How the GSI drives the XRZ composer's waveforms, GPU processing and frame rate on
HiBreak Pro Color.

## Hyper: dither only for high-rate content

Patch: [`frameworks_native/0001-HiBreak-Pro-Color.patch`](patches/hibreak/frameworks_native/0001-HiBreak-Pro-Color.patch)
(`Output.cpp` `currentEinkRenderProfile()`, `SurfaceFlinger::applyEinkDisplayProfile`).

Hyper (waveform 183) can binarize the frame with an ordered 1-bit dither (GPU profile 5).
Like the stock framework, the dither runs only while the composer reports high-rate
content: `vendor.xrz.cur_fps` (the composer's average commit rate over windows of at
least 10 s) at or above `persist.vendor.xrz.fps_high` (default 50). Slower content, such
as 24-30 fps video, is sent in continuous tone and the composer chooses its own low-rate
Hyper waveform. Both properties are cached (re-read only when they change).
Hyper never applies contrast, color enhancement, image brightness, Text ink, Paper white
or Dark ink.

```sh
adb logcat -s EinkRender            # "hyper dither off (cur_fps=30 fps_high=50)" / "on"
adb shell getprop vendor.xrz.cur_fps
adb shell getprop vendor.xrz.gsi_render_profile   # Hyper: "5 0 <gray> 0 0 0"
```

## Refresh rate

Patches: [`device_phh_treble/0001-HiBreak-Pro-Color.patch`](patches/hibreak/device_phh_treble/0001-HiBreak-Pro-Color.patch),
[`vendor_a9_services/0001-HiBreak-Pro-Color.patch`](patches/hibreak/vendor_a9_services/0001-HiBreak-Pro-Color.patch).

- `persist.vendor.xrz.fps=120` (stock 3.4.6 value, was 90). The composer reads it once
  at display initialization and reports a single 120 Hz mode, so a change needs a reboot.
  A value set with `setprop` persists in `/data` and overrides the build default.
- Default render rate 40 Hz (`config_defaultRefreshRate`, 120 / 3). Each frame is a full
  GPU client composite; 40 Hz is close to the previous 45 Hz (90 / 2) at less GPU cost.
  A minimum refresh rate setting above 40 (`settings put system min_refresh_rate 60`)
  overrides it; a peak setting can only lower it.
- Hyper sets `min_refresh_rate` to `persist.vendor.xrz.fps` (default 120), as stock does,
  and restores the previous value when the app leaves Hyper.

```sh
adb shell dumpsys display | grep -E 'renderFrameRate|mDefaultRefreshRate|fps='
adb shell settings get system min_refresh_rate   # 120.0 in a Hyper app
```

## Stock app presets

The panel and E-Ink settings list **Default, Magazine, Comic, Video** in that order.
The waveform values and per-app preference keys are unchanged. Selecting a preset
replaces that app's complete image and refresh profile. Existing explicit settings
remain stored; profiles that differ from the presets show Custom. Apps without
stored image settings use Default's contrast 20, brightness 20 and dither 3.

| Preset | Waveform | Contrast / color enhancement / image brightness | GPU / HWC dither | Auto-clean / anti-flicker |
| --- | --- | --- | --- | --- |
| Default | Normal (178) | 20 / 0 / 20 | 0 / 3 | on / on |
| Magazine | HD256 (0x800000b1) | 25 / 50 / 20 | 1 / 4 | off / off |
| Comic | Regal (180) | 30 / 60 / 20 | 0 / 0 | off / off |
| Video | Fast (179) | 20 / 0 / 20 | 0 / 3 | on / on |

Video skips the kernel's generic dither pass despite its HWC dither value of 3.

All four presets disable scroll optimization and periodic full cleans. Both remain
available as explicit per-app controls. Image brightness changes pixels, independently
of the frontlight sliders. The runtime enhancement is 0 in Default and Video, even
though the factory UI displays 30. Hyper remains a manual waveform choice.

SurfaceFlinger generates a 64-cube color lookup table from the numeric contrast,
saturation and brightness parameters, samples its 512x512 atlas with linear filtering,
and interpolates adjacent blue slices. Magazine uses the factory 48x48 ordered
threshold pattern. Both are generated mathematically without firmware image assets.
The physical client target receives this processing; screenshots and virtual displays
do not. Hyper retains its existing high-rate dither path.

For raw Normal/Fast requests, HWC restoration support selects stock dither 3; the
manual Color restoration control selects dither 6. Other explicit dither choices
bypass that override. Regal is also sent as per-layer XRZ metadata for application
UIDs, including secondary users. IME metadata takes precedence and profile switches
clear stale Regal metadata even without a geometry change. The vendor composer and
kernel still decide whether a particular dirty frame qualifies for Regal; a request
alone does not guarantee a 64/128 update. The vendor's Magazine/Comic coalescing
window and kernel temporal dithering remain in use.

Cursor-blink suppression is requested for Magazine/Comic; input-method fullscreen
suppression is requested globally. These are compatibility properties: this GSI has
no verified framework consumers, so their UI effects are not guaranteed.

To customize or revert, select another preset or change that app's image/refresh
controls. Updating does not rewrite stored overrides; reselect a preset to adopt its
current values. Device visual and waveform validation is required after installing.

## Foreground app detection

Patch: [`device/vendor_a9_services/0007-task-stack-app-detection.patch`](patches/hibreak/device/vendor_a9_services/0007-task-stack-app-detection.patch).

The E-Ink app resolves the per-app target from `ActivityTaskManager`'s display-0 root
tasks instead of the package name carried by accessibility window-state events. A
`TaskStackListener` triggers one coalesced main-thread query; the resolver ignores
invisible tasks, picture-in-picture, other displays and empty packages, prefers the
focused task and otherwise the highest Z-order position. E-Ink Settings and SystemUI
keep the previous target instead of falling through to a background task. If the task
service is unavailable, it falls back to the active application accessibility window.
The service holds the signature `MANAGE_ACTIVITY_TASKS` permission; no framework or
SELinux change is needed.

```sh
adb shell dumpsys package net.dianqk.hibreak.eink | grep MANAGE_ACTIVITY_TASKS
adb logcat -s A9Service   # only a one-time fallback warning if the task service is unavailable
```

## Kill switches

Each item below has a runtime switch, a `persist.debug.hibreak.*` property (settable with
`adb shell setprop` on this userdebug build, kept across reboots). Unset means enabled;
`false` or `0` disables the item (the daemon switch is inverted: `1` restores root).

| Item | Property | Takes effect |
| --- | --- | --- |
| No ColorFade on sleep/wake | `persist.debug.hibreak.no_color_fade` | next boot |
| WebView flags | `persist.debug.hibreak.webview_flags` | at once (newly started WebView processes) |
| Composition-only damage | `persist.debug.hibreak.composition_damage` | next frame |
| Touch scroll detection | `persist.debug.hibreak.touch_scroll` | next app switch |
| IME layer flag (waveform 137) | `persist.debug.hibreak.ime_layer_flag` | next keyboard show |
| E-Ink daemon as system user (`1` = back to root) | `persist.debug.hibreak.einkd_root` | from boot completion (set, then reboot) |
| Screen-off wait (see below) | `persist.debug.hibreak.screen_off_delay` | next screen off |

## No ColorFade on sleep/wake

Patches (feature `eink-no-color-fade`):
[`defaults/device_phh_treble/0010-disable-color-fade.patch`](patches/hibreak/defaults/device_phh_treble/0010-disable-color-fade.patch),
[`device/frameworks_base/0002-no-color-fade-property.patch`](patches/hibreak/device/frameworks_base/0002-no-color-fade-property.patch).

`config_displayColorFadeDisabled=true`: screen off/on no longer takes a screenshot and
fades it through a black cover layer. On E-Ink each such frame is a full refresh, and
the black cover could stay on the panel as the sleep image. The display simply turns
off with the last drawn frame (normally the keyguard).

```sh
adb shell dumpsys display | grep mColorFadeEnabled   # false
```

## Screen-off wait

Patches (feature `eink-screen-off-wait`):
[`shared/frameworks_base/0026-eink-screen-off-delay.patch`](patches/hibreak/shared/frameworks_base/0026-eink-screen-off-delay.patch)
(framework delay) and
[`defaults/device_phh_treble/0017-eink-screen-off-delay.patch`](patches/hibreak/defaults/device_phh_treble/0017-eink-screen-off-delay.patch)
(product overlay).

The keyguard transition into DOZING starts with the sleep request, but the display turns off
within tens of milliseconds. The E-Ink panel needs about 250 ms after the frame commit, so it
keeps the app frame from before locking; the next wake can reveal that frame before the live
keyguard is drawn. The framework holds the screen-off unblock for
`config_einkScreenOffDelayMs` (0 in framework-res, 600 ms in the product overlay) after a
non-proximity screen-off request. The dozing keyguard frame is presented during the hold and
the panel finishes its update; then the display turns off. No custom sleep page is drawn.

`persist.debug.hibreak.screen_off_delay` overrides the delay in milliseconds; 0 disables it.
Proximity screen-off is unchanged. The wait is bounded by the configured delay, not by a
frame-present callback: if the keyguard takes longer than 600 ms to draw, the app frame can
still remain. Logs: `WindowManager: E-Ink: holding screen off for 600 ms` and
`E-Ink: releasing screen off`.

## WebView flags

Patch: [`defaults/device_phh_treble/0011-eink-webview-flags.patch`](patches/hibreak/defaults/device_phh_treble/0011-eink-webview-flags.patch)
(feature `eink-webview-flags`).

WebView on a userdebug build reads extra command-line flags from
`/data/local/tmp/webview-command-line`. After boot (and whenever the kill switch
changes), the oneshot service `hibreak_webview_flags` (user shell, SELinux domain
`hibreak_webview_flags`) writes

```
_ --disable-smooth-scrolling --disable-features=ElasticOverscroll
```

so WebView pages jump instead of animating each scroll step and overscroll. A file with
other content is treated as the user's and kept. Apps read the file when their WebView
starts, so restart an app to apply a change. Only regular (untrusted) apps can read
`/data/local/tmp`; privileged system apps using WebView keep the default behaviour.

```sh
adb shell cat /data/local/tmp/webview-command-line
adb logcat -s HiBreakWebView      # "flags written: ..." / "flags removed"
```

## Damage for composition-only changes

Patch: [`device/frameworks_native/0002-composition-only-damage.patch`](patches/hibreak/device/frameworks_native/0002-composition-only-damage.patch)
(feature `eink-composition-damage`).

Even with forced client composition, the XRZ composer decides which part of the panel to
update from the layers' surface damage. When a toast, popup or scrim disappeared (or a
layer moved or faded), the layers underneath had no new buffer and sent empty damage, so
the composer could skip the update and leave the old pixels on the panel.

SurfaceFlinger now computes the composition-only dirty region: the frame's dirty region
minus the visible area of every layer that has new content. An unchanged buffer layer
that shows part of it sends that part as damage, mapped into buffer coordinates through
its display frame, source crop and buffer transform. Layers with new content keep their
own (possibly partial) damage, so a launcher redraw does not damage the wallpaper.

```sh
adb logcat -s SurfaceFlinger | grep EinkDamage   # at most one line per 5 s
```

## Touch scroll detection

Patch: [`device/vendor_a9_services/0006-touch-scroll-detection.patch`](patches/hibreak/device/vendor_a9_services/0006-touch-scroll-detection.patch)
(feature `eink-touch-scroll`).

The per-app scroll optimization (fast waveform while scrolling) used only accessibility
scroll events, which Chrome, WebView and Flutter do not send. While the foreground app
has scroll optimization enabled, the E-Ink service also holds an input gesture monitor.
It is a spy: events still reach the app and pointers are never taken over. A finger drag
beyond 10 px (the stock threshold) enters scroll mode; each move feeds the existing
velocity-based settle delay, so a fling keeps scroll mode briefly after the finger lifts.
Stylus and mouse input are ignored; accessibility scroll events still work. Apps without
scroll optimization get no monitor. A drag over the keyguard or the notification shade, or
with the screen off, does not enter scroll mode: at the start of each drag the service
checks that the screen is interactive, the keyguard is not locked and no SystemUI system
window is active or focused (from the accessibility windows list).

```sh
adb logcat -s HiBreakTouchScroll   # "touch scroll monitor started" / "stopped"
```

## Keyboard waveform (IME layer flag)

Patch: [`device/frameworks_native/0003-ime-layer-flag.patch`](patches/hibreak/device/frameworks_native/0003-ime-layer-flag.patch)
(feature `eink-ime-layer-flag`).

The stock window manager marks the IME window with the XRZ mode word `0x60400089`
(input-method flag `0x400000`, input waveform 137, PICTURE2 dither bits). While such a
layer is visible, the composer updates the panel with waveform 137, a fast low-gray
waveform made for typing. The composer receives per-layer modes through command-buffer
opcode `0x800` with one word, which is what the existing `setLayerClass` sends.
SurfaceFlinger now sends the word for layers named `InputMethod` together with the
per-frame state; the composer keeps it per layer. Application layers carry Regal
when that profile is active, with the IME word taking precedence. The exact
look of waveform 137 still needs on-device evaluation.

```sh
adb logcat -s SurfaceFlinger | grep EinkLayerMode   # "[InputMethod#...] mode=0x60400089" when the mode changes
```

## E-Ink daemon user

Patches: [`vendor_a9_services/0001-HiBreak-Pro-Color.patch`](patches/hibreak/vendor_a9_services/0001-HiBreak-Pro-Color.patch)
(`a9_eink_daemon.rc`), [`system_sepolicy/0001-HiBreak-Pro-Color.patch`](patches/hibreak/system_sepolicy/0001-HiBreak-Pro-Color.patch).

`a9_eink_server` sets `vendor.xrz.*` properties (through the property service), writes
the two `lm3630a` frontlight nodes and mirrors auto-clean to the kernel `clean_a2`
node, so it runs as `system` instead of `root`. init hands it the nodes (`chown system
system`, mode 0660) at `post-fs-data`; SELinux lets init change their attributes. It
still accepts only uid 1000 clients, and only the commands the E-Ink app sends: `lights`
(each lamp 0-220), `au_br0/1`, `an_fl0/1`, `clean<N>` and `scroll0/1`. Waveform profiles,
repaints and clears go to SurfaceFlinger. With `persist.debug.hibreak.einkd_root=1`, the
system instance is replaced by the previous root instance once boot completes.

```sh
adb shell ps -A -o USER,NAME | grep a9_eink_server     # system
adb shell ls -l /sys/devices/platform/11d01000.i2c7/i2c-7/7-0036/lm3630a_*_light
adb logcat -s HiBreakEinkService                      # errors only (rejected commands, node writes)
```

## Kernel E-Ink debug controls

Patches: [`system_sepolicy/0001-HiBreak-Pro-Color.patch`](patches/hibreak/system_sepolicy/0001-HiBreak-Pro-Color.patch)
and [`vendor_a9_services/0001-HiBreak-Pro-Color.patch`](patches/hibreak/vendor_a9_services/0001-HiBreak-Pro-Color.patch)
(`a9_eink_daemon.rc`, `eink_daemon.c`).

The vendor composer writes `/sys/kernel/debug/eink_debug/anti_flicker` and
`eink_animation` on every relevant commit; the E-Ink daemon mirrors the per-app
auto-clean state to `clean_a2`. These nodes are `0444 root:root` by default, so the
writes failed and anti-flicker stayed off for every fast waveform. The GSI labels
`/sys/kernel/debug/eink_debug` as `xrz_debugfs`, lets the composer and daemon write
it, and hands `anti_flicker`, `eink_animation` and `clean_a2` to `system:system`
mode 0660 in `on fs` before the composer starts.

```sh
adb shell ls -lZ /sys/kernel/debug/eink_debug/{anti_flicker,eink_animation,clean_a2}
adb shell cat /sys/kernel/debug/eink_debug/anti_flicker   # 1 while anti-flicker is on
adb shell logcat -b all -d | grep -E 'error writing to /sys/kernel/debug/eink_debug|avc:.*(eink_debug|xrz_debugfs)'
```
