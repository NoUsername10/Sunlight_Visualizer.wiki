# Sunlight Visualizer User Manual

Welcome to the GitHub Wiki manual for **Sunlight Visualizer**, a Home Assistant custom integration and Lovelace card for visualizing sunlight on your house, roof, walls, solar panels, and power flow.

This wiki is intentionally more detailed than the README. It explains what each user-facing value means, when to change it, and how to use the sensors in dashboards and automations.

![Sunlight Visualizer overview](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/sensor-guide-overview.svg)

## Start Here

If you are installing for the first time:

1. Read [First Time Setup](First-Time-Setup).
2. Get the integration and card working with the default/simple settings.
3. Enable Shading Demand if you want blinds or awning automations.
4. Use the deeper pages only when you want to tune or understand a specific value.

## Quick Reading Paths

| User goal | Read these pages |
|---|---|
| I just want it working | [First Time Setup](First-Time-Setup), then [Troubleshooting](Troubleshooting) if needed. |
| I want blinds/awning automation | [First Time Setup](First-Time-Setup), then [Understanding Sunlight Values](Understanding-Sunlight-Values), then [Automation Examples](Automation-Examples). |
| I want solar/grid display | [First Time Setup](First-Time-Setup), then [Energy HUD and Power Flow](Energy-HUD-and-Power-Flow). |
| I need to fix wrong wall/roof direction | [Location and Orientation Setup](Location-and-Orientation-Setup), then [Troubleshooting](Troubleshooting). |

## Manual Pages

| Page | What it explains |
|---|---|
| [First Time Setup](First-Time-Setup) | The shortest GUI-first path from install to a working card and first useful automation. |
| [Installation and Quick Start](Installation-and-Quick-Start) | HACS install, adding the integration, adding the card, first checks. |
| [Location and Orientation Setup](Location-and-Orientation-Setup) | Home/zone location, house angle, compass presets, roof direction, tilt, update interval. |
| [Understanding Sunlight Values](Understanding-Sunlight-Values) | Wall alignment, wall sun angle, roof alignment, azimuth, elevation, and how to read them together. |
| [Sensors and Entities](Sensors-and-Entities) | Every integration-created sensor, number, select, switch, and service field. |
| [Radiation and Shading Sensors](Radiation-and-Shading-Sensors) | Optional Open-Meteo radiation sensors, shading demand, direct/total radiation, status values. |
| [Lovelace Card Manual](Lovelace-Card-Manual) | Card setup, visual editor settings, entity pickers, camera controls, visual behavior. |
| [Energy HUD and Power Flow](Energy-HUD-and-Power-Flow) | Solar/home/grid values, roof power, grid flow, powerline pulses, compact HUD behavior. |
| [Automation Examples](Automation-Examples) | Ready-to-adapt Home Assistant automations for blinds, awnings, HVAC, solar checks, and alerts. |
| [Troubleshooting](Troubleshooting) | Fix card loading, wrong direction, missing entities, radiation issues, performance, and upload mistakes. |
| [Upload to GitHub Wiki](Upload-to-GitHub-Wiki) | How to paste these local pages into the GitHub Wiki web editor. |

## What Sunlight Visualizer Creates

Sunlight Visualizer has two parts:

| Part | Purpose |
|---|---|
| Integration: `sunlight_visualizer` | Calculates sun position, wall alignment, roof alignment, optional radiation values, and configuration entities. |
| Lovelace card: Sunlight Visualizer | Shows a 2.5D house with sun, shadows, roof/wall values, optional solar power, grid flow, and Energy HUD. |

## Main Visual Guides

Use these diagrams as a quick visual reference for the main Sunlight Visualizer sensor groups.

### Sensor Overview

![Sensor overview](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/sensor-guide-overview.svg)

### Wall Sunlight Alignment

![Wall sunlight alignment](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/wall-sunlight-explained.svg)

### Wall Sun Angle

![Wall sun angle](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/wall-sun-angle-explained.svg)

### Radiation Types

![Radiation types](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/radiation-types-explained.svg)

### Shading Demand

![Shading demand](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/shading-demand-explained.svg)

### Roof Radiation

![Roof radiation](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/roof-radiation-explained.svg)

## Quick Facts

| Value | Default | Meaning |
|---|---:|---|
| Location source | Home Assistant | Uses your configured Home Assistant home location unless you choose a zone override. |
| House angle | `180` | Front wall direction in degrees. `0` means front faces north, `180` means front faces south. |
| Roof direction | `front` | The side where the roof slopes down. |
| Ceiling tilt | `10` | Roof or panel tilt angle in degrees. |
| Update interval | `10` min | How often the integration recalculates values. |
| Radiation sensors | Disabled | Optional Open-Meteo forecast radiation sensors. |
| Card picker entry | Sunlight Visualizer | Add the card from the dashboard card picker. |