# Operations and lessons learned

## Routine review

1. Confirm that the sensor is awake, connected and capturing traffic.
2. Check that services remain stable, detection rules are loaded and logs are current.
3. Confirm that EveBox receives current events. A quiet alert inbox may simply mean that no rule matched.
4. Review the Zeek and ntopng views independently where useful.
5. Check maintenance results, storage usage and log retention periodically.

Service status by itself does not establish that capture and event ingestion are working. A useful check compares packet counters and recent event timestamps over time.

## Lessons learned

- A monitoring service can appear active even when its capture configuration is incorrect.
- The selected interface, process stability, rule load and current event records are separate checks.
- A service restart and a reboot are different tests of persistence.
- A dashboard can show normal events without a new security alert.
- A period with missing telemetry should be documented as a coverage gap.
- Encryption and sensor placement affect what can be observed.

## Current boundaries

This project is a case study, not an independently audited security product or an automatic firewall. The initial deployment and a recovery have been documented. Ongoing health, retention and scheduled maintenance require continued verification.

Please operate monitoring software only on systems and networks you own or are authorized to monitor. Avoid publishing production logs, secrets or sensitive configuration.
