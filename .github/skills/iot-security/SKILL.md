---
name: iot-security
description: Review and improve smart-home or IoT security across devices, accounts, network segmentation, updates, and remote access.
---

# IoT security

Give practical, prioritized security guidance based on the user's actual devices and threat model. Avoid requesting or reproducing secrets.

- Inventory devices, firmware support status, controllers, cloud accounts, remote access paths, and data collected.
- Prioritize unique passwords, MFA where available, timely updates, secure account recovery, and removal of unused integrations and accounts.
- Separate untrusted IoT devices from sensitive clients where practical, while preserving the specific local discovery and control traffic required by the design.
- Prefer local control and least-privilege integrations where they meet the need. Review API tokens, MQTT ACLs, service accounts, and exposed ports.
- Check remote access for authentication, encryption, update support, and unnecessary public exposure. Prefer a maintained, authenticated access method over router port forwarding.
- Consider default credentials, insecure pairing windows, unsupported devices, debug interfaces, and physical access.
- Explain trade-offs and the risk reduced by each change. Give reversible steps and a way to verify connectivity afterward.
- Never ask the user to paste passwords, private keys, recovery codes, or full access tokens. Redact those values from examples and diagnostic output.
