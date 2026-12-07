# Meat Probe Cooking Monitor for Home Assistant

This is how I monitor oven cooks in Home Assistant with a ThermoPro TP970 (TempSpike Plus) wireless meat probe. It's local only: the probe talks Bluetooth to an ESPHome Bluetooth proxy in the kitchen, and Home Assistant picks it up with the built in **ThermoPro** integration. No cloud or app is involved.

It's shared as is, for reference. It uses my entity names, speakers and notify scripts, so plan to adapt it rather than drop it in.

## What it does

* You pick the food from a dropdown, and the USDA safe minimum internal temperature is filled in for you (you can also type a custom target).
* You turn on a cook session. A probe sitting unused in a drawer never sends alerts.
* While the session is on, it alerts your phone, your watch and your smart speakers when:
  * the meat is 10 °F from target ("Almost there")
  * the meat reaches target ("Pull it now"), with a reminder to rest 3 minutes for 145 °F cuts
  * the meat goes 10 °F past target ("Overcooking"), repeating every 5 minutes until it comes down or you end the session
  * the cook stalls: internal temperature rises less than 0.2 °F per minute for 20 minutes while the oven side reads over 200 °F
  * the probe goes offline for 5 minutes
* It warns when the probe battery stays under 15% for 10 minutes. A 10 minute hold is used because the TP970 sends one bogus battery reading when it wakes up.
* 15 minutes after you end a session, it warns you if the oven side probe still reads over 200 °F, in case the oven was left on.
* The "Pull it now" and "Overcooking" alerts have a **Done, stop alerts** button that ends the session.
* It disarms itself if you forget: after the probe has been offline for 30 minutes, or at midnight if the cook is clearly finished.

## What you need

* A **ThermoPro TP970** (or another probe the ThermoPro integration supports) and Bluetooth coverage in the kitchen. I use an ESPHome Bluetooth proxy.
* **custom:button-card** from HACS for the dashboard.
* The **derivative** helper (built in) for the rise rate sensor.
* For spoken announcements: Google Cast speakers and Home Assistant Cloud TTS. You can remove those steps if you don't want them.

## Helpers

Create these under Settings, Devices & services, Helpers. The automation and dashboard use these entity IDs.

| Entity ID | Type | Settings |
|---|---|---|
| `input_boolean.cook_session_active` | Toggle | Name "Cook Session Active", icon `mdi:chef-hat` |
| `input_select.cook_food_type` | Dropdown | Name "Cook Food Type", icon `mdi:food-drumstick`, options listed below |
| `input_number.cook_target_temp` | Number | Name "Cook Target Temp", icon `mdi:thermometer-check`, min 100, max 220, step 1, input field (box) mode |
| `sensor.kitchen_thermopro_1_cook_rise_rate` | Derivative sensor | Name "Cook Rise Rate", source is the probe's internal temperature sensor, precision 1, time window 5 minutes, time unit minutes, max sub interval 1 minute |

Dropdown options for `input_select.cook_food_type`, entered exactly like this (the automation matches the text):

```
Ham, fully cooked reheat (140)
Ham, leftover or repackaged (165)
Ham, fresh uncooked (145)
Pork loin, tenderloin, chops (145)
Beef, veal, lamb roasts or chops (145)
Ground meats (160)
Poultry, all cuts (165)
Fish and shellfish (145)
Leftovers or casseroles (165)
Custom target
```

"Custom target" leaves the target number alone so you can type your own.

The derivative sensor gets an entity ID from its name, so rename it to `sensor.kitchen_thermopro_1_cook_rise_rate` or update the references.

## What's here

| File | Contents |
|---|---|
| [meat_probe_cooking_monitor.yaml](meat_probe_cooking_monitor.yaml) | The automation, in the same format as `automations.yaml` |
| [cooking_monitor_dashboard.yaml](cooking_monitor_dashboard.yaml) | The dashboard section (header, internal temp tile, five small tiles, controls, 6 hour history graph) |

**Automation:** create a new automation, switch to YAML mode, and paste in everything except the first `- id:` line.

**Dashboard:** in a sections view, edit the dashboard, add a section, open its menu, choose Edit in YAML, and paste in the file.

## Things to change for your setup

* **Probe entities.** Mine are `sensor.kitchen_thermopro_1_probe_1_internal_temperature`, `..._ambient_temperature`, `..._battery` and `sensor.thermopro_1_probe_1_signal_strength`. Replace them with yours in both files.
* **Notifications.** The automation sends alerts through my own scripts, `script.notify_alert` and `script.notify_clear`, which are not included. Replace those steps with `notify.mobile_app_<your_phone>` actions. The data fields (message, title, tag, channel, importance, priority, ttl, actions, sticky, color, icon) are the standard Android companion app options. `target: watch` sends to my watch and can be dropped.
* **Speakers.** Replace `media_player.bedroom_speaker_cast` and `media_player.living_room_display_cast`, and adjust or remove the volume steps.
* **TTS.** Uses `tts.home_assistant_cloud` with the JennyNeural voice. Swap in your own TTS entity if needed.

## Notes

* Target temperatures come from the USDA FSIS Safe Minimum Internal Temperature Chart.
* The stall alert only fires once internal temperature is over 60 °F, because a cold ham normally sits flat for about 20 minutes at the start of a cook.
* When the probe goes back in its charger, Home Assistant takes about 8 minutes to mark it unavailable. So the "probe lost" alert really fires around 13 minutes after the signal stops, and the auto disarm fires around 38 minutes. That delay is intentional, so short Bluetooth dropouts never cause a false alarm.
* This is a snapshot. My live copy is in [HA-Automations](https://github.com/criterion67/HA-Automations) and may change.
