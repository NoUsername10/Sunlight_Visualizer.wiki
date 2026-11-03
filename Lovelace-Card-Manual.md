# Lovelace Card Manual

The Lovelace card renders the Sunlight Visualizer house, sun, shadows, roof/wall values, camera controls, optional roof power, grid flow, and Energy HUD. It provides a complete SVG 2.5D renderer and a full GLB/WebGL 3D renderer.

This page assumes users configure the card through the Home Assistant dashboard GUI and the card visual editor.

![Visual card configuration](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/visual-card-configuration-1.png)

## Add The Card

1. Open your Home Assistant dashboard.
2. Select **Edit dashboard**.
3. Select **Add card**.
4. Search for **Sunlight Visualizer**.
5. Select the card.
6. Review the visual editor settings.
7. Save the card.

If the card is not listed, see [Troubleshooting](Troubleshooting).

## Auto-Binding

The card is designed to find the Sunlight Visualizer integration entities automatically. In normal use, you do not need to choose wall or roof sensors manually.

| Behavior | Meaning |
|---|---|
| Automatic entity binding | The card finds entities created by the integration. |
| Integration settings preferred | House angle, roof direction, roof tilt, saved camera view, and power settings can come from the integration. |
| Manual correction | If a value is missing or wrong, use the card visual editor entity pickers where available. |

## Visual Editor Sections

The exact editor layout may change between releases, but these are the main settings users should expect.

| Section | What it controls |
|---|---|
| Size | Card width, responsive scaling, and dashboard fit. |
| Renderer | Automatic, strict 2.5D, or full 3D rendering. |
| Orientation | House direction, roof direction, roof tilt, and fixed-sun behavior. |
| Surface % labels | Which sensor values are painted onto the wall and roof surfaces. |
| Power | Roof power sensor, grid flow sensor, car charger sensor, and invert switches. |
| Energy HUD | HUD visibility, compact behavior, roof alignment display, opacity. |
| Auto-rotate | Default auto-rotate speed. |
| Camera | Save and restore the current view. |
| 3D weather | Optional weather strength and test controls for the GLB scene. |

![Visual card configuration page 2](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/visual-card-configuration-2.png)

## Renderer Settings

Cards without an explicit renderer selection use **Automatic**.

| GUI setting | Default | Meaning |
|---|---:|---|
| Renderer | `Automatic` | Chooses between the complete SVG 2.5D scene and the full GLB/WebGL 3D scene. |

Renderer behavior:

| Option | What the card does |
|---|---|
| Automatic | Tests WebGL and loads the bundled GLB model. If renderer creation, WebGL context creation, or model loading fails, the whole card safely switches to 2.5D. |
| 2.5D | Creates no Three.js renderer or WebGL context and does not request the GLB model. |
| 3D | Creates no hidden SVG house. It uses the full GLB scene but still falls back safely if 3D cannot initialize. |

Automatic and 3D display a dedicated loading screen while preparing the renderer and model. Download percentage is shown when the server provides the total size; otherwise the progress bar is indeterminate. The SVG house is not rendered underneath the loading screen.

Select **2.5D** manually if you prefer the previous SVG presentation.

## Size Settings

| GUI setting | Default | Meaning | When to change |
|---|---:|---|---|
| Card width | `450` px | Base card width. | Use when dashboard layout needs a smaller or larger card. |
| Card height | `450` px | Base card height. | Use with card width to keep the house scene square. |
| Auto-scale width | On | Downscales the card to fit narrow columns. | Leave on for phones, tablets, and responsive dashboards. |

## Camera Controls

The card includes on-card camera controls.

| Control | Meaning |
|---|---|
| Horizontal rotate | Turns the scene around the house. |
| Vertical rotate | Tilts the camera up/down. |
| Stop | Stops auto-rotate. |
| Save view | Stores the current camera view in integration-backed number entities when available. |
| Restore view | Restores the saved/default camera view. |
| Double tap card | Starts auto-rotate. |
| Single tap during auto-rotate | Stops auto-rotate. |

