<p align="center">
  <img src="custom_components/zeal/brand/icon.png" width="112" height="112" alt="ZEAL-Heat icon">
</p>

<h1 align="center">ZEAL-Heat</h1>
<p align="center"><strong>INTELLIGENT HEATING FOR THE SPACES YOU LIVE IN.</strong></p>

<h2 align="center">One intelligent place for the heating in your whole home</h2>

<p align="center">
  <strong>Zoned, Efficient, Adaptive, Learning.</strong><br>
  ZEAL-Heat brings heating control, room scheduling, temporary changes and clear
  demand information together inside Home Assistant.
</p>

<p align="center">
  <a href="#see-zeal-in-action">See ZEAL-Heat in action</a> ·
  <a href="#install-zeal">Install with HACS</a> ·
  <a href="../../wiki">Read the user guide</a>
</p>

> **Pre-V1 preview.** ZEAL-Heat is undergoing live testing and is not yet the
> production `1.0.0` release. Its core heating controls and Schedule Adaptation
> are implemented; Room Thermal Response remains in development. Test releases
> with dummy or spare equipment before unattended use.

## Heating control without the patchwork

Many smart-heating installations grow into a collection of thermostats,
schedules, helpers and automations. ZEAL-Heat provides one guided Home Assistant
integration that understands the relationship between the heat source, each
heating zone and every room within it.

| One ZEAL-Heat integration | What it gives you |
|---|---|
| **Universal zone control** | Coordinate rooms and zone actuators across air-source heat pumps, modulating or conventional boilers, and other hydronic heat sources. |
| **Guided setup** | Build zones from familiar Home Assistant Areas, then select the actuator, TRVs and temperature sensors already in your home. |
| **Visual scheduling** | Shape a seven-day temperature schedule for every room with graphical timelines and simple copy controls. |
| **Demand at a glance** | See which rooms need heat, which are satisfied, and whether the zone actuator is actually running. |
| **Everyday overrides** | Make a Quick Change for selected rooms or set Away mode without damaging the saved weekly schedule. |
| **Selectable learning** | Let ZEAL-Heat observe repeated household choices and offer reviewable Schedule Adaptation suggestions. Learning remains under administrator control. |
| **Native history** | Record room demand alongside temperature, setpoint and actuator state for inspection with Home Assistant's own History tools. |

## Clear answers, room by room

The Overview separates two questions that are often confused:

- **Does a room want heat?** ZEAL-Heat compares its effective setpoint with its
  measured temperature and accounts for room-level exclusions such as an open
  window or door.
- **Is the heating actuator on?** ZEAL-Heat shows the real Home Assistant switch
  state independently, so a re-enable delay, manual override or safety hold is
  visible rather than disguised as “no demand”.

That makes the system useful at a glance and useful when something does not
behave as expected.

![Anonymised Home Assistant History view showing a ZEAL-Heat room's demand and actuator timeline with thermostat target and two temperature sensors](docs/images/zeal-history-room-anonymised.png)

The zone view makes the trigger equally clear across the whole circuit: compare
every room's effective demand with the real actuator and immediately see which
room called for heat.

![Anonymised Home Assistant History view showing one room demand switching on with its zone heating actuator](docs/images/zeal-history-zone-demand-anonymised.png)

## See ZEAL-Heat in action

### Set up the home you actually have

Create practical zones, attach rooms, and choose the existing Home Assistant
equipment for each room. ZEAL-Heat supports multiple TRVs and temperature sensors
per room and creates one clear room thermostat as the shared target.

![ZEAL-Heat guided zone and room setup](docs/images/zeal-zone-and-room-setup-desktop.png)

### Draw the week, instead of programming it

Every room has a seven-day graphical schedule. Adjust times and temperatures,
copy a useful pattern to selected days or rooms, and keep the final decision in
human hands.

![ZEAL-Heat graphical seven-day room schedule](docs/images/zeal-seven-day-schedule-desktop.png)

### Change the temperature without changing the plan

Quick Change applies a temporary adjustment to one room, a zone, a chosen
group, or the whole home. Choose two hours, four hours or until the next
scheduled change; the weekly schedule stays intact.

![ZEAL-Heat Quick Change controls](docs/images/zeal-quick-change-desktop.png)

### Leave home without rebuilding every schedule

Away mode can use an exact date range or follow a Home Assistant calendar,
then automatically returns control to the normal schedule.

![ZEAL-Heat Away mode with an exact date range](docs/images/zeal-away-date-range-desktop.png)

## Learning that remains accountable

Learning in ZEAL-Heat is optional. An administrator enables it, and schedule changes
are never silently committed.

### Schedule Adaptation — implemented for testing

ZEAL-Heat can identify repeated manual thermostat choices across distinct days and
turn them into a clear recommendation. An authorised person can accept, edit,
snooze or dismiss it. The evidence and outcome remain reviewable, while the
saved schedule changes only after explicit approval.

### Room Thermal Response — in development

The next learning module is designed to learn how each room warms and cools in
different outside conditions. Its first practical goal is optimum start: begin
heating early enough to reach the existing scheduled temperature at the
existing scheduled time, without moving that target or hiding the reasoning.

Thermal Response is a continuous system function, selectable by an
administrator, with Home Assistant storage and clear confidence and hold
information rather than a black-box promise.

## Designed to work with Home Assistant

- No separate web server or AppDaemon installation.
- No custom dashboard card required for the main ZEAL-Heat experience.
- Uses Home Assistant Areas and existing climate, temperature, contact-sensor
  and switch entities.
- Uses Home Assistant permissions: Overview for signed-in users; Setup for
  administrators; Schedule, Learning and Quick Change may be delegated.
- Uses Home Assistant's own persistent notifications, diagnostics, storage and
  Recorder history instead of duplicating platform services.
- Protects real heating equipment with actuator re-enable delays, unavailable
  device handling, setpoint bounds and closed-valve pump safeguards.

## Install ZEAL-Heat

[![Open ZEAL-Heat in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Buster1959&repository=ZEAL-Heat&category=integration)

ZEAL-Heat is currently installed as a HACS custom repository:

1. Open HACS and select **Custom repositories**.
2. Add `https://github.com/Buster1959/ZEAL-Heat` as an **Integration**.
3. Download **ZEAL-Heat HVAC System**, restart Home Assistant, then add ZEAL-Heat from
   **Settings → Devices & Services → Add Integration**.

For current setup instructions, permissions, testing guidance and
troubleshooting, use the [ZEAL-Heat wiki](../../wiki).

## Project status

ZEAL-Heat is an actively tested pre-V1 project. The detailed architecture, safety
contracts, test evidence and engineering decisions remain in this repository;
the wiki is the maintained source for user instructions.

- [Architecture](docs/ARCHITECTURE.md)
- [Learning roadmap](docs/LEARNING_ROADMAP.md)
- [Live test plan](TEST_PLAN.md)
- [Draft V1 release notes](docs/RELEASE_NOTES_V1_DRAFT.md)

## Licence

ZEAL-Heat is source-available under the
[PolyForm Noncommercial License 1.0.0](LICENSE). You may use, study and modify it for
noncommercial purposes; commercial use (for example in a hotel or holiday let)
needs a separate commercial licence from the author.

<p align="center"><strong>ZEAL-Heat</strong><br><em>Zoned, Efficient, Adaptive, Learning.</em></p>
