# Elegoo Printer Card

<p align="center">
  <img src="https://raw.githubusercontent.com/nict41/HACS-Elegoo-Card/main/assets/banner.png" alt="" width="820">
</p>

<p align="center">
  <a href="https://github.com/hacs/integration"><img src="https://img.shields.io/badge/HACS-Custom-41BDF5.svg" alt="HACS custom repository"></a>
  <a href="https://github.com/nict41/HACS-Elegoo-Card/releases"><img src="https://img.shields.io/github/v/release/nict41/HACS-Elegoo-Card" alt="Latest release"></a>
  <a href="https://github.com/nict41/HACS-Elegoo-Card/actions/workflows/validate.yml"><img src="https://github.com/nict41/HACS-Elegoo-Card/actions/workflows/validate.yml/badge.svg" alt="Validate"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nict41/HACS-Elegoo-Card" alt="MIT License"></a>
</p>

A Lovelace card for 3D printers exposed by the
[**elegoo_printer**][integration] Home Assistant integration — status, camera,
print progress, filament slots and controls in a single card.

> [!IMPORTANT]
> This is only the card. Install the integration first: either
> [danielcherubini/elegoo-homeassistant][integration], or [the nict41 fork][fork] of it,
> which adds the [spool levels](#spool-levels).

<p align="center">
  <img src="https://raw.githubusercontent.com/nict41/HACS-Elegoo-Card/main/docs/images/card-printing-dark.png" alt="The card while printing, dark theme" width="340">
  <img src="https://raw.githubusercontent.com/nict41/HACS-Elegoo-Card/main/docs/images/card-idle-light.png" alt="The card while idle, light theme" width="340">
</p>

<p align="center">
  <em>Printing (dark theme) and idle (light theme). Sample data; the media area
  shows placeholder artwork rather than a real camera feed.</em>
</p>

## Features

- **Status header** — printer name plus a colour-coded badge (idle / printing /
  paused / error / complete) and a connectivity dot driven by `sdcp_status`.
- **Media** — the job's cover image, plus the chamber camera on demand. The
  camera is **off by default** so nothing streams unless you ask for it; a
  *Show camera* button reveals it, and hiding it tears the stream back down.
  The whole area disappears if the printer has neither entity.
- **Progress** — progress bar, filename, layer counter, `Xh Ym remaining`,
  start time and ETA.
- **Details** — nozzle / bed / enclosure / UV-LED / vat temperatures with their
  targets, current print speed and fan speeds.
- **Filament** — the active filament colour, plus a swatch + name chip for each
  populated Canvas (AMS) slot A1–A4, with the loaded slot highlighted.
- **Spool levels** — grams left on each Canvas spool, when the integration
  provides them. See [Spool levels](#spool-levels).
- **Controls** — pause / resume / stop, homing, speed preset dropdown, fan
  toggles and speed sliders, chamber light, and nozzle/bed target temperature
  inputs.
- **Confirmation before anything destructive** — pause, resume, stop and homing
  ask first, so a misplaced tap cannot ruin a 14-hour print. Configurable, and
  any other control can be added to the list.
- **Works on any printer variant.** Resin and FDM, V1/MQTT, V3/SDCP and CC2 all
  expose different subsets of entities. Every row and control only renders if
  its entity actually exists and is available — nothing is assumed.
- **Theme-aware** — built entirely on Home Assistant's CSS custom properties, so
  it follows your light/dark theme.
- **No dependencies.** One plain-JavaScript file (about 85 KB). Nothing to build.

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Updating and removing](#updating-and-removing)
- [Documentation](#documentation)
- [Support](#support)

## Requirements

- Home Assistant 2024.8 or later, with the [Elegoo Printer integration][integration] or [the nict41 fork][fork]
- A printer set up in it

## Installation

### HACS (recommended)

The card is not yet in the HACS default store, so add it as a custom repository:

1. Open **HACS**.
2. Menu (⋮ top-right) → **Custom repositories**.
3. Repository: `https://github.com/nict41/HACS-Elegoo-Card` — Type: **Dashboard**.
4. **Add**, then find **Elegoo Printer Card** in the list and **Download**.
5. Reload your browser (Ctrl/Cmd + Shift + R).

HACS registers the Lovelace resource for you. If it does not, add it manually as
described below.

### Manual

1. Download `elegoo-printer-card.js` from the [latest release][release-url].
2. Copy it to `<config>/www/community/hacs-elegoo-card/elegoo-printer-card.js`.
3. Add the resource — **Settings → Dashboards → ⋮ → Resources → Add resource**:
   - URL: `/local/community/hacs-elegoo-card/elegoo-printer-card.js`
   - Type: **JavaScript module**
4. Reload your browser (Ctrl/Cmd + Shift + R).

## Usage

Add **Elegoo Printer Card** from the dashboard's **Add Card** picker and choose
your printer — that is all most setups need. The visual editor has a device
picker plus toggles for each section.

### Minimal YAML

```yaml
type: custom:elegoo-printer-card
device_id: 1f9a0c3b7d2e4f5a6b8c9d0e1f2a3b4c
```

You can find the `device_id` in the URL of the device's page under
**Settings → Devices & services → Elegoo Printer**.

### All options

| Option          | Type    | Default             | Description                                                              |
| --------------- | ------- | ------------------- | ------------------------------------------------------------------------ |
| `device_id`     | string  | auto                | The printer's device. If omitted and you have exactly one Elegoo printer, it is detected automatically. |
| `name`          | string  | device name         | Override the title.                                                      |
| `show_media`    | boolean | `true`              | Show the cover image / camera area.                                      |
| `show_progress` | boolean | `true`              | Show the progress bar and job details.                                   |
| `show_details`  | boolean | `true`              | Show the temperature / speed / fan grid.                                 |
| `show_filament` | boolean | `true`              | Show the filament and Canvas slot chips.                                 |
| `show_controls` | boolean | `true`              | Show the controls section.                                               |
| `show_camera`   | string  | `never`             | When to show the chamber camera: `never`, `printing` or `always`. See [The camera](#the-camera). |
| `camera_live`   | boolean | `true`              | Use the live MJPEG stream. Set `false` for lighter periodic snapshots.    |
| `confirm_actions` | boolean or list | `true`    | Confirm before print-affecting actions. See [Confirmations](#confirmations).                       |
| `entities`      | map     | –                   | Per-entity overrides. See [Overriding individual entities](#overriding-individual-entities).                                        |

### The camera

A visible camera streams for as long as the card is on screen, which is a real
cost on a dashboard you leave open. So it is off by default:

```yaml
show_camera: never      # default — a "Show camera" button reveals it on demand
show_camera: printing   # stream automatically while printing, cover image otherwise
show_camera: always     # always prefer the camera over the cover image
```

With `never`, pressing *Show camera* starts the stream and *Hide camera* stops
it, and the connection really does close.

`camera_live: false` swaps the MJPEG stream for periodic still snapshots, which
is lighter again.

### Spool levels

With the [integration fork][fork] at 2.12.3.5 or newer, each Canvas slot chip
also shows the filament left on its spool: the grams, and a level bar along the
bottom edge.

| Shown | Meaning |
| --- | --- |
| Amber | Under 200 g left |
| Red | Under 75 g left |
| Dashed, "not set" | The spool's amount is not known yet |

On a Centauri Carbon, the levels go down only if the integration also has a G-code
proxy; the spool tracking guide below explains why.

Tap a chip to open its remaining-filament sensor. The *Loaded* chip shows the
grams left on the active spool. Without these sensors, the chips show only
colour and name. The figures are estimates; the fork's
[spool tracking guide][spool-docs] explains how they are worked out and how to
set a spool from its weight.

### Confirmations

By default the card asks before anything that could wreck a running print:
`pause_print`, `resume_print`, `stop_print` and the four homing buttons. Cancel
is focused when the dialog opens, so a stray Enter dismisses it.

<p align="center">
  <img src="https://raw.githubusercontent.com/nict41/HACS-Elegoo-Card/main/docs/images/card-confirm-dark.png" alt="The card asking for confirmation before stopping a print" width="300">
</p>

```yaml
confirm_actions: false                        # never ask
confirm_actions: [stop_print]                 # only ask before stopping
confirm_actions: [stop_print, target_nozzle_temp, print_speed]
```

Any [control key](docs/entities.md#recognised-keys) can be listed, including the fans, the chamber
light and the speed and temperature inputs. Cancelling an input puts it back to
the printer's actual value.

### Fully specified example

```yaml
type: custom:elegoo-printer-card
device_id: 1f9a0c3b7d2e4f5a6b8c9d0e1f2a3b4c
name: Workshop Centauri
show_camera: printing
confirm_actions: [stop_print]
show_filament: false
```

### Overriding individual entities

The card works out which entity backs each integration key by itself. If you
have renamed something, or a future integration release moves a key, you can
pin any of them explicitly. Keys not listed are still resolved automatically.

```yaml
type: custom:elegoo-printer-card
device_id: 1f9a0c3b7d2e4f5a6b8c9d0e1f2a3b4c
entities:
  nozzle_temp: sensor.my_printer_hotend
  chamber_camera: camera.workshop_cam
```

The key names are the integration's own, listed under
[Recognised keys](docs/entities.md#recognised-keys).

## Troubleshooting

**"No elegoo_printer devices were found"** — the integration is not installed or
has no configured printers. Check **Settings → Devices & services**.

**A row or control is missing.** That entity does not exist for your printer
model, or it is currently `unavailable`. The pause/resume/stop buttons are gated
by the integration itself; the card disables them rather than guessing when they
apply. Resin printers have no nozzle/bed, V1/MQTT printers have no homing
buttons, and the Canvas slots exist only on a Centauri Carbon 2, or on a Centauri
Carbon with **Canvas/AMS installed** turned on in the integration's options.

**Pressing *Show camera* reports "Camera unavailable".** The printer allows
only a limited number of simultaneous video viewers. If the card says it is
serving *n of n* streams, close another viewer (the Elegoo app, a browser tab,
another dashboard) and press *Try again*. The card tries the live stream first
and falls back to a single still frame before reporting failure.

**There is no camera.** That is the default — set `show_camera` to `printing`
or `always`, or press *Show camera* on the card.

**The camera area disappeared.** The card hides the media area if the image
fails to load, so an offline camera does not leave a broken image behind. It
retries when the proxy token next rotates.

**Something resolved to the wrong entity.** Pin it with an `entities` override
and please [open an issue][issues] so the lookup table can be fixed.

## Updating and removing

HACS shows new versions under **Settings**. After an update, reload your browser.

To remove the card, delete it from your dashboards first, then open **Elegoo Printer Card** in HACS
and choose **⋮ → Remove**. If you installed it by hand, delete the file and its
resource instead.

## Documentation

- [How entities are found](docs/entities.md), with every key the card knows
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md): development, tests and releases

## Support

Found a bug or have an idea? [Open an issue][issues]. For problems with the
integration rather than the card, use the integration's own issue tracker.

## Credits

- [danielcherubini/elegoo-homeassistant][integration] — the integration that
  makes all of this possible.

This card is an independent community project. It is not affiliated with,
endorsed by, or supported by Elegoo or by the integration's authors. "Elegoo" is
a trademark of its owner and is used here only to say what the card works with.
The logo and artwork in this repository are original to this project.

## License

[MIT](LICENSE)

[integration]: https://github.com/danielcherubini/elegoo-homeassistant
[fork]: https://github.com/nict41/HACS-elegoo-integration
[spool-docs]: https://github.com/nict41/HACS-elegoo-integration/blob/main/docs/SPOOL_TRACKING.md
[issues]: https://github.com/nict41/HACS-Elegoo-Card/issues
[release-url]: https://github.com/nict41/HACS-Elegoo-Card/releases
