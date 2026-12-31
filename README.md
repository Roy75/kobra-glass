<p align="center">
  <img src="images/banner.jpg" alt="Kobra Glass, a frosted glass phone dashboard for Home Assistant">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Roy75/kobra-glass?color=blue" alt="License: MIT"></a>
  <a href="https://ko-fi.com/roy75ha"><img src="https://img.shields.io/badge/Ko--fi-Support-ff5e5b?logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>
</p>

A phone-first Home Assistant dashboard inspired by the iOS Weather app: a blue-grey gradient, frosted glass blocks, white text and warm orange accents, with animated weather behind a big clock. Everything lives on a single page.

## What you get

This is the starter dashboard from [`dashboard.yaml`](dashboard.yaml), shown with example data. It follows the weather and turns dark after sunset.

| Day | Night | Living room pop-up |
| :---: | :---: | :---: |
| <img src="images/home-day.jpg" width="270" alt="Start page during the day"> | <img src="images/home-night.jpg" width="270" alt="Start page at night"> | <img src="images/living-room.jpg" width="270" alt="Living room pop-up"> |

## Live weather

The scene behind the clock follows your weather entity: sun, moon and stars, clouds, rain, snow, fog and lightning.

| Partly cloudy | Rain | Snow |
| :---: | :---: | :---: |
| <img src="images/weather-sun.webp" width="270" alt="Clouds drifting past the sun"> | <img src="images/weather-rain.webp" width="270" alt="Animated rain"> | <img src="images/weather-snow.webp" width="270" alt="Animated snow at night"> |

<p align="center">
  <a href="https://youtube.com/shorts/0J3ys6CCReg"><img src="images/video-weather.jpg" width="560" alt="Watch the video on YouTube"></a><br>
  <em>30 seconds, in Dutch</em>
</p>

## What you can build with it

These pop-ups come from the author's own dashboard (in Dutch). They are not included, but show how far you can take the same style.

| Gas and heating | Climate | Home battery and solar |
| :---: | :---: | :---: |
| <img src="images/full-gas.jpg" width="270" alt="Gas and heating"> | <img src="images/full-climate.jpg" width="270" alt="Climate"> | <img src="images/full-home-battery.jpg" width="270" alt="Home battery and solar"> |

| Water | Server | Appliances |
| :---: | :---: | :---: |
| <img src="images/full-water.jpg" width="270" alt="Water usage"> | <img src="images/full-server.jpg" width="270" alt="Server"> | <img src="images/full-appliances.jpg" width="270" alt="Appliances"> |

## Features

- **Live weather scene**: sun, moon and stars, drifting clouds, rain, snow, fog and lightning, animated in CSS behind the clock and driven by your weather entity
- **Day and night mode**: the background and glass darken automatically after sunset (`sun.sun`)
- **Personal greeting**: "Good morning, Alex." using the name of the logged-in user
- **Swipeable notifications**: one-line messages with a glowing status dot
- **Widget-style tiles**: title, big value and subtitle; the icon turns orange when the tile is active
- **Room pop-ups**: full-screen bubble-card pop-ups in the same glass style, opened by `#hash` links
- **Bottom navigation bar**: glass buttons with badges, docked under the content
- **Reusable templates**: `glass_tile` and `glass_notice` keep every card consistent

## How it works

The whole dashboard is **one view**. That view holds:

1. **One main glass card** (`custom:mod-card` around a `vertical-stack`) with the header, notifications, tiles and navbar inside it.
2. **Pop-ups** (`custom:bubble-card` with `card_type: pop-up`). They stay hidden until you navigate to their hash, such as `#living-room`. Add as many as you like, one per room or topic.

Styling is done in three places:

| Where | What |
| --- | --- |
| `button_card_templates` | The look of tiles (`glass_tile`) and notifications (`glass_notice`) |
| `card_mod` on the main card | The frosted-glass container and the night-time version |
| `styles` on each pop-up | Pop-up background, header bar and close button |

### Color palette

