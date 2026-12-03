# tnkrgy Solar Battery Optimiser

**Links:** [tnkrgy.com.au](https://tnkrgy.com.au) · [Add-on repository](https://github.com/LucoDomares/solar-battery-optimiser-addon)

Plans and drives a GoodWe ET-family home battery over your local network, using
plans from the tnkrgy optimiser service.

## Before you start

- Home Assistant OS or Supervised, on a 64-bit installation (Raspberry Pi 4/5
  with the 64-bit Home Assistant OS is supported).
- A GoodWe ET-family inverter reachable on your home network.
- A whole-home power sensor in Home Assistant.
- A tnkrgy account, Site ID and site API key.

## Configuration

| Option | Required | Description |
|---|---|---|
| `load_power_entity_id` | yes | Whole-home power sensor. |
| `inverter_brand` | yes | `GoodWe ESA`. |
| `inverter_host` | yes | Inverter LAN IP address. |
| `inverter_port` | yes | Local control port, normally `502`. |
| `battery_capacity_kwh` | yes | Usable battery capacity in kWh. Must match the portal. |
| `monitor_only_mode` | yes | `true` = watch only; `false` = control the battery. |
| `planning_start_time` | yes | Earliest local time the add-on may act. |
| `pv_power_entity_id` | no | Actual PV power sensor, used for forecast scoring only. |
| `planner_endpoint` | yes | `https://api.tnkrgy.com.au`. |
| `planner_site_id` | yes | The Site ID from the tnkrgy portal. |
| `planner_api_key` | yes | The site API key from the tnkrgy portal. |

The cumulative-energy and instantaneous-power entity IDs default to the GoodWe
Home Assistant integration's names. Override them if your entities differ.

## Monitor first

Leave `monitor_only_mode` on for the first cycles. The add-on plans and logs what
it would do without writing to the inverter. When the decisions look sensible,
set `monitor_only_mode` to `false`, save, and restart the add-on.

## Support

<https://tnkrgy.com.au> · <hello@tnkrgy.com.au>
