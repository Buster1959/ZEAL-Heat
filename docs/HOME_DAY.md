# Home Day and Working from Home in ZEAL-Heat

Agreed design · 21 December 2026 · Planned, no change to the running controller

[Core Home Day policy](https://github.com/Buster1959/ZEAL/blob/main/docs/HOME_DAY.md) defines precedence, automatic triggers, expiry and rollout. Keep those rules in Core. Use this document for Heat configuration, migration and regression tests.

## Room setup and display

Add Home Day and Working from Home preferences to the visual room scheduler. Offer normal weekday, Saturday, Sunday, custom schedule or fixed temperature. Default Home Day to Sunday for occupied rooms and WFH to the normal day until configured. Let users select participating rooms. Explain that a linked day follows edits and a copied custom schedule is independent.

Expose Home today, WFH today, Home tomorrow and cancellation through Quick Change. Preview start, end and affected rooms. Show the winning reason and next change on each room, for example “Office · 21 °C · Working from Home until 18:00 · then 16 °C”. Explain exclusions such as a vacant guest room.

The migrated Heat module consumes Core's resolved policy and returns normal heating intents. Keep one setpoint writer. Preserve weekly schedules, guest rules, existing boosts and manual holds during migration. Do not co-install standalone Heat and Core on the same HA instance while both own the zeal domain.

## Regression scenarios

Use an office scheduled at 16 °C on weekdays, WFH at 21 °C, a lounge following Sunday on Home Days and a vacant guest room set back to 12 °C. These are test values.

| Scenario | Expected result |
| --- | --- |
| Bank holiday Monday | Lounge follows Sunday, guest room stays at 12 °C. Tuesday resumes its own schedule. |
| Ordinary WFH Wednesday 07:00–18:00 | Only the office warms. At 18:00 apply the current Wednesday target. |
| WFH overlaps Home Day | Office follows WFH, lounge follows Sunday. When WFH ends the office follows any applicable Home Day. |
| Boost ends during WFH | Re-evaluate the office and resume WFH if still active. |
| Away starts during Home Day | Away takes precedence over both profiles. Safety protections remain active. |
| Restart or cancellation | Recompute live targets without duplicate commands. Cancelled occurrences stay cancelled. |

Compare simulated Heat outputs against the standalone weekly controller with profiles disabled before migration.
