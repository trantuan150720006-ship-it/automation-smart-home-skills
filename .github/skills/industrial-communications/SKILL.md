---
name: industrial-communications
description: Design, explain, or troubleshoot industrial networks and protocols such as Modbus, PROFINET, EtherNet/IP, OPC UA, and serial links.
---

# Industrial communications

Diagnose communication behavior from topology, addressing, configuration, and observed data. Confirm the actual protocol variant, device role, and vendor implementation before prescribing settings.

- Draw or describe the path from producer to consumer, including gateways, switches, serial converters, firewalls, and protocol boundaries.
- Record device roles, addresses, ports, baud/parity/stop bits where applicable, update rates, timeouts, and ownership of each data point.
- For Modbus, verify unit ID, function code, register offset convention, data type, word/byte order, scaling, and exception responses.
- For OPC UA, verify endpoint, namespace, node identity, data type, sampling/publishing rates, certificate trust, and access policy.
- For PROFINET or EtherNet/IP, check device identity, project configuration, name/address assignment, connection state, update time, and diagnostics using the relevant vendor tools.
- Distinguish link status from application-level data freshness. Check counters, timestamps, retries, error codes, and stale-value handling.
- Make network changes one at a time and preserve the known-good configuration. Treat segmentation, multicast, redundancy, and time synchronization as design choices tied to the plant topology.
- Prefer read-only diagnostics first. State when a test may interrupt control or require a maintenance window.

Do not expose credentials, private keys, or production network details in generated examples or public artifacts.
