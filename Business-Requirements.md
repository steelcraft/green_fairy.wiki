# Project goals

## Primary goal:
* Provide an automatic, reliable and cost‑effective plant care system (irrigation, soil/climate monitoring) to maintain plant health and optimize water and labor usage.

## Secondary goals:
* Reduce labor required for manual watering.
* Provide alerts and transparent reporting on plant status and system health.
* Ensure scalability and ability to integrate with smart‑home/farm systems.

# Scope

## Included:
* residential and small commercial sites — lawns, ornamental plantings, shrubs, fruit trees, flower beds.

## Excluded:
* climate‑controlled greenhouses (optional in the future)
* large agricultural irrigation

# Stakeholders
* Property owners / end users.
* Technical support / installers / installation crews.

# Success criteria (measurable)

* Proportion of time target soil moisture is maintained within ±10% — ≥80% during scheduled periods.
* Mean time to detect an incident (leak/failure) — ≤5 minutes from anomaly start.
* System availability (controller + cloud service) — ≥99% per month (excluding scheduled maintenance).
* Technical support response time for critical incidents — ≤4 hours.

# Priorities: MUST / SHOULD / COULD / WON’T
## MUST:
* Automatic zone on/off according to schedule.
* Control based on soil moisture sensor readings.
* Alerts on errors (valve failed to open, leak detected, loss of communication).
* Minimum 4 controllable zones with ability to scale to ≥16.
* Local and remote control (Wi‑Fi, web/mobile app).
* Rain shutoff (rain sensor or weather integration).
* Event and metrics logging (store at least 30 days).

## SHOULD:
* Flow meter for leak/anomaly detection.
* Support for multiple watering profiles (lawn/trees/flowers).
* Integration with external weather service and/or smart home (MQTT, REST API).
* Manual control mode and emergency shutdown.

## COULD:
* GSM as a backup communication channel.
* ML/analytics to optimize watering from historical data.
* Visual site map showing zones and sensor locations.

## WON’T (in current release):
Full agronomic control (fertilization, pH) — option for future versions.