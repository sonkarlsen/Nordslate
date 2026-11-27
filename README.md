# Nordslate

A calm Nordic theme for Home Assistant. **Daylight** is soft, warm stone grey with a faint touch of sunlight. **Evening** is muted dark sage. Both modes follow one rule: **amber lamplight means a device is on, and nothing else.** From across the room you can see which lamps are on, the same way you see lit windows from the road on a winter evening.

![Nordslate in Evening (dark) mode](docs/preview-evening.png)
![Nordslate in Daylight (light) mode](docs/preview-daylight.png)

*The images show the palette and are not screenshots of Home Assistant.*

## Features

- Light and dark mode in one theme. Choose **Auto** to follow your device.
- Text that reaches WCAG AA contrast (4.5:1) on every background, including both ends of the background gradient.
- State colours for lights, switches, climate, locks, covers, alarms, binary sensors, people and batteries. Heating and cooling differ in lightness as well as hue, so they stay distinct for colour-blind users.
- Ready for the popular custom cards: [Mushroom](https://github.com/piitaya/lovelace-mushroom), [Bubble Card](https://github.com/Clooos/Bubble-Card), [mini-media-player](https://github.com/kalkih/mini-media-player), [button-card](https://github.com/custom-cards/button-card) and [card-mod](https://github.com/thomasloven/lovelace-card-mod).
- Covers the new frontend tokens from 2025.5 to 2026.11: the core colour palettes, typography, form fields, switches, checkboxes and surfaces. Built-in buttons and links use Nordslate colours instead of Home Assistant blue, and you won't get white input fields in dark mode.
- An optional font, Schibsted Grotesk, packed into one file so it loads without internet.

## Installation

### Marketplace (recommended)

Home Assistant 2026.11 and newer has the Marketplace built in (it replaced HACS).

1. Go to **Settings > Marketplace**.
2. Search for **Nordslate**. If it isn't listed yet, choose **Add from link** and paste `https://github.com/sonkarlsen/Nordslate`. Select **Theme** if you're asked for the type.
3. Install it.
4. Open your **profile**, set **Theme** to *Nordslate* and **Mode** to *Auto*.

On older versions with HACS installed, add the repository as a custom repository of type **Theme** instead.

Themes need this in `configuration.yaml`. Home Assistant normally adds it for you:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

### Manual

Copy `themes/nordslate.yaml` to `/config/themes/` and run the **Reload themes** action (`frontend.reload_themes`).

## The font (optional)

Nordslate uses [Schibsted Grotesk](https://github.com/schibsted/schibsted-grotesk). If it isn't installed, the theme falls back to your system font and everything still works.

A theme can only contain its theme file, so the font comes as a separate dashboard package: **[Nordslate Fonts](https://github.com/sonkarlsen/nordslate-fonts)**. It contains the font itself, so nothing is downloaded from the internet when the font loads.

1. Go to **Settings > Marketplace**, choose **Add from link** and paste `https://github.com/sonkarlsen/nordslate-fonts`. Select **Dashboard** if you're asked for the type.
2. Install it. The Marketplace adds it as a dashboard resource automatically.
3. Refresh the browser. In the companion app, use **Settings > Companion app > Debugging > Reset frontend cache**.

The font now loads on every dashboard. To use it on the Settings pages and in the sidebar too, add this to `configuration.yaml` and restart:

```yaml
frontend:
  extra_module_url:
    - /local/community/nordslate-fonts/nordslate-fonts.js
```

Prefer not to use the Marketplace? Copy `fonts/nordslate-fonts.js` from this repository to `/config/www/` and load it with `extra_module_url: - /local/nordslate-fonts.js` instead. The `fonts/woff2/` folder has the plain font files.

## Palette

| Role | Variable | Daylight | Evening | Used for |
| --- | --- | --- | --- | --- |
| Background | `nordslate-night` | `#ECE9E4` | `#171C19` | Page background |
| Surface | `nordslate-surface` | `#F6F4F0` | `#202723` | Cards and tiles that are off |
| Raised surface | `nordslate-surface-raised` | `#FCFBF9` | `#29312C` | Dialogs, menus and form fields |
| Text | `nordslate-ink` | `#2A2522` | `#E8ECE8` | Primary text |
| Secondary text | `nordslate-ink-muted` | `#5E5D5A` | `#A9B3AC` | Room names, units, times |
| Fjord | `nordslate-fjord` | `#4D6473` | `#AEBCC4` | Navigation, primary buttons, links, focus |
| Lamplight | `nordslate-lamplight` | `#E0B96E` | `#DDB673` | **Only** devices that are on |
| Text on lamplight | `nordslate-on-lamplight` | `#2B2112` | `#2B2112` | Text and icons on an amber fill |
| Lamplight as text | `nordslate-lamplight-text` | `#7A5300` | `#DDB673` | "On, 60 %" on a normal surface |
| Ember | `nordslate-ember` | `#8C4F37` | `#D99C7E` | Heating, warnings |
| Frost | `nordslate-frost` | `#3C657A` | `#9DBACB` | Cooling, air, water, windows |
| Moss | `nordslate-moss` | `#486650` | `#AECBA8` | All clear: locked, disarmed, home |
| Lingonberry | `nordslate-lingonberry` | `#9A3E4B` | `#E3989C` | Needs action now: smoke, leak, door open |

Every colour is also a CSS variable you can use in your own cards, for example `var(--nordslate-lamplight)`. `rgb-nordslate-lamplight` and `rgb-nordslate-fjord` hold the same colours as RGB values for use with `rgba()`.

## Custom cards

| Card | What Nordslate sets |
| --- | --- |
| Built-in tile, button, thermostat and badges | State colours, card shape, fonts, switches and form fields |
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | `mush-rgb-state-*` colours, chips and title colours, rounded controls. Keep `use_light_color` off to see lamplight. |
| [Bubble Card](https://github.com/Clooos/Bubble-Card) | Backgrounds, pop-ups, sub-buttons, select menus, climate states, radii. `bubble-accent-color` and `bubble-light-color` are lamplight. |
| [mini-media-player](https://github.com/kalkih/mini-media-player) | Base, accent, icon and button colours |
| [button-card](https://github.com/custom-cards/button-card) | Uses the theme through `paper-item-icon-color`, `paper-item-icon-active-color` and the state colours |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | Optional: fills tile cards of lights, switches and input booleans with lamplight while they're on |

### Lamplight tiles with card-mod

Built-in tile cards only colour the icon when a light is on. With card-mod installed, Nordslate fills the whole tile with lamplight, which you can see in the preview images. It applies to tile cards for `light`, `switch` and `input_boolean`, and needs no changes to your dashboards.

To turn it off, remove the `card-mod-theme` and `card-mod-card` lines from `themes/nordslate.yaml`. Installing through the Marketplace overwrites your edit on the next update, so in that case copy the theme under a new name first.

### Bubble Card pop-ups

Nordslate gives pop-ups the page background (`bubble-pop-up-main-background-color`), so the cards inside stand out the same way they do on the dashboard. This takes priority over the `bg_color` and `bg_opacity` options of a single pop-up. To use those options instead, remove `bubble-pop-up-main-background-color` from the theme.

In dark mode, Bubble Card buttons that are on use a deeper amber (`nordslate-lamplight-deep`). Bubble Card keeps the normal text colour on its fills, and light text isn't readable on the bright lamplight.

### RGB lights in Bubble Card

Nordslate sets `bubble-light-color` to lamplight, so all lights glow amber when on, even colour bulbs. That keeps the dashboard calm. To show each bulb's own colour, remove `bubble-light-color` and `bubble-light-white-color` from the theme.

## Examples

The `examples/` folder has ready-to-paste YAML:

- `tile-dashboard.yaml`: a sections dashboard with built-in cards only
- `mushroom.yaml`: Mushroom light, climate and lock cards
- `bubble-card.yaml`: a Bubble Card pop-up with a light slider, a switch and climate

Replace the entity IDs with your own.

## Compatibility

- Home Assistant 2025.5 or newer. The switch and checkbox colours need 2026.5 or newer. Older versions show the default switches.
- The theme variables are written for the 2026.11 frontend.
- Home Assistant renames internal theme variables from time to time. If something looks wrong after an update, [open an issue](../../issues) with a screenshot.

## License

The theme is MIT licensed. Schibsted Grotesk is © The Schibsted Grotesk Project Authors, licensed under the [SIL Open Font License 1.1](fonts/OFL.txt).
