# tnkrgy Solar Battery Optimiser — Home Assistant add-on

**Links:** [tnkrgy.com.au](https://tnkrgy.com.au) · [Add-on repository](https://github.com/LucoDomares/solar-battery-optimiser-addon)

This repository is the public Home Assistant add-on repository for the tnkrgy
Solar Battery Optimiser. It contains the add-on manifest and documentation; the
application source is maintained privately. The add-on runs a prebuilt container
image published to GitHub Container Registry.

This is a Home Assistant **add-on repository**, not a HACS repository. 

## Requirements

- Home Assistant **OS** or **Supervised** (the add-on store is not available on
  Home Assistant Container or Core).
- A 64-bit Home Assistant installation. This includes Raspberry Pi 4 and Pi 5
  running the 64-bit Home Assistant OS. A 32-bit Pi installation is not supported.
- A GoodWe ET-family inverter reachable on your home network with local control enabled.
- A Home Assistant sensor that tracks whole-home power.
- A tnkrgy account and a site API key.

## Install

1. In Home Assistant, open **Settings → Apps → Add-on Store**.
2. Open the **⋮** menu and choose **Repositories**.
3. Add:

   ```text
   https://github.com/LucoDomares/solar-battery-optimiser-addon
   ```

   Or use the one-click add-repository link:

   https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FLucoDomares%2Fsolar-battery-optimiser-addon

4. Find **tnkrgy Solar Battery Optimiser** under **Local add-ons**, open it, and
   select **Install**.
5. Open the **Configuration** tab and fill in the options described below.
6. Keep `monitor_only_mode` on for the first cycles, then turn it off when you are
   happy with the plans.

No Samba share or manual file copying is required.

## Configuration

| Option | What to enter |
|---|---|
| `load_power_entity_id` | Your whole-home power sensor, e.g. `sensor.house_power`. Required. |
| `inverter_brand` | `GoodWe ESA` (the only supported family today). |
| `inverter_host` | Your inverter's LAN IP address. Required. |
| `inverter_port` | `502` unless your inverter is configured differently. |
| `battery_capacity_kwh` | Your battery's usable capacity in kWh. Must match the value in the tnkrgy portal. |
| `monitor_only_mode` | `true` for watch-only. Set to `false` only when you are ready to let the add-on control the battery. |
| `planning_start_time` | Earliest local time the add-on may act, e.g. `06:00`. |
| `pv_power_entity_id` | Optional actual PV power sensor, used only to score forecast accuracy. |
| `planner_endpoint` | `https://api.tnkrgy.com.au` (the API host, not the portal). |
| `planner_site_id` | The Site ID from the tnkrgy portal. Required. |
| `planner_api_key` | The site API key from the tnkrgy portal. Required. |

The cumulative-energy and instantaneous-power entity IDs default to the entity
names used by the GoodWe Home Assistant integration. Override them if your
entities are named differently.

## Updates

Home Assistant checks this repository for a new add-on version. When a new
version is published, the add-on store shows an **Update** button.

## Support

- Portal and account: <https://tnkrgy.com.au>
- Email: <hello@tnkrgy.com.au>

The container image is public so Home Assistant can pull it without registry
credentials. The application source is not published in this repository.
