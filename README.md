# Gray Zone Sentinel

Gray Zone Sentinel is a documentation-first case study of a local, passive network monitoring workflow built with established open-source and community tools. It brings together independent network telemetry, rule-based event detection and dashboards on an Ubuntu laptop.

## What the project does

- Uses Suricata to inspect traffic available to the sensor and generate structured events.
- Uses EveBox to organize and review Suricata events and alerts.
- Uses Zeek to capture network and protocol metadata where visible.
- Uses ntopng to explore network traffic and flow trends.
- Uses Redis and systemd as supporting services for operation and maintenance.

## Architecture

```mermaid
flowchart LR
    T[Traffic visible to the sensor] --> S[Suricata]
    T --> Z[Zeek]
    T --> N[ntopng]
    S --> E[EveBox]
    N <--> R[Redis]
```

## Project scope

This repository describes a personal integration and operational workflow. The individual monitoring applications are developed and maintained by their respective projects. This repository is not a turnkey installer.

The sensor observes only traffic available to its capture interface. Other devices may be outside its view. VPNs and encrypted protocols limit visibility into traffic contents. The laptop must be on, awake and connected to collect data. Alerts require investigation and do not by themselves prove compromise or blocking.

## Documentation

- [Architecture](docs/architecture.md)
- [Operations and lessons learned](docs/operations.md)

## Status

The initial deployment and a recovery after a configuration issue have been documented. Follow-up checks and longer-term observation are ongoing. See the operations page for limitations.

## Acknowledgments

This project uses third-party software. See [Suricata](https://suricata.io/), [EveBox](https://evebox.org/), [Zeek](https://zeek.org/), [ntopng](https://www.ntop.org/products/traffic-analysis/ntop/) and [Redis](https://redis.io/) for their documentation and applicable licensing terms.