| Role | Value |
| --- | --- |
| Background (day) | `linear-gradient(175deg, #93a2b6, #75849b, #586680)` |
| Background (night) | `linear-gradient(175deg, #3a4456, #2c3546, #1e2534)` |
| Glass tile | `rgba(72,86,110,0.42)` with `blur(14px)` |
| Border | `rgba(255,255,255,0.10)` |
| Text | `#ffffff` / `rgba(255,255,255,0.85)` |
| Accent | `#f0a64a` (active) / `#e0952e` (dots and badges) |

## Requirements

Install these frontend cards through [HACS](https://hacs.xyz):

| Card | Used for |
| --- | --- |
| [button-card](https://github.com/custom-cards/button-card) | Header, tiles, notifications |
| [Bubble Card](https://github.com/Clooos/Bubble-Card) | Room pop-ups |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | Glass styling and `mod-card` |
| [Swipe Card](https://github.com/bramkragten/swipe-card) | Notification carousel |
| [Navbar Card](https://github.com/joseluis9595/lovelace-navbar-card) | Bottom navigation |
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | Light cards inside the pop-ups |

You also need:

- The **Time & Date** integration, for `sensor.time` and `sensor.date`
- A **weather** entity, for example from Met.no or Buienradar

## Installation

1. Install the cards listed above and refresh your browser.
2. Go to **Settings → Dashboards → Add dashboard → New dashboard from scratch** and give it a name, for example "Mobile".
3. Open the dashboard and choose **⋮ → Edit dashboard → ⋮ → Raw configuration editor**.
4. Paste the contents of [`dashboard.yaml`](dashboard.yaml) and save. Home Assistant will warn that comments are not stored; click **OK**.
5. Replace the example entity IDs with your own (see below).
6. Optional: set it as your default dashboard under **Profile → Dashboard**.

### Entities to replace

| Example entity | Replace with |
| --- | --- |
| `weather.home` | Your weather entity |
| `climate.living_room` | Your thermostat |
| `person.me`, `person.partner` | Your person entities |
| `light.living_room_ceiling`, `light.living_room_lamp`, `light.kitchen` | Your lights |
| `sensor.power_consumption` | Your power sensor (W) |
| `sensor.daily_water`, `sensor.daily_gas` | Daily usage sensors, or remove those notifications |
| `sensor.living_room_temperature` | A room temperature sensor |
| `switch.tv`, `media_player.living_room` | Your TV and speaker |

## Customization

### Add a tile

```yaml
- type: custom:button-card
  template: glass_tile
  entity: sensor.outdoor_temperature
  icon: mdi:thermometer
  variables:
    title: Outside
    value: "[[[ return entity.state + '°'; ]]]"
    sub: Garden sensor
    active: "[[[ return parseFloat(entity.state) > 25; ]]]"
```

### Add a notification

```yaml
- type: custom:button-card
  template: glass_notice
  entity: binary_sensor.front_door
  variables:
    color: "#e05a4f"
    text: "[[[ return entity.state === 'on' ? 'The front door is open.' : 'The front door is closed.'; ]]]"
```

### Add a room pop-up

Copy the `#living-room` pop-up at the bottom of `dashboard.yaml`, change `hash`, `name`, `icon` and the cards inside, then link to it from a tile or the navbar:

```yaml
tap_action:
  action: navigate
  navigation_path: "#bedroom"
```

## Tips

- **Hide the header and sidebar** on your phone with [Kiosk Mode](https://github.com/NemesisRE/kiosk-mode) for a true app feel.
- **Day/night switch** uses `sun.sun`. To test the night look during the day, temporarily change `below_horizon` to `above_horizon` in the main card's `card_mod`.
- **Performance**: the weather animation is pure CSS and light, but on older phones you can remove the `wx` custom field from the header.

## Credits

Made by [Roy75](https://github.com/Roy75). Also check out [Kobra Black](https://github.com/Roy75/kobra-black), a true black theme for Home Assistant, and my [Home Assistant automations](https://github.com/Roy75/home-assistant-automations) (in Dutch). Built on the excellent work of the authors of the cards listed above.

## License

MIT. See [LICENSE](LICENSE).

## Support

If you like this dashboard:

- Give this repository a ⭐
- [Buy me a coffee on Ko-fi](https://ko-fi.com/roy75ha)
