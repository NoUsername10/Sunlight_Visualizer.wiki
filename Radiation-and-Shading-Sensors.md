# Radiation and Shading Sensors

Radiation sensors are optional. They use Open-Meteo forecast data to estimate how much solar radiation reaches the roof and each wall.

Enable them when you want better comfort automations than geometry alone can provide.

![Radiation types explained](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/radiation-types-explained.svg)

## Enable Radiation Sensors

| Value | Default | Meaning | When to enable |
|---|---:|---|---|
| `radiation_enabled` | `false` | Enables Open-Meteo radiation forecast sensors. | Enable for shading demand, direct radiation, total radiation, and roof radiation estimates. |
| `remove_radiation_entities_on_disable` | On when shown | Removes Open-Meteo/radiation entities when you turn radiation sensors off. | Leave on if you want Home Assistant to clean up the optional radiation entities. |

The remove option is shown when Open-Meteo radiation sensors are currently enabled and you are turning them off. It removes only Open-Meteo/radiation entities. Regular Sunlight Visualizer sensors, such as wall alignment, wall sun angle, roof alignment, and sun position, remain.

When enabled, the integration fetches a 15-minute forecast for the local calendar day.

| Sun state | Refresh interval |
|---|---:|
| Sun above horizon | Every 15 minutes |
| Sun below horizon | Every 60 minutes |

If a fetch fails, the integration keeps using the latest successful same-day forecast cache when possible.

## Radiation Terms

| Term | Meaning | Use it for |
|---|---|---|
| Shortwave radiation | Total incoming solar radiation on a horizontal surface. | General solar strength. |
| Direct radiation | Direct sunlight from the sun beam. | Direct-sun decisions. |
| Diffuse radiation | Sky-scattered sunlight. | Brightness without direct sun. |
| Direct normal irradiance | Direct beam strength perpendicular to the sun. | Advanced solar analysis. |
| Reflected radiation | Estimated light reflected from the ground/surroundings. | Total wall radiation estimates. |

## Direct vs Total Wall Radiation

![Wall radiation explained](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/shading-demand-explained.svg)

| Sensor type | Unit | Meaning | Automation use |
|---|---:|---|---|
| Wall Radiation Direct | `W/m2` | Direct beam radiation hitting that wall. | Best for direct-sun triggers. |
| Wall Radiation Total | `W/m2` | Direct + diffuse + reflected estimated radiation. | Best for dashboard context and heat load. |

Direct radiation can be `0` when the wall is not facing the sun. Total radiation can still be above `0` because diffuse sky light and reflected light may still reach the wall.

## Shading Demand

![Shading demand explained](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/shading-demand-explained.svg)

Shading Demand is the easiest numeric value to use for blinds and awnings.

| Value | Meaning | Suggested action |
|---:|---|---|
| `0` percent | No direct-sun shading need. | Keep open. |
| `1` to `15` percent | Low need. | Usually keep open. |
| `15` to `35` percent | Mild sun. | Optional shading. |
| `35` to `65` percent | Shade useful. | Consider closing. |
| `65` to `85` percent | Shade recommended. | Close blinds/awning. |
| `85` to `100` percent | Strong direct/low sun. | Strongly shade. |

Shading Demand combines direct sun strength with a comfort curve. It is usually better for automation than raw wall alignment alone.

## Shading Status

| Status | Meaning |
|---|---|
| `No direct sun` | No blind or awning action needed from direct sun. |
| `Low need` | Direct sun impact is low. |
| `Mild sun` | Some direct sun. Watch glare or comfort. |
| `Shade useful` | Shading may improve comfort. |
| `Shade recommended` | Direct sun is strong enough that shading is recommended. |
| `Strong low sun` | Low direct sun may enter deeply through windows. |

Use status sensors for dashboards. Use Shading Demand for automations.

## Roof Radiation

![Roof radiation explained](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/roof-radiation-explained.svg)

| Sensor | Unit | Meaning | Use it for |
|---|---:|---|---|
| Roof Radiation | `W/m2` | Estimated radiation on the roof/panel plane. | Solar/heat dashboards, HVAC pre-cool logic. |
| Roof Radiation Percentage | percent | Roof radiation as a practical percent scale. | Easy threshold automations. |

## Raw Radiation Diagnostics

These diagnostic sensors help verify Open-Meteo data:

| Sensor | Unit | Meaning |
|---|---:|---|
| Solar Shortwave Radiation | `W/m2` | Forecast shortwave radiation. |
| Solar Direct Radiation | `W/m2` | Forecast direct radiation. |
| Solar Diffuse Radiation | `W/m2` | Forecast diffuse radiation. |
| Solar Direct Normal Irradiance | `W/m2` | Forecast direct normal irradiance. |
| Open-Meteo Radiation Status | text | API/cache status such as `OK`, `Stale cache`, `API error`, or `No data`. |

## Example Reading

| Situation | Wall Alignment | Wall Sun Angle | Direct Radiation | Total Radiation | Shading Demand | Meaning |
|---|---:|---:|---:|---:|---:|---|
| Morning, wall faces away | `0` percent | `0` deg | `0 W/m2` | `80 W/m2` | `0` percent | Bright sky, but no direct sun on that wall. |
| Midday, sun high | `35` percent | `25` deg | `180 W/m2` | `360 W/m2` | `18` percent | Some direct sun, but not much deep window entry. |
| Afternoon, strong direct sun | `95` percent | `50` deg | `620 W/m2` | `760 W/m2` | `78` percent | Good time for blind or awning automation. |
| Late evening, weak low sun | `70` percent | `82` deg | `45 W/m2` | `95 W/m2` | `12` percent | Low sun angle, but weak radiation. |

## Automation Guidance

Use this order:

1. If radiation sensors are enabled, automate with Shading Demand.
2. If radiation sensors are disabled, automate with Wall Sun Alignment + Wall Sun Angle.
3. Use Shading Status for dashboards and human-readable explanations.

Example automation-builder threshold:

| GUI field | Value |
|---|---|
| Trigger or condition type | Numeric state |
| Entity | Your wall Shading Demand sensor |
| Above | `65` |
| For | `5` minutes, optional |

Adjust the entity selection to match your Home Assistant instance.