The camera controls fade after a short idle period and reappear when you interact with the card. The clock button stays visible while the sun and shadow preview is open.

## Sun and Shadow Preview

Select the clock button to open **Sun and shadow preview**. The slider covers today from 00:00 to 24:00 in five-minute steps and opens at the current local time. Moving it previews the sun position, scene lighting and shadows in both 3D and 2.5D. The wall and roof signs show **Sun Alignment · Preview** for the selected time.

The preview uses today's sun profile already supplied with the normal integration data. Opening and moving the slider do not request weather, history, or other network data. Home Assistant sensor states remain live and unchanged. The preview does not estimate weather effects, radiation, or Shading Demand for the selected time.

Select **Now** to restore the live scene while leaving the panel open. Select the clock button again to close the panel and return to live mode. The clock remains visible while the panel is open; the other camera controls can still fade when idle.

Related integration entities:

| Entity | Default | Range | Meaning |
|---|---:|---|---|
| House Camera Rotation H | `225` deg | `0` to `359` | Saved horizontal card view. |
| House Camera Rotation V | `35` deg | `0` to `90` | Saved vertical card view. |

## Orientation Settings

Most orientation values should be set in the integration options first. The card then reads those values automatically.

| GUI setting | Default | Meaning |
|---|---:|---|
| House direction / House angle | `180` deg in integration | Direction the front wall faces. |
| Roof direction | `front` | Side where the roof slopes down, relative to the front wall. The bundled 3D roof and panels follow this direction. |
| Ceiling / roof tilt | `10` deg in integration | Roof or solar-panel tilt for calculations. The bundled 3D roof follows it visually up to 75°. |
| Fixed sun position | Off | Keeps sun azimuth visually fixed and rotates the scene instead. |
| Fixed sun azimuth | `225` deg | Visual sun direction for fixed-sun mode. |

For detailed setup guidance, see [Location and Orientation Setup](Location-and-Orientation-Setup).

## Surface Percent Label Settings

Surface percent labels control which values are painted directly onto the walls and roof in the card.

| GUI setting | Default | Options | Meaning | When to change |
|---|---:|---|---|---|
| Wall % source | `Automatic` | `Automatic`, `Sun Alignment`, `Shading Demand` | Chooses which wall percentage is shown on each wall. | Use `Automatic` for most dashboards. |
| Roof % source | `Roof Sun Alignment` | `Roof Sun Alignment`, `Roof Radiation Percentage`, `Roof Sunlight Alignment Percentage` | Chooses which roof percentage is shown on the roof. | Change when you want radiation-based or daily-peak roof context. |

Wall % source behavior:

| Option | What the card shows | Best for |
|---|---|---|
| Automatic | Shading Demand when all Open-Meteo wall shading sensors are available; otherwise Sun Alignment. | Most users, especially comfort dashboards. |
| Sun Alignment | Geometric wall alignment with the sun. | Simple sunlight visualization without Open-Meteo radiation. |
| Shading Demand | Comfort-oriented direct-sun shading need. | Blinds, awnings, and glare-focused dashboards. |

Roof % source behavior:

| Option | What the card shows | Best for |
|---|---|---|
| Roof Sun Alignment | Current geometric roof alignment. | Simple solar/roof visualization. |
| Roof Radiation Percentage | Open-Meteo radiation on the roof as a percent of today's roof radiation peak. | Weather-aware roof/heat dashboards. |
| Roof Sunlight Alignment Percentage | Current roof alignment compared with today's best possible roof alignment. | Solar timing and daily peak context. |

If Open-Meteo radiation sensors are disabled, leave Wall % source on `Automatic`; the card will fall back to Sun Alignment.

## Power Settings

