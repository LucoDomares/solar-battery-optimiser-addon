# Changelog

## 0.6.10

- The household load forecast now averages the last 5 days (the same window the forecast-accuracy learning uses) instead of 28 days, so the overnight reserve reflects recent use rather than a stale monthly average.
- Export guard adjustments (lifts and trims) are spaced 15 minutes apart instead of 30, so the meter follows the target more closely as the sun fades.

## 0.6.9

- The export guard's dead band is narrowed from 800 W to 400 W, so the meter is held closer to the target between corrections.

## 0.6.8

- A re-planned export segment keeps its settled setpoint when the target has not changed, instead of re-seeding from the forecast and jumping back to the 6 kW clamp.
- A new export segment's first apply clears the previous segment's adjustment cooldown, so its forecast seed is settled in one correction.
- Guard loop tests cover the cooldown, proportional lifts and trims, reserve clears and re-plans.

## 0.6.7

- Guard adjustments (lifts and trims) are spaced at least 30 minutes apart, so ordinary load changes no longer churn the inverter's setpoint.
- Lift and trim steps are proportional: one correction takes the whole gap or excess.
- The live guard's dead band stays 800 W wide when the site export limit is in play.
- A re-planned segment is applied in one power write instead of clearing to AUTO first.

## 0.6.6

- The live export guard now enforces the site's export limit: the meter target and its trim ceiling are capped at the configured kW.

## 0.6.5

- Plan and control steps now name the planned export; the register probe stays in the add-on log.
- Export windows account for solar still generating, so they open at the right power instead of the ceiling.
- The inverter's discharge mode is written once per window rather than on every adjustment.
- The live guard lifts the power back when export falls short of the target as the sun sets.

## 0.6.4

- Honour the site's export dry-run flag: log the would-be run, never write the EMS registers.

## 0.6.3

- Plan log no longer calls scheduled exports "monitor-only"; it names the day.

## 0.6.2

- Execute the optimiser's export runs: forced discharge in the peak window with a live guard.

## 0.6.1

- Log the EMS/export registers each cycle (read-only) to identify the forced-discharge path.

## 0.6.0

- Observe and log the optimiser's planned export runs (monitor-only; no inverter writes yet).

## 0.5.16

- Header link points at the add-on repository; the Info tab links to the tnkrgy website.

## 0.5.15

- Show both the product page and add-on repository links on the Info tab.

## 0.5.14

- Point the add-on page link at the tnkrgy website.

## 0.5.13

- Generalised the public copy around local inverter communication.

## 0.5.12

- Public add-on repository with a prebuilt multi-architecture container image
  (`linux/amd64`, `linux/arm64`).
- Home Assistant pulls the image directly; no local build or Samba copy.
