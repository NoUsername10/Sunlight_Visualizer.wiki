# Troubleshooting

Use this page when the integration or card does not behave as expected.

## Card Not Showing In Dashboard

Symptoms:

```text
Custom element doesn't exist: sunlight-visualizer-card
```

Check:

| Check | Expected |
|---|---|
| Integration installed | Sunlight Visualizer appears in Settings > Devices & Services. |
| Home Assistant restarted | Restart after HACS/manual install. |
| Card resource exists | `/sunlight_visualizer/sunlight-visualizer-card.js` is registered as type `module`. |
| Browser cache | Reload dashboard, clear cache, or use a private window. |

Manual resource:

| Field | Value |
|---|---|
| URL | `/sunlight_visualizer/sunlight-visualizer-card.js` |
| Type | `module` |

## Card Appears But Values Are Missing

Likely causes:

| Cause | Fix |
|---|---|
| Integration entities are not created yet | Restart Home Assistant and check entity list. |
| Auto-binding could not find entities | Open the card visual editor and reselect the relevant entities where available. |
| Entity IDs were renamed | Select actual entity IDs from Home Assistant. |
| Integration disabled or failed | Check Home Assistant logs. |

## Wrong Wall Gets Sunlight

Most likely the house angle is wrong.

Check:

| Question | What to do |
|---|---|
| Which way does the front door/front wall face? | Set House Direction or House Angle to that compass direction. |
| Is north/east/south/west reversed in your mental map? | Compare with a map/compass app. |
| Does one side consistently look offset by 90 or 180 deg? | Adjust house angle accordingly. |

Reference:

| Direction | Angle |
|---|---:|
| North | `0` |
| East | `90` |
| South | `180` |
| West | `270` |

See [Location and Orientation Setup](Location-and-Orientation-Setup).

## Roof Values Feel Backwards

Most likely the roof direction is wrong.

Roof direction means the side where the roof slopes down.

| If the roof slopes down toward... | Use |
|---|---|
| Front wall/front door | `front` |
| Back wall | `back` |
| Left wall | `left` |
| Right wall | `right` |

## Values Are Zero

Possible reasons:

| Situation | Explanation |
|---|---|
| Sun is below horizon | Normal. Wall/roof sunlight can be zero at night. |
| Wall faces away from sun | Normal. A wall not facing the sun should be zero. |
| Wrong house angle | The integration may think another wall is facing the sun. |
| Force Sun Fallback disabled during testing | Enable it only temporarily if you need daytime values at night. |

## Radiation Sensors Do Not Appear

Check:

| Check | Expected |
|---|---|
| `radiation_enabled` | Must be enabled in integration options. |
| Restart/reload | Some entity changes may require reload/restart. |
| Internet access | Open-Meteo fetch requires external API access. |
| Status sensor | Check Open-Meteo Radiation Status for `OK`, `Stale cache`, `API error`, or `No data`. |

## Radiation Status Is `Stale cache`

This means the latest fetch failed, but the integration still has same-day cached data.

Common causes:

| Cause | Action |
|---|---|
| Temporary Open-Meteo/API/network issue | Wait for the next refresh. |
| Home Assistant cannot reach the internet | Check network/DNS. |
| Location/timezone issue | Check Sun Coordinates and Home Assistant location. |

## Roof Power Or Grid Flow Sign Is Wrong

Symptoms:

| Symptom | Fix |
|---|---|
| Solar production displays negative | Enable **Invert roof power** in the card visual editor or integration options. |
| Grid import/export direction looks backwards | Toggle **Invert grid flow** in the card visual editor. |
| Powerline pulse direction looks wrong | Check **Invert grid flow** first if grid flow is configured. |

## Energy HUD Is Too Large Or Too Small

Tune these in the card visual editor:

| GUI setting | Effect |
|---|---|
| Auto compact | Lets the HUD switch to smaller layouts on small cards. |
| HUD opacity | Makes the HUD background more or less visible. |
| Card width / Card height | Gives the HUD more or less room. |
| Show roof alignment details | Turn off if you want a simpler HUD. |

## Card Is Slow

Try these visual editor changes first:

| Change | Effect |
|---|---|
| Keep Auto-scale width enabled | Avoids oversized rendering on small screens. |
| Stop auto-rotate | Reduces animation work. |
| Turn off power pulse | Removes the powerline pulse animation. |
| Turn off powerline and pole | Simplifies the scene. |
| Hide the mini EV car | Reduces optional visual work on some devices. |

Advanced card config also supports animation tuning keys, but those are not exposed in the current visual editor.

## Force Sun Fallback Is Still Showing

If the card displays:

```text
SUN OVERRIDE ENABLED
```

Then Force Sun Fallback is active. Turn it off in integration options unless you are testing.