| GUI setting | Default | Meaning | When to change |
|---|---:|---|---|
| Roof power sensor | None | Power sensor displayed below the roof percent label. | Select your solar production sensor. |
| Enable roof power label | Off | Shows/hides roof power on the roof. | Enable for solar dashboards. |
| Invert roof power | Off | Makes negative production values display as positive production. | Enable if your solar sensor reports production as negative. |
| Grid flow sensor | None | Power sensor for grid import/export. | Select your grid power sensor. |
| Invert grid flow | Off | Reverses import/export direction. | Enable if power flow direction looks backwards. |
| Car charger sensor | None | Optional EV charger power sensor. | Select your EV charger power sensor if available. |

The card expects power sensors for roof, grid, and charger values.

## Energy HUD Settings

| GUI setting | Default | Meaning |
|---|---:|---|
| Energy HUD enabled | On | Shows Solar/Home/Grid overlay. |
| Auto compact | On | Uses a smaller HUD on smaller cards. |
| Show roof alignment | On | Includes roof alignment in the HUD. |
| Opacity | `0.45` | HUD background visibility. |

See [Energy HUD and Power Flow](Energy-HUD-and-Power-Flow).

## Auto-Rotate Settings

| GUI setting | Default | Meaning |
|---|---:|---|
| Auto-rotate speed | `25` deg/sec | Rotation speed when auto-rotate is active. |

Recommended values:

| Feel | Speed |
|---|---:|
| Slow showcase | `8` to `15` deg/sec |
| Normal | `20` to `25` deg/sec |
| Fast check | `30` to `45` deg/sec |

## Optional 3D Weather

3D weather is a separate visual add-on for the GLB renderer. First enable **3D weather visuals** in the integration options, then choose the visual strength in the card editor.

| GUI setting | Default | Meaning |
|---|---:|---|
| 3D weather visuals | `Automatic` | Adapts cloud, rain, snow, fog, wind-gust leaf, and lightning effects to current Open-Meteo weather. |
| Weather test controls | Off | Temporarily overrides individual effects for visual testing before deployment. |

The weather effects do not alter the 2.5D renderer. Selecting 2.5D or disabling the integration weather option leaves the core sunlight visualization unchanged.

## Practical GUI Setups

### Simple Sunlight Card

Use the default card picker entry and leave all editor values unchanged.

Best for:

| Use case | Why |
|---|---|
| First install | Confirms the integration and card are working. |
| Basic dashboards | Shows walls, roof, sun, and shadows without extra setup. |

### Solar Dashboard Card

In the visual editor:

| Setting | Value |
|---|---|
| Roof power sensor | Your solar production power sensor |
| Enable roof power label | On |
| Invert roof power | On only if production is negative |
| Energy HUD enabled | On |
| Show roof alignment | On |

### Grid Flow Card

In the visual editor:

| Setting | Value |
|---|---|
| Grid flow sensor | Your grid import/export power sensor |
| Invert grid flow | Toggle if direction is backwards |
| Powerline | On |
| Powerline pulse | On |
| Energy HUD enabled | On |

### Comfort And Shading Card

Use this when you want the walls to show values that are useful for blinds, awnings, or glare decisions.

| Setting | Value |
|---|---|
| Wall % source | `Automatic` |
| Open-Meteo radiation sensors | Enabled in integration options |
| Energy HUD enabled | Optional |

With this setup, the wall labels use Shading Demand when the Open-Meteo wall shading sensors are available. If they are not available, the card automatically falls back to Sun Alignment.

### Fixed Sun View

In the integration options or card editor:

| Setting | Value |
|---|---|
| Fixed sun position | On |
| Fixed sun azimuth | Choose the preferred visual direction, often `225` deg |

## When Something Looks Wrong

| Symptom | First place to check |
|---|---|
| Wrong wall is lit | House direction / house angle. |
| Roof values look backwards | Roof direction. |
| Solar power is negative | Invert roof power. |
| Grid flow arrow/pulse is backwards | Invert grid flow. |
| Card is too large on mobile | Auto-scale width. |
| HUD is too crowded | Energy HUD Auto compact or HUD opacity. |
| Automatic shows 2.5D | Check the browser for WebGL support and confirm the bundled GLB model can load. See Troubleshooting. |
