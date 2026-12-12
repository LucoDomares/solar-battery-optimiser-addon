# Changelog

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
