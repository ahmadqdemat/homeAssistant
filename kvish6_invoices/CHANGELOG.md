# Changelog

## 1.0.2 – 2026-12-02
- Checks once a day by default (`check_interval_hours: 24`).
- If a check fails, it's retried every `retry_hours` (default 6) until it succeeds, then back to the daily schedule.
- While the site is unreachable the sensor keeps the last result (attribute `stale: true`) instead of `error`.
- A notification is sent only if the site has been unreachable for 12 hours.

## 1.0.0 – 2026-11-21
- First version: open Kvish 6 invoices (`sensor.kvish6_open_invoices`) with ID + password login.
