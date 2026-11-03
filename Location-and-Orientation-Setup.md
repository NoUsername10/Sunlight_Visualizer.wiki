# Location and Orientation Setup

Sunlight Visualizer depends on three physical facts:

1. Where the house is.
2. Which direction the front of the house faces.
3. Which way the roof slopes and how steep it is.

Getting these right is the difference between "nice visual card" and "useful automation data".

![Setup options](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/setup-options.png)

## Location Source

| Value | Default | Options | Meaning | When to change it |
|---|---:|---|---|---|
| `location_source` | `home_assistant` | Home Assistant, Zone | Selects where sunlight is calculated. | Use Zone if the building is not at your HA Home position. |
| `location_zone_entity` | none | `zone.*` | Zone used when location source is Zone. | Pick a zone for a cabin, garage, pool area, or other site. |

If a selected zone is missing or unavailable, the integration falls back to the Home Assistant home location.

### Practical Example

Use Home Assistant location for your main house:

```text
Location source: Home Assistant
Zone override: Use Home
```

Use a zone for a separate building:

```text
Location source: Zone
Zone override: zone.summer_house
```

## House Direction / House Angle

The house angle is the compass direction of the front wall or front door.

| Value | Default | Range/options | Meaning | When to change it |
|---|---:|---|---|---|
| `direction` | `S` | `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW` | Preset compass direction for the front wall. | Use when your front wall points close to a compass direction. |
| `use_custom_angle` | Off | On/off | Switches from preset direction to exact angle. | Use when your house is not aligned to a preset. |
| `house_angle` | `180` | `0` to `359` deg | Exact front wall direction. `0` = north, `90` = east, `180` = south, `270` = west. | Use for accurate wall/roof alignment. |

### Compass Presets

| Front faces | Angle |
|---|---:|
| North | `0` |
| North-east | `45` |
| East | `90` |
| South-east | `135` |
| South | `180` |
| South-west | `225` |
| West | `270` |
| North-west | `315` |

### Practical Example

If your front door faces south-west:

```text
Use custom angle: off
Compass direction: SW
```

If your front wall faces almost west but slightly north:

```text
Use custom angle: on
House angle: 285
```

## Roof Direction

Roof direction means the side where the roof slopes down.

Choose the downhill side while looking at the house from its configured front. The bundled 3D roof and panels rotate with this setting, so the visual slope matches the 2.5D view and the roof calculation. This does not change the geometry of a user-supplied GLB model.

| Value | Default | Options | Meaning | When to change it |
|---|---:|---|---|---|
| `roof_direction` | `front` | `front`, `back`, `left`, `right` | The downhill side of the roof relative to the front wall. | Change until the visual roof and roof sensors match your real roof/panels. |

### Practical Examples

| Real roof shape | Suggested value |
|---|---|
| Roof slopes down toward the front door | `front` |
| Roof slopes down away from the front door | `back` |
| Roof slopes down to the left side of the house | `left` |
| Roof slopes down to the right side of the house | `right` |

## Ceiling Tilt / Roof Tilt

| Value | Default | Range | Meaning | When to change it |
|---|---:|---|---|---|
| `ceiling_tilt` | `10` deg | `0` to `90` deg | Roof or solar-panel tilt. `0` is flat, `90` is vertical. | Set to your roof pitch or panel tilt for better roof alignment values. |

Calculations continue to use the full configured range through 90°. The bundled 3D roof is capped visually at 75°; values above 75° therefore have a steeper calculated angle than the displayed roof. The 2.5D view and sensor values continue to use the configured angle.

### Practical Example

For a normal pitched roof:

```text
Ceiling tilt: 25
```

For a flat roof:

```text
Ceiling tilt: 0
```

## Update Interval

| Value | Default | Range | Meaning | When to change it |
|---|---:|---|---|---|
| `update_interval` | `10` min | `1` to `60` min | How often the integration recalculates sun position and sensor values. | Lower for faster automations, higher to reduce updates. |

Recommended values:

| Use case | Suggested interval |
|---|---:|
| Normal dashboard | `10` min |
| Blinds or awning automation | `5` min |
| Testing | `1` min |
| Low-power system | `15` to `60` min |

## Fixed Sun Position

Fixed sun position keeps the visual sun azimuth stable and rotates the scene instead.

| Value | Default | Range/options | Meaning | When to change it |
|---|---:|---|---|---|
| `fixed_sun_rotation_enabled` | `false` | On/off | Keeps the sun visually fixed and rotates the house scene. | Use if you prefer a stable sun position in the card. |
| `fixed_sun_azimuth` | `225` deg | `0` to `359` deg | Visual azimuth used by fixed-sun mode. | Tune if the fixed sun should appear from another direction. |

## Force Sun Fallback

Force Sun Fallback is for testing only. It makes the integration use manual sun values.

| Value | Default | Range/options | Meaning | When to change it |
|---|---:|---|---|---|
| `force_sun_fallback` | `false` | On/off | Forces manual sun azimuth/elevation. | Use to test card visuals or automations when the sun is down. |
| `force_sun_azimuth` | `120` deg | `0` to `359` deg | Manual sun compass direction. | Use only while testing. |
| `force_sun_elevation` | `35` deg | `-90` to `90` deg | Manual sun height. Positive is above horizon. | Use only while testing. |

When Force Sun Fallback is active, the card displays:

```text
SUN OVERRIDE ENABLED
```

## Roof Power Options

| Value | Default | Options | Meaning | When to change it |
|---|---:|---|---|---|
| `roof_power_entity` | none | Power sensor entity | Sensor shown under the roof percent label. | Select your solar production power sensor. |
| `roof_power_enabled` | `false` | On/off | Shows/hides the roof power label. | Enable when you want solar power on the roof label. |
| `roof_power_invert` | `false` | On/off | Forces negative production sensors to display as positive production. | Enable if your solar sensor reports production as negative watts. |

The card accepts power sensors only for roof/grid power selection.

## Changing Options Later

After setup, change these values from Home Assistant:

1. Go to **Settings > Devices & Services**.
2. Open **Sunlight Visualizer**.
3. Select **Configure** or **Options**.
4. Update the values and save.

You can also adjust several configuration entities directly from the entity page, such as House Angle, Ceiling Tilt, Update Interval, House Direction, Roof Direction, and Fixed sun position.
