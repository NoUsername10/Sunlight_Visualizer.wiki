# First Time Setup

This is the short path for new users. Follow this page first, get a working card, then use the deeper manual pages when you want to understand or tune the values.

Goal:

```text
Install integration > configure house basics > add card > confirm values > optionally enable shading demand
```

![Setup options](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/setup-options.png)

## Step 1: Install And Add The Integration

1. Install **Sunlight Visualizer** from HACS as an **Integration**.
2. Restart Home Assistant.
3. Go to **Settings > Devices & Services > Add Integration**.
4. Search for **Sunlight Visualizer**.
5. Open the setup form.

Detailed install help: [Installation and Quick Start](Installation-and-Quick-Start).

## Step 2: Choose The Location

For most users:

| Setting | Choose |
|---|---|
| Location source | Home Assistant |
| Zone override | Leave empty / Use Home |

Only choose a zone if the building is not at your Home Assistant home location.

## Step 3: Set The Front Of The House

This is the most important geometry value.

| If your front door/front wall faces... | Choose |
|---|---|
| North | `N` |
| East | `E` |
| South | `S` |
| West | `W` |
| Between directions | Choose `NE`, `SE`, `SW`, or `NW` |
| Not close to a compass preset | Enable custom angle and enter the exact angle |

If the wrong wall lights up later, come back and fix this first.

Deep dive: [Location and Orientation Setup](Location-and-Orientation-Setup).

## Step 4: Set The Roof

Start simple:

| Setting | What to choose |
|---|---|
| Roof direction | The side where the roof slopes down. |
| Ceiling tilt | Your roof/panel tilt, or leave the default if unsure. |

Quick roof direction guide:

| Roof slopes down toward... | Choose |
|---|---|
| Front door/front wall | `front` |
| Back wall | `back` |
| Left side | `left` |
| Right side | `right` |

## Step 5: Leave These Defaults At First

For the first setup, keep these simple:

| Setting | Recommended first value |
|---|---|
| Update interval | Default |
| Fixed sun position | Off |
| Roof power sensor | Leave empty unless you already know the sensor |
| Grid flow sensor | Leave empty unless you already know the sensor |
| Energy HUD | Leave enabled |
| Renderer | Automatic |
| 3D weather visuals | Disabled |

You can tune these later from the visual editor or integration options.

## Step 6: Add The Card

1. Open your dashboard.
2. Select **Edit dashboard**.
3. Select **Add card**.
4. Search for **Sunlight Visualizer**.
5. Add the card.
6. Save.

The card should show a 3D loading state followed by the GLB house when WebGL is supported. If 3D is unavailable, Automatic mode safely shows the complete 2.5D house instead. Both renderers include the sun, wall/roof values, camera controls, and shared information overlays.

Card help: [Lovelace Card Manual](Lovelace-Card-Manual).

## Step 7: Confirm The Card Is Correct

Check these before changing more settings:

| Check | What should happen |
|---|---|
| House appears | The card loads without a custom-card error. |
| Renderer completes | Automatic mode finishes loading either the full 3D scene or the safe 2.5D fallback. |
| Sun direction feels plausible | Morning/evening sun appears on the expected side. |
| Correct wall gets sun | The lit wall matches the real sun direction. |
| Roof value changes | Roof alignment changes through the day. |
| Camera controls work | You can rotate and save/restore the view. |

If a wall looks wrong, fix **House Direction / House Angle** first.

If the roof looks wrong, fix **Roof Direction** second.

Troubleshooting help: [Troubleshooting](Troubleshooting).

## Step 8: Enable Shading Demand If You Want Automations

For blinds and awnings, **Shading Demand** is the easiest and most important sensor.

To enable it:

1. Go to **Settings > Devices & Services**.
2. Open **Sunlight Visualizer**.
3. Open **Options**.
4. Enable **Open-Meteo radiation sensors**.
5. Save.

After the sensors appear, look for wall Shading Demand entities.

![Shading demand explained](https://raw.githubusercontent.com/NoUsername10/Sunlight_Visualizer/main/assets/readme/shading-demand-explained.svg)

Quick meaning:

| Shading Demand | What it means |
|---:|---|
| `0` to `15` percent | Usually no shading needed. |
| `15` to `35` percent | Mild sun. |
| `35` to `65` percent | Shading may help. |
| `65` percent and above | Shading is usually recommended. |

Deep dive: [Understanding Sunlight Values](Understanding-Sunlight-Values).

## Step 9: Add Power Sensors Later

After the basic card works, add optional power values from the card visual editor:

| Optional value | What to select |
|---|---|
| Roof power sensor | Solar production power sensor |
| Grid flow sensor | Grid import/export power sensor |
| Car charger sensor | EV charger power sensor |

If a value appears backwards, use the matching invert option.

Power help: [Energy HUD and Power Flow](Energy-HUD-and-Power-Flow).

## Step 10: Build One Simple Automation

Start with one notification or one cover automation. Do not tune every wall at once.

Recommended first automation:

| Automation part | GUI setup |
|---|---|
| Trigger type | Numeric state |
| Entity | The relevant wall Shading Demand sensor |
| Above | `65` |
| For | `5` minutes |
| Action | Send notification, or close/extend the matching cover |

Automation help: [Automation Examples](Automation-Examples).

## What To Read Next

| If you want to... | Read |
|---|---|
| Understand the numbers | [Understanding Sunlight Values](Understanding-Sunlight-Values) |
| Fix house/roof direction | [Location and Orientation Setup](Location-and-Orientation-Setup) |
| Use Shading Demand well | [Radiation and Shading Sensors](Radiation-and-Shading-Sensors) |
| Tune the card visual editor | [Lovelace Card Manual](Lovelace-Card-Manual) |
| Add solar/grid display | [Energy HUD and Power Flow](Energy-HUD-and-Power-Flow) |
| Build automations | [Automation Examples](Automation-Examples) |
