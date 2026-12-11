---
name: smart-home-integrations
description: Plan or troubleshoot smart-home connectivity across Matter, Thread, Zigbee, Z-Wave, MQTT, and local device APIs.
---

# Smart-home integrations

Choose an integration path based on device support, controller compatibility, local operation, reliability, and maintainability. Protocol details and product support change; verify current device firmware and controller documentation.

- Identify exact device model, firmware, coordinator/controller, platform version, and required features before assuming compatibility.
- Explain the roles of Matter, Thread, Wi-Fi, Bluetooth, Zigbee, Z-Wave, and MQTT rather than treating them as interchangeable.
- For Matter, check fabric/controller support, commissioning path, required border router for Thread devices, and feature clusters exposed by the device.
- For Zigbee and Thread, check radio channel, channel overlap, coordinator/border-router placement, router coverage, and network joining process.
- For Z-Wave, check regional frequency, controller compatibility, inclusion/exclusion state, and mesh routing.
- For MQTT, define broker, topic structure, payload schema, retained/QoS behavior, availability, and access control. Avoid wildcard subscriptions that trigger unintended actuation.
- Prefer local control where it satisfies the requirement. Identify cloud dependence, internet failure behavior, and account or service dependencies.
- Keep network keys, pairing codes, credentials, and private endpoints out of shared examples and logs.
