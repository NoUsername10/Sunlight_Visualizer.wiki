# Automation Examples

These examples are written for the Home Assistant automation GUI. They describe the trigger, conditions, and actions to select in the visual automation builder.

Replace example entities with the entities from your own Home Assistant instance.

## Close Blinds With Geometry Values

Use this if radiation sensors are not enabled.

Goal: close front blinds when the front wall receives meaningful sun and the sun is low enough to enter the room.

| Automation part | GUI setup |
|---|---|
| Trigger type | Numeric state |
| Trigger entity | Front Wall Sun Alignment |
| Above | `20` |
| Condition type | Numeric state |
| Condition entity | Front Wall Sun Angle |
| Above | `45` |
| Extra condition | Sun is after sunrise and before sunset |
| Action | Close cover |
| Action target | Your front blinds cover entity |

Why these values:

| Threshold | Meaning |
|---:|---|
| Alignment above `20` percent | The wall is meaningfully facing the sun. |
| Angle above `45` deg | The sun is low enough to enter deeper through windows. |

## Open Blinds When Direct Sun Is Gone

Goal: open the blinds again after direct sun leaves the wall.

| Automation part | GUI setup |
|---|---|
| Trigger type | Numeric state |
| Trigger entity | Front Wall Sun Alignment |
| Below | `10` |
| For | `10` minutes |
| Action | Open cover |
| Action target | Your front blinds cover entity |

The delay prevents rapid open/close changes near the threshold.

## Close Awning With Shading Demand

Use this if Open-Meteo radiation sensors are enabled.

Goal: extend a patio awning when shading demand is high.

| Automation part | GUI setup |
|---|---|
| Trigger type | Numeric state |
| Trigger entity | Back Wall Shading Demand |
| Above | `65` |
| For | `5` minutes |
| Condition | Sun is after sunrise and before sunset |
| Action | Open/extend cover |
| Action target | Your patio awning cover entity |

Why this is good:

| Value | Reason |
|---|---|
| Shading Demand | Combines direct radiation and comfort curve. |
| Above `65` percent | Matches "shade recommended" behavior. |
| 5 minute delay | Avoids reacting to brief forecast/sensor changes. |

## Retract Awning When Shading Demand Drops

Goal: retract the awning when the direct sun need is gone.

| Automation part | GUI setup |
|---|---|
| Trigger type | Numeric state |
| Trigger entity | Back Wall Shading Demand |
| Below | `20` |
| For | `15` minutes |
| Action | Close/retract cover |
| Action target | Your patio awning cover entity |

## HVAC Pre-Cool On Strong Roof Sun

Goal: start pre-cooling when the roof receives strong sun and the indoor temperature is already high.

| Automation part | GUI setup |
|---|---|
| Trigger type | Numeric state |
| Trigger entity | Roof Sun Alignment |
| Above | `75` |
| Condition type | Numeric state |
| Condition entity | Living room temperature sensor |
| Above | `24` |
| Extra condition | Sun is after sunrise and before sunset |
| Action | Set climate temperature |
| Action target | Your climate entity |
| Temperature | Example: `22` |

If radiation sensors are enabled, Roof Radiation Percentage can be even better than Roof Sun Alignment.

## Solar Underperformance Notification

Goal: notify when roof alignment is high but solar production is low.

| Automation part | GUI setup |
|---|---|
| Trigger type | Numeric state |
| Trigger entity | Roof Sunlight Alignment Percentage |
| Above | `85` |
| For | `20` minutes |
| Condition type | Numeric state |
| Condition entity | Solar power sensor |
| Below | Example: `500` W |
| Action | Send notification |
| Message | Roof alignment is high, but solar production is low. |

Useful checks before relying on this:

| Check | Why |
|---|---|
| Cloudy weather | Clouds reduce production even with good alignment. |
| Inverter state | Solar may be off or limited. |
| Sensor sign | Some systems report export/production as negative. |

## Pool Or Patio Sun Alert

Goal: notify when the back side of the house or pool area gets strong sun.

| Automation part | GUI setup |
|---|---|
| Trigger type | Numeric state |
| Trigger entity | Back Wall Sun Alignment |
| Above | `70` |
| For | `10` minutes |
| Condition | Sun is after sunrise and before sunset |
| Action | Send notification |
| Message | Pool or patio area is in strong direct sun. |

## Change Sunlight Visualizer Options From An Automation

Most users should change options from **Settings > Devices & Services > Sunlight Visualizer > Options**.

For advanced GUI automations, add an action, choose **Call service**, and select **Sunlight Visualizer: Set options**. Home Assistant will show the available fields in the UI.

Useful fields:

| Field | Example value | Use |
|---|---:|---|
| House angle | `225` | Change front-wall direction. |
| Roof direction | `left` | Change roof downhill side. |
| Ceiling tilt | `25` | Change roof/panel tilt. |
| Camera rotation H | `225` | Set horizontal camera view. |
| Camera rotation V | `35` | Set vertical camera view. |

## Debug Automation Thresholds

Before controlling covers or HVAC, make a temporary dashboard view with:

| Entity | Why |
|---|---|
| Wall Sun Alignment | Confirms the correct wall is targeted. |
| Wall Sun Angle | Confirms low/deep sun behavior. |
| Shading Demand | Best single automation value if radiation is enabled. |
| Shading Status | Human-readable explanation. |
| Sun Azimuth/Elevation | Helps debug geometry. |

For a cautious first day, make the automation send a notification instead of moving a cover or changing HVAC.
