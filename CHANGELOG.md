# Changelog

## Unreleased

- Relicense from PolyForm Shield 1.0.0 to PolyForm Noncommercial 1.0.0.
  Commercial use (for example in a hotel, holiday let or other business) now
  requires a separate licence from the author. Documentation updated to match.
- Make the HACS validation workflow step non-blocking: HACS rejects
  non-commercial licences by design, so that check is expected to fail. Other
  HACS findings remain visible in the job log.

## 0.16.6 — 2027-01-01

- Added optional lead and grace periods for calendar-controlled guest rooms.
- Kept existing rooms on exact calendar timing unless offsets are configured.

## 0.16.5 — 2026-11-28

- Stop treating quiet Z-Wave battery sensors and TRVs as failed. They report
  only on change, so a steady room could pass the 4-hour stale check and be
  dropped from heating decisions ("no usable coverage"). Z-Wave entities are
  now unhealthy only when unavailable or when their node-status sensor reports
  `dead`, with a 24-hour silence backstop. Non-Z-Wave entities keep the
  existing 4-hour stale check.

## 0.16.4 — 2026-11-09

- Show setup-save success or the precise validation/reload failure directly
  beneath the Save setup controls instead of in the page-wide top banner.

## 0.16.3 — 2026-11-09

- Tie the ZEAL panel cache identifier to the integration release version so
  Home Assistant browsers load the new Electric heat-source interface after an
  update instead of reusing an older cached panel module.

## 0.16.2 — 2026-11-09

- Keep the active ZEAL panel route registered while saved setup changes reload
  the integration, preventing Home Assistant from redirecting to a default page.
- Update the shared panel registration in place when sidebar visibility changes.

## 0.16.1 — 2026-11-09

- Add thermostat-controlled electric heat sources without a separate actuator.
- Support frost-protection schedule targets down to the physical thermostat's
  advertised minimum temperature.

## 0.16.0 — 2026-10-20

- Add opt-in per-room occupancy setback with a configurable unoccupied target.
- Add manual occupancy, Home Assistant Calendar occupancy and a manual override
  that can return to calendar control explicitly.
- Convert guest room-thermostat or physical-TRV changes into a stay-long offset
  from the underlying weekly schedule; carry it across schedule transitions and
  clear it when occupancy ends.
- Persist occupancy stay state across Home Assistant restarts and retain the
  last known state while a configured calendar is unavailable.
- Preserve existing disabled-by-default room behaviour and the established
  write-echo, delayed-device, multi-TRV, target-clamp and actuator protections.
