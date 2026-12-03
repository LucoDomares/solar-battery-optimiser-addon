[Visit tnkrgy website](https://tnkrgy.com.au)

# tnkrgy Solar Battery Optimiser

Plans and drives a GoodWe ET-family home battery over your local network, using
plans from the tnkrgy optimiser service.

**Links:** [tnkrgy.com.au](https://tnkrgy.com.au) · [Add-on repository](https://github.com/LucoDomares/solar-battery-optimiser-addon)

## Install

1. In Home Assistant, open **Settings → Apps → Add-on Store**.
2. Open the **⋮** menu and choose **Repositories**.
3. Add `https://github.com/LucoDomares/solar-battery-optimiser-addon`.
4. Open **tnkrgy Solar Battery Optimiser** and select **Install**.

No Samba share or file copying is required. The add-on pulls a prebuilt
multi-architecture image and supports 64-bit Home Assistant OS installations,
including Raspberry Pi 4 and Pi 5.

## Configure

See the **Documentation** tab for the full configuration table. The add-on
starts in monitor-only mode; it will only watch and log until you change
`monitor_only_mode` to `false`.

## Support

<https://tnkrgy.com.au> · <hello@tnkrgy.com.au>
