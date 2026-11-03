# Installation and Quick Start

This page gets Sunlight Visualizer installed, loaded, and visible in a Home Assistant dashboard.

![Card examples](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/house-day.png)

## Recommended Install: HACS

1. Open Home Assistant.
2. Go to **HACS**.
3. Add or find **Sunlight Visualizer** as an **Integration**.
4. Install it.
5. Restart Home Assistant.
6. Go to **Settings > Devices & Services > Add Integration**.
7. Search for **Sunlight Visualizer**.
8. Complete the setup form.

## Add The Lovelace Card

1. Open a dashboard.
2. Select **Edit dashboard**.
3. Select **Add card**.
4. Choose **Sunlight Visualizer** if it appears in the card picker.
5. Save the dashboard.

If the card does not appear in the picker, check the resource and browser cache steps in [Troubleshooting](Troubleshooting).

## Card Resource

The integration serves the card resource at:

```text
/sunlight_visualizer/sunlight-visualizer-card.js
```

Normally this is registered automatically. If your dashboard cannot load the card, add the resource manually:

| Field | Value |
|---|---|
| URL | `/sunlight_visualizer/sunlight-visualizer-card.js` |
| Type | `module` |

## First Setup Values

During setup, focus on these values first:

| Value | Default | What to enter |
|---|---:|---|
| Location source | Home Assistant | Leave as default unless you want to calculate for another zone. |
| House direction | `S` / `180` deg default | Direction your front door/front wall faces. |
| Roof direction | `front` | Which side the roof slopes down toward. |
| Ceiling tilt | `10` deg | Roof or solar-panel tilt. |
| Update interval | `10` minutes | Keep default unless you need faster/slower updates. |
| Radiation sensors | Off | Enable only if you want Open-Meteo radiation and shading demand sensors. |

For full explanations, see [Location and Orientation Setup](Location-and-Orientation-Setup).

## Manual Install Backup

Use this only if HACS is not available:

1. Copy `custom_components/sunlight_visualizer` into your Home Assistant config folder:

```text
/config/custom_components/sunlight_visualizer
```

2. Restart Home Assistant.
3. Add **Sunlight Visualizer** from **Settings > Devices & Services**.
4. Add the Lovelace card from the dashboard card picker.

## First Checks After Install

After setup, check these in Home Assistant:

| Check | Expected result |
|---|---|
| Integration exists | **Settings > Devices & Services** shows Sunlight Visualizer. |
| Sensors exist | Entity list contains wall/roof sun alignment sensors. |
| Card loads | Automatic mode shows the 3D loading screen and then the GLB house when supported, or safely shows the complete 2.5D house when 3D is unavailable. |
| Location looks right | `Sun Coordinates` shows the active latitude/longitude source. |
| Values update | Sun angle/alignment values change through the day. |

To explore today's sun and shadows, open **Sun and shadow preview** with the clock button in the card. Drag the five-minute slider, then select **Now** to restore live visuals. This preview leaves the Home Assistant sensor values unchanged. See the [card manual](Lovelace-Card-Manual#sun-and-shadow-preview) for details.

If something does not look right, go to [Troubleshooting](Troubleshooting).

## Choose A Renderer

The card editor provides three renderer choices:

| Renderer | Behavior |
|---|---|
| Automatic | Default. Tests WebGL, loads the bundled GLB house, and safely falls back to the complete 2.5D scene if 3D is unavailable. |
| 2.5D | Uses only the SVG scene. It does not create a WebGL context or download the GLB model. |
| 3D | Uses the GLB/WebGL scene. It still falls back to 2.5D if renderer creation, context creation, or model loading fails. |

Automatic and 3D show a real loading state while preparing the renderer and model. The card does not draw the SVG house underneath this loading screen, so it does not flash from one renderer to another.

Cards without an explicit renderer selection use **Automatic**. Select **2.5D** manually if you prefer the previous SVG presentation.
