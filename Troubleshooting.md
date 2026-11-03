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

## Automatic Mode Uses 2.5D

Automatic mode attempts the full 3D renderer first. It switches the complete card to 2.5D when WebGL, renderer creation, context creation, or the bundled GLB model is unavailable.

Check:

| Check | Expected |
|---|---|
| Loading screen | Shows renderer preparation and real model download progress when available. |
| Browser WebGL | WebGL2 is enabled and the browser has not exhausted its available WebGL contexts. |
| Bundled model | `/sunlight_visualizer/models/experimental-house.glb` loads without a `404` response. |
| Integration files | The `www/models/experimental-house.glb` file exists inside the installed integration. A clean HACS install includes it automatically. |
| Browser cache | Reload after updating the integration so the versioned card resource is imported. |

The fallback is intentional and applies to the whole renderer: 3D is not layered over a hidden SVG scene. The same card instance avoids repeated 3D retries after a confirmed failure.

To test only the SVG renderer, select **2.5D** in the visual editor. This performs no WebGL probe and does not download the model. To retry 3D after correcting the underlying problem, reload the dashboard or recreate the card instance.

## 3D Loading Screen Does Not Finish

| Symptom | Action |
|---|---|
| Percentage stops and a fallback message appears | Check the model request in the browser network panel and verify it did not fail. |
| Progress bar moves without a percentage | This is normal when the server does not provide total download size. |
| Reload fixes a blank or lost scene | Check browser warnings for lost or exhausted WebGL contexts and close other graphics-heavy dashboard views. |
| Explicit 3D falls back to 2.5D | Treat the displayed fallback as a real 3D initialization failure; inspect the accompanying browser warning for its stage and cause. |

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
