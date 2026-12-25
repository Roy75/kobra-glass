<p align="center">
  <img src="images/logo.png" width="120" alt="Kobra Smart Home logo">
</p>

# Kobra Glass

A phone-first Home Assistant dashboard inspired by the iOS Weather app: a blue-grey gradient, frosted-glass blocks, white text and warm orange accents. Animated weather in the header, a big clock, a personal greeting, swipeable notifications, widget-style tiles and room pop-ups, all on a single page.

<p align="center">
  <img src="images/home-day.jpg" width="32%" alt="Start page during the day">
  <img src="images/home-night.jpg" width="32%" alt="Start page after sunset">
  <img src="images/home-night-rain.jpg" width="32%" alt="Start page with rain animation">
</p>

> The screenshots show the author's full dashboard (in Dutch). The starter configuration in this repo contains the core layout and one example pop-up, so you can build your own pop-ups in the same style.

## Gallery

### Start page

| Rooms (day) | Rooms (night) | Living room |
| :---: | :---: | :---: |
| <img src="images/rooms-day.jpg" width="250"> | <img src="images/rooms-night.jpg" width="250"> | <img src="images/popup-living-room.jpg" width="250"> |

### Climate and weather

| Weather | Weather details | Weather (night) |
| :---: | :---: | :---: |
| <img src="images/popup-weather.jpg" width="250"> | <img src="images/popup-weather-details.jpg" width="250"> | <img src="images/popup-weather-night.jpg" width="250"> |

| Climate | Covers | Security |
| :---: | :---: | :---: |
| <img src="images/popup-climate.jpg" width="250"> | <img src="images/popup-covers.jpg" width="250"> | <img src="images/popup-security.jpg" width="250"> |

### Energy and utilities

| Home battery and solar | Gas and heating | Water |
| :---: | :---: | :---: |
| <img src="images/popup-home-battery.jpg" width="250"> | <img src="images/popup-gas.jpg" width="250"> | <img src="images/popup-water.jpg" width="250"> |

### Media and fuel

| Sonos | Radio stations | Fuel prices |
| :---: | :---: | :---: |
| <img src="images/popup-sonos.jpg" width="250"> | <img src="images/popup-radio.jpg" width="250"> | <img src="images/popup-fuel.jpg" width="250"> |

### Homelab and more

| Server | UPS | Appliances |
| :---: | :---: | :---: |
| <img src="images/popup-server.jpg" width="250"> | <img src="images/popup-ups.jpg" width="250"> | <img src="images/popup-appliances.jpg" width="250"> |

| Waste calendar |  |  |
| :---: | :---: | :---: |
| <img src="images/popup-waste.jpg" width="250"> |  |  |

## Features

- **Live weather scene**: sun, moon and stars, drifting clouds, rain, snow, fog and lightning, animated in CSS behind the clock and driven by your weather entity
- **Day and night mode**: the background and glass darken automatically after sunset (`sun.sun`)
- **Personal greeting**: "Good morning, Roy." using the name of the logged-in user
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

Made by [Roy75](https://github.com/Roy75). Also check out [Kobra Black](https://github.com/Roy75/Kobra), a true black theme for Home Assistant. Built on the excellent work of the authors of the cards listed above.

## License

MIT. See [LICENSE](LICENSE).

## Support

If you like this dashboard:

- Give this repository a ⭐
- [Buy me a coffee on Ko-fi](https://ko-fi.com/roy75ha)
