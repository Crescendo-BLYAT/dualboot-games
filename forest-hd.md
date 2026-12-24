<div align="center">

# **🌳 Forest HD — RealWeather & RealWinter**

[![Version](https://img.shields.io/badge/Version-1.7.8%20LIVE-success)](#)
[![Weather](https://img.shields.io/badge/Weather-Open--Meteo-blue)](#)
[![Winter](https://img.shields.io/badge/Feature-RealWinter%20(GPS)-informational)](#)

</div>

Enhanced with live weather and real winter data powered by Open-Meteo.

---

## What Changed

### `v1.7.8`
- **Storm driver fix:** Previously, storms only lasted a few minutes because of an internal schedule. The storm schedule is now disabled so storms last as long as the forecast says—triggered on real stormy/thunderstorm conditions.
- **Lightning tuning:** Lightning is bundled with storms, so regular rain now shows **2 flash clusters per minute** (toned down from **8**, which is reserved for storms).

### `v1.7.6`
- **Random Weather removed:** Removed from settings so **Real Weather** is the sole weather control. The native engine's built-in weather switch can't be deleted, so Real Weather drives it with live Open-Meteo conditions (rain, fog, and storms).
- **Weather update frequency:** Options range from every **1 hour** to every **6 hours**.
- **Environment toggle hidden:** Removed from settings. The Winter scene now switches on automatically based on the hemisphere your GPS puts you in (Northern: Dec–Feb, Southern: Jun–Aug).
- **Permissions:** Requests location when you open settings (internet and network-state permissions are already included). No background location added, so Android's *"While using the app"* option is enough.
- **Modernised intro page:** The intro menu now matches *Christmas HD*.

## Things to Know

- **RealWinter & the Southern Hemisphere:** Because I'm in the Southern Hemisphere, Winter won't appear until **June** (running June–August).
- **Tropics exclusion:** Winter only activates outside the tropics (more than **23.5°** from the equator) during that hemisphere's winter months.
- **No location yet:** Until the app gets a location lock, it displays the standard scene.
- **Month-only rule:** Dropped the old rule where snowy weather forced Winter. Winter now strictly follows the calendar months.
- **Manual toggle:** The **Real Weather** on/off toggle is still available if you ever want no weather at all. *(Let me know if you'd rather have it always on.)*
- **Changing the month manually:** If you toggle the Winter scene by changing your phone's month, the wallpaper updates on the next refresh (up to 6 hours), or sooner if you reopen it.

---

<div align="center">
  All credits to <strong>DualBoot Games</strong>.
</div>
