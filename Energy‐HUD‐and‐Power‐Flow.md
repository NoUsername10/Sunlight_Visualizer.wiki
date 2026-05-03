# Energy HUD and Power Flow

The Energy HUD shows solar, home, grid, roof alignment, and optional car charging values on top of the card.

It is a visual dashboard feature. It does not replace Home Assistant Energy dashboard calculations.

## Main HUD Settings

| GUI setting | Default | Meaning | When to change |
|---|---:|---|---|
| Energy HUD enabled | On | Shows or hides the Energy HUD. | Turn off for a clean visual-only card. |
| Auto compact | On | Automatically changes layout on smaller cards. | Leave on for responsive dashboards. |
| Show roof alignment | On | Shows roof alignment inside the HUD. | Turn off if you want a smaller HUD. |
| Compact threshold | `360` px | Width/height threshold for compact layout. | Adjust for custom card sizes. |
| Ultra-compact threshold | `300` px | Threshold for small icon-style HUD behavior. | Adjust for very small cards. |
| Opacity | `0.45` | HUD background opacity. Range is clamped from `0.12` to `0.95`. | Increase for readability, decrease for subtle overlay. |

## Small-Card Behavior

When the card is below the ultra-compact size threshold, the HUD can switch to an info-button style mode.

| Card size | Behavior |
|---|---|
| Larger than compact threshold | Full HUD. |
| Below compact threshold | Compact HUD. |
| Below ultra-compact threshold | Icon/detail mode. |

## Roof Power

Roof power is the optional power value shown near the roof label and used by the HUD.

| GUI setting | Default | Meaning | When to change |
|---|---:|---|---|
| Roof power sensor | None | Power sensor displayed under roof percent. | Select your solar production sensor. |
| Enable roof power label | Off | Shows/hides roof power label. | Enable to show solar output on the roof. |
| Invert roof power | Off | Inverts/normalizes the roof power value. | Enable if production is negative in your sensor. |

If your solar production sensor reports `-2500 W` while producing power, turn on **Invert roof power** in the visual editor.

## Grid Flow

Grid flow is optional. It is used for Energy HUD grid values and powerline pulse direction.

| GUI setting | Default | Meaning | When to change |
|---|---:|---|---|
| Grid flow sensor | None | Power sensor for grid import/export. | Use when you have a grid power sensor. |
| Invert grid flow | Off | Reverses grid flow sign. | Enable if import/export direction is backwards. |

Sign conventions vary by sensor. If the HUD or powerline pulse direction looks backwards, toggle **Invert grid flow**.

## Powerline Visualization

| GUI setting | Default | Meaning | When to change |
|---|---:|---|---|
| Powerline | On | Shows utility pole and powerline visuals. | Turn off for a simpler scene. |
| Powerline pulse | On | Shows animated flow pulses. | Turn off if animation is distracting. |
| Pulse interval | `5` seconds | Pulse interval. Minimum `1`. | Lower for more frequent pulses. |
| Power pole X position | `2.2` | Utility pole X position. | Visual tuning. |
| Power pole Z position | `2.2` | Utility pole Z position. | Visual tuning. |

## Car Charging Visual

The frontend includes optional car/charger-related values.

| GUI setting | Default | Meaning | When to change |
|---|---:|---|---|
| Mini EV car | On | Shows the small EV/car visual when supported. | Turn off if you do not want the car visual. |
| EV car scale | `1.25` | Car visual scale. | Adjust visual size. |
| Car charger sensor | None | Optional power sensor for car charging display. | Select your EV charger power sensor if available. |

## How The Card Chooses Flow

| Available data | Flow source |
|---|---|
| Grid flow sensor configured and valid | Grid flow is used. |
| No grid flow sensor, roof power available | Roof power can be used for visual flow context. |
| No power sensors | HUD still shows sunlight/roof alignment where available, but no power flow. |

## Recommended GUI Setup

For a solar + grid card, open the card visual editor and set:

| Setting | Suggested value |
|---|---|
| Roof power sensor | Your solar production power sensor |
| Enable roof power label | On |
| Invert roof power | On only if production displays negative |
| Grid flow sensor | Your grid import/export sensor |
| Invert grid flow | On only if direction is backwards |
| Energy HUD enabled | On |
| Auto compact | On |
| Show roof alignment | On |
| Powerline | On |
| Powerline pulse | On |

If either value looks reversed, change only the relevant invert option first.
