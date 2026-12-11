---
name: esphome-iot
description: Build, explain, or troubleshoot ESPHome device configurations, sensors, actuators, and Home Assistant connectivity.
---

# ESPHome and connected devices

Use the user's board, ESPHome version, wiring, and component requirements. Check version-sensitive component options against current ESPHome documentation before relying on them.

- Confirm board/model, framework, pins, voltage levels, sensor/actuator interface, power budget, and installation environment.
- Keep secrets in ESPHome's supported secrets mechanism and out of shared YAML, logs, and repository commits.
- Separate sensor setup, calibration/filtering, derived values, and exposed entities. State units, update interval, and expected precision.
- For GPIO, relay, PWM, I2C, SPI, UART, and one-wire components, verify pin capabilities, bus wiring, pull-ups, and electrical limits for the exact board.
- Define startup state, safe output state on reboot or loss of connectivity, watchdog behavior, and recovery strategy.
- Use filters only to address a known noise or sampling issue; explain their effect on latency and transient response.
- Recommend compile/validation first, then bench testing with low-risk loads and observed logs before installation.
- Diagnose from compile output, boot logs, API/Wi-Fi status, component readings, and wiring evidence; avoid changing multiple components at once.

Do not connect mains loads or safety-critical devices based only on a software example. Confirm electrical design and isolation separately.
