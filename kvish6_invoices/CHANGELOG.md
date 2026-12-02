# Changelog

## 1.0.1 – 2026-12-02
- service.kvish6.co.il often drops or times out connections. A check now retries twice (after 30 s and 2 min).
- If the site is still unreachable, the sensor keeps the last result (attribute `stale: true`) instead of `error`.
- A notification is sent only if the site has been unreachable for 6 hours.

## 1.0.0 – 2026-11-21
- First version: open Kvish 6 invoices (`sensor.kvish6_open_invoices`) with ID + password login.
