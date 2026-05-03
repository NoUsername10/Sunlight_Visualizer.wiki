# Sensors and Entities

This page lists the entities Sunlight Visualizer creates and explains what each value is for.

Home Assistant may choose slightly different final entity IDs if there are duplicates or if you rename devices/entities. Use the entity names and the entity picker as the source of truth in your own system.

## Main Surface Sensors

| Entity name | Unit | Meaning | Use it for |
|---|---:|---|---|
| Front Wall Sun Alignment | percent | How directly the front wall faces the sun. | Front-room blinds, facade exposure. |
| Left Wall Sun Alignment | percent | How directly the left wall faces the sun. | Left-side rooms, side awnings. |
| Back Wall Sun Alignment | percent | How directly the back wall faces the sun. | Patio, pool, rear rooms. |
| Right Wall Sun Alignment | percent | How directly the right wall faces the sun. | Right-side rooms, side awnings. |
| Roof Sun Alignment | percent | How directly the roof/panel plane faces the sun. | Solar dashboards, roof heat load. |

Likely entity IDs are similar to:

```text
sensor.front_wall_sun_alignment
sensor.left_wall_sun_alignment
sensor.back_wall_sun_alignment
sensor.right_wall_sun_alignment
sensor.roof_sun_alignment
```

## Wall Sun Angle Sensors

| Entity name | Unit | Meaning | Use it for |
|---|---:|---|---|
| Front Wall Sun Angle | deg | Low/deep sun entry angle for the front wall. Returns `0` when not lit. | Glare and window automation. |
| Left Wall Sun Angle | deg | Low/deep sun entry angle for the left wall. Returns `0` when not lit. | Glare and window automation. |
| Back Wall Sun Angle | deg | Low/deep sun entry angle for the back wall. Returns `0` when not lit. | Patio/room glare. |
| Right Wall Sun Angle | deg | Low/deep sun entry angle for the right wall. Returns `0` when not lit. | Glare and window automation. |

Rule of thumb:

| Value | Meaning |
|---:|---|
| `0` deg | Not lit or sun below horizon. |
| `25` deg | Sun is fairly high. |
| `45` deg | Useful threshold for deeper room entry. |
| `70` deg | Low sun and likely glare. |

## Roof Alignment Sensors

| Entity name | Unit/type | Meaning | Use it for |
|---|---|---|---|
| Roof Sunlight Alignment Percentage | percent | Current roof alignment compared with today's best possible alignment. | Graphing solar timing. |
| Roof Sunlight Alignment Status | enum | `approaching`, `at_peak`, `declining`, or `unknown`. | Dashboard labels and automations. |

The percentage sensor includes useful attributes such as optimal time, minutes to optimal, current intensity, max intensity today, and threshold times.

## Sun Position And Location Sensors

| Entity name | Unit/type | Category | Meaning |
|---|---|---|---|
| Sun Azimuth | deg | Diagnostic | Compass direction of the sun. |
| Sun Incoming Direction | deg | Diagnostic | Incoming sun direction used by calculations. |
| Sun Elevation | deg | Diagnostic | Sun height above or below the horizon. |
| Sun Coordinates | text | Diagnostic | Active latitude/longitude and location source. |

The `Sun Coordinates` attributes are helpful when checking if the integration is using Home location or a zone override.

## Diagnostic Sensors

| Entity name | Category | Meaning |
|---|---|---|
| Sunlight Diagnostics Calculation Time | Diagnostic | Calculation timing/debug value. |
| Sunlight Diagnostics Data Quality | Diagnostic | Data quality/debug value. |

These are mainly for troubleshooting.

## Number Entities

These are configuration entities. Changing them updates integration settings.

| Entity name | Default | Range | Meaning |
|---|---:|---|---|
| House Angle | `180` deg | `0` to `359` deg | Direction the front wall faces. |
| Ceiling Tilt | `10` deg | `0` to `90` deg | Roof or solar-panel tilt. |
| Update Interval | `10` min | `1` to `60` min | Recalculation interval. |
| House Camera Rotation H | `225` deg | `0` to `359` deg | Saved horizontal card camera view. |
| House Camera Rotation V | `35` deg | `0` to `90` deg | Saved vertical card camera view. |

## Select Entities

| Entity name | Default | Options | Meaning |
|---|---:|---|---|
| House Direction | based on `house_angle` | `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`, `Custom` | Quick preset for front wall direction. |
| Roof Direction | `front` | `front`, `back`, `left`, `right` | Side where the roof slopes down. |

## Switch Entities

| Entity name | Default | Meaning |
|---|---:|---|
| Fixed sun position, azimuth. (Rotate scene) | Off | Keeps sun azimuth visually fixed and rotates the scene instead. |

## Optional Radiation Sensors

These only appear when Open-Meteo radiation sensors are enabled:

| Group | Examples |
|---|---|
| Raw radiation diagnostics | Solar Shortwave Radiation, Solar Direct Radiation, Solar Diffuse Radiation, Solar Direct Normal Irradiance |
| Wall radiation | Front/Left/Back/Right Wall Radiation Direct and Total |
| Shading demand/status | Front/Left/Back/Right Wall Shading Demand and Shading Status |
| Roof radiation | Roof Radiation, Roof Radiation Percentage |
| API/cache status | Open-Meteo Radiation Status |

See [Radiation and Shading Sensors](Radiation-and-Shading-Sensors).

## Auto-Binding Attribute

The integration marks its entities with:

```text
sunlight_visualizer_source: sunlight_visualizer
```

The card uses this attribute to auto-bind to the correct entities when possible.

## Advanced Service: `sunlight_visualizer.set_options`

Most users can change options from **Settings > Devices & Services > Sunlight Visualizer > Options**.

The integration also exposes a service for Home Assistant automations and scripts. In the GUI automation builder, add an action, choose **Call service**, then select **Sunlight Visualizer: Set options**.

| Field | Required | Range/options | Meaning |
|---|---|---|---|
| `entry_id` | No | Config entry ID | If omitted, the first Sunlight Visualizer entry is used. |
| `house_angle` | No | `0` to `359` | Front wall direction. |
| `ceiling_tilt` | No | `0` to `90` | Roof/panel tilt. |
| `roof_direction` | No | `front`, `back`, `left`, `right` | Downhill roof side. |
| `camera_rotation_h` | No | `0` to `359` | Saved horizontal card view. |
| `camera_rotation_v` | No | `0` to `90` | Saved vertical card view. |
| `fixed_sun_azimuth` | No | `0` to `359` | Fixed-sun visual azimuth. |
| `fixed_sun_rotation_enabled` | No | boolean | Enable/disable fixed-sun scene rotation. |
| `auto_rotate_speed` | No | `1` to `90` | Card auto-rotate speed in deg/sec. |
| `roof_power_entity` | No | sensor entity or empty | Sensor shown under roof percent. |
| `roof_power_enabled` | No | boolean | Show/hide roof power label. |
| `roof_power_invert` | No | boolean | Invert roof power display. |
