# Sunlight Visualizer User Manual

Welcome to the GitHub Wiki manual for **Sunlight Visualizer**, a Home Assistant custom integration and Lovelace card for visualizing sunlight on your house, roof, walls, solar panels, and power flow.

This wiki is intentionally more detailed than the README. It explains what each user-facing value means, when to change it, and how to use the sensors in dashboards and automations.

![Sunlight Visualizer overview](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/sensor-guide-overview.svg)

## Start Here

If you are installing for the first time:

1. Read [Installation and Quick Start](Installation-and-Quick-Start).
2. Set your house direction, roof direction, and location in [Location and Orientation Setup](Location-and-Orientation-Setup).
3. Learn the main sensor values in [Understanding Sunlight Values](Understanding-Sunlight-Values).
4. Add and tune the card with [Lovelace Card Manual](Lovelace-Card-Manual).
5. Build automations from [Automation Examples](Automation-Examples).

## Manual Pages

| Page | What it explains |
|---|---|
| [Installation and Quick Start](Installation-and-Quick-Start) | HACS install, adding the integration, adding the card, first checks. |
| [Location and Orientation Setup](Location-and-Orientation-Setup) | Home/zone location, house angle, compass presets, roof direction, tilt, update interval. |
| [Understanding Sunlight Values](Understanding-Sunlight-Values) | Wall alignment, wall sun angle, roof alignment, azimuth, elevation, and how to read them together. |
| [Sensors and Entities](Sensors-and-Entities) | Every integration-created sensor, number, select, switch, and service field. |
| [Radiation and Shading Sensors](Radiation-and-Shading-Sensors) | Optional Open-Meteo radiation sensors, shading demand, direct/total radiation, status values. |
| [Lovelace Card Manual](Lovelace-Card-Manual) | Card setup, GUI editor, YAML basics, entity binding, camera controls, visual behavior. |
| [Energy HUD and Power Flow](Energy-HUD-and-Power-Flow) | Solar/home/grid values, roof power, grid flow, powerline pulses, compact HUD behavior. |
| [Automation Examples](Automation-Examples) | Ready-to-adapt Home Assistant automations for blinds, awnings, HVAC, solar checks, and alerts. |
| [Advanced YAML Reference](Advanced-YAML-Reference) | Advanced card keys grouped by behavior, with defaults and usage notes. |
| [Troubleshooting](Troubleshooting) | Fix card loading, wrong direction, missing entities, radiation issues, performance, and upload mistakes. |
| [Upload to GitHub Wiki](Upload-to-GitHub-Wiki) | How to paste these local pages into the GitHub Wiki web editor. |

## What Sunlight Visualizer Creates

Sunlight Visualizer has two parts:

| Part | Purpose |
|---|---|
| Integration: `sunlight_visualizer` | Calculates sun position, wall alignment, roof alignment, optional radiation values, and configuration entities. |
| Lovelace card: `custom:sunlight-visualizer-card` | Shows a 2.5D house with sun, shadows, roof/wall values, optional solar power, grid flow, and Energy HUD. |

## Main Visual Guides

These SVG diagrams are used throughout the manual:

| Guide | Link |
|---|---|
| Sensor overview | ![Sensor overview](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/sensor-guide-overview.svg) |
| Wall sunlight alignment | ![Wall sunlight](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/wall-sunlight-explained.svg) |
| Wall sun angle | ![Wall sun angle](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/wall-sun-angle-explained.svg) |
| Radiation types | ![Radiation types](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/radiation-types-explained.svg) |
| Shading demand | ![Shading demand](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/shading-demand-explained.svg) |
| Roof radiation | ![Roof radiation](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/roof-radiation-explained.svg) |

## Quick Facts

| Value | Default | Meaning |
|---|---:|---|
| Location source | Home Assistant | Uses your configured Home Assistant home location unless you choose a zone override. |
| House angle | `180` | Front wall direction in degrees. `0` means front faces north, `180` means front faces south. |
| Roof direction | `front` | The side where the roof slopes down. |
| Ceiling tilt | `10` | Roof or panel tilt angle in degrees. |
| Update interval | `10` min | How often the integration recalculates values. |
| Radiation sensors | Disabled | Optional Open-Meteo forecast radiation sensors. |
| Card type | `custom:sunlight-visualizer-card` | Lovelace card type. |

## Uploading This Manual

These files are designed to be pasted into the GitHub Wiki web editor. Image links use absolute raw GitHub URLs from the main repo, so you do not need to upload images separately.

See [Upload to GitHub Wiki](Upload-to-GitHub-Wiki) for the recommended upload order and page titles.
