# Understanding Sunlight Values

This page explains what the main numbers mean and how to combine them in dashboards and automations.

![Sensor guide overview](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/sensor-guide-overview.svg)

## The Short Version

| Value | Best for | Simple meaning |
|---|---|---|
| Wall Sun Alignment | Wall-facing automations | How directly a wall faces the sun. |
| Wall Sun Angle | Window/glare automations | How low/deep sunlight can enter through windows. |
| Roof Sun Alignment | Solar/roof dashboards | How well the roof faces the sun right now. |
| Roof Alignment Percentage | Solar timing | How close the roof is to today's best possible alignment. |
| Radiation Direct | Strong direct-sun decisions | How much direct sun is actually hitting a wall. |
| Shading Demand | Blind/awning automation | Most automation-friendly comfort value when radiation is enabled. |

## Sun Azimuth

Sun azimuth is the compass direction of the sun.

| Value | Meaning |
|---:|---|
| `0` deg | North |
| `90` deg | East |
| `180` deg | South |
| `270` deg | West |

Use azimuth when you want to understand where the sun is around the house.

## Sun Elevation

Sun elevation is the height of the sun above the horizon.

| Value | Meaning |
|---:|---|
| Below `0` deg | Sun is below horizon. |
| `0` to `10` deg | Very low sun. Often glare-prone. |
| `10` to `45` deg | Useful direct sun for walls/windows. |
| Above `45` deg | High sun. Strong roof exposure, less deep window entry. |

## Wall Sun Alignment

![Wall sunlight explained](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/wall-sunlight-explained.svg)

Wall Sun Alignment is a geometric percent value for each wall.

| Value | Meaning |
|---:|---|
| `0` percent | Wall is not facing the sun. |
| `1` to `20` percent | Weak alignment. |
| `20` to `50` percent | Partial sun on that wall. |
| `50` to `80` percent | Strong sun exposure. |
| `80` to `100` percent | Wall is facing the sun very directly. |

Use wall alignment when you want to know which side of the house is exposed.

### Practical Example

Close west-facing blinds when:

```text
Wall Sun Alignment > 20 percent
```

But for better comfort logic, combine it with Wall Sun Angle or Shading Demand.

## Wall Sun Angle

![Wall sun angle explained](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/wall-sun-angle-explained.svg)

Wall Sun Angle is a window-entry style value. Higher values usually mean the sun is lower and can enter deeper into a room.

| Value | Meaning |
|---:|---|
| `0` deg | Wall is not lit, or sun is below horizon. |
| `1` to `25` deg | High sun, less deep window entry. |
| `25` to `45` deg | Moderate sun angle. |
| `45` to `70` deg | Low sun that can enter rooms deeply. |
| `70` to `90` deg | Very low sun, often glare-prone. |

Use Wall Sun Angle when you care about glare, window comfort, or low sun through glass.

### Practical Example

Close blinds when:

```text
Wall Sun Alignment > 20 percent
Wall Sun Angle > 45 deg
```

This avoids closing blinds just because the wall has a small amount of weak sun.

## Roof Sun Alignment

Roof Sun Alignment is the current roof or solar-panel surface alignment with the sun.

| Value | Meaning |
|---:|---|
| `0` percent | Roof is not effectively aligned with the sun. |
| `25` percent | Weak roof exposure. |
| `50` percent | Moderate roof exposure. |
| `75` percent | Strong roof exposure. |
| `100` percent | Best geometric roof alignment. |

Use roof alignment for solar dashboards, heat-load automations, and visual feedback.

## Roof Alignment Percentage

Roof Alignment Percentage compares current roof alignment to the best possible alignment for today.

| Value | Meaning |
|---:|---|
| `0` to `25` percent | Far from today's best roof moment. |
| `25` to `50` percent | Approaching or leaving useful roof alignment. |
| `50` to `75` percent | Good part of the day for roof exposure. |
| `75` to `90` percent | Near peak roof alignment. |
| `90` to `100` percent | At or very near today's best roof alignment. |

This is useful because the roof may never reach `100` percent raw alignment on a given date/location, but it can still be at today's best possible alignment.

## Alignment Status

Roof Alignment Status is a text/status sensor.

| Status | Meaning |
|---|---|
| `approaching` | Roof alignment is moving toward today's peak. |
| `at_peak` | Roof alignment is currently at today's best moment. |
| `declining` | Roof alignment already passed today's peak. |
| `unknown` | Not enough data to decide. |

## Radiation Values

Radiation sensors are optional. They appear only when Open-Meteo radiation sensors are enabled.

![Radiation types explained](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/radiation-types-explained.svg)

| Value | Meaning |
|---|---|
| Direct radiation | Beam sunlight from the sun. Best for direct-sun decisions. |
| Diffuse radiation | Light scattered through the sky. Can exist without direct sun. |
| Total wall radiation | Direct + diffuse + reflected estimated radiation on the wall. |
| Shading demand | Comfort-oriented percent value for blinds/awning automation. |

See [Radiation and Shading Sensors](Radiation-and-Shading-Sensors) for the full explanation.

## Best Value To Use For Each Goal

| Goal | Use this first | Add this if available |
|---|---|---|
| Close blinds for direct sun | Wall Sun Alignment + Wall Sun Angle | Shading Demand |
| Avoid glare from low sun | Wall Sun Angle | Radiation Direct |
| Start awning | Wall Sun Alignment | Shading Demand |
| Pre-cool room/house | Roof Sun Alignment or Roof Radiation | Outdoor temperature |
| Watch solar production | Roof Sun Alignment | Roof power sensor |
| Show sunlight on dashboard | Wall/Roof Sun Alignment | Radiation Total |

## Common Mistakes

| Symptom | Likely cause |
|---|---|
| Wrong wall lights up | House angle is wrong. |
| Roof values feel backwards | Roof direction is wrong. |
| Everything is zero at night | Normal behavior when sun is below horizon. |
| Wall alignment is high but room is comfortable | Sun may be high, weak, cloudy, or not entering windows deeply. Add Wall Sun Angle or Shading Demand. |
| Total radiation is non-zero on a wall with no direct sun | Diffuse sky light and reflected light can still hit the wall. |
