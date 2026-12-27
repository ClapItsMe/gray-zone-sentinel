# Architecture

Gray Zone Sentinel is a local deployment of existing monitoring tools on an Ubuntu computer. It uses a passive sensor and does not claim to inspect every household device.

## Components

| Component | Role |
|---|---|
| Suricata | Inspects visible traffic and creates structured events. |
| EveBox | Helps an operator review Suricata events and alerts. |
| Zeek | Creates network and protocol metadata logs from visible traffic. |
| ntopng | Presents traffic and flow views. |
| Redis | Supports ntopng. |
| systemd | Manages service startup and scheduled maintenance. |

## Data flow

Visible traffic is processed by the monitoring tools. Suricata writes structured events that EveBox reads. Zeek produces its own logs, and ntopng presents its own traffic views. The dashboard views are related operationally, but they do not provide identical evidence.

## Boundaries

- Passive Wi-Fi capture does not automatically provide network-wide visibility.
- VPNs and encrypted connections can conceal destinations or content from a sensor, depending on capture location and configuration.
- The deployment depends on the computer remaining awake, connected and healthy.
- An empty alert inbox is not proof that monitoring is healthy or that the network is safe.
- Local dashboards should have authentication and should not be exposed to the internet by default.

This is an explanatory overview, not an installation procedure. Actual configuration is specific to each environment and should be reviewed before use.
