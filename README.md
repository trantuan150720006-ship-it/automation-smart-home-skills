# Automation & Smart Home Agent Skills

A portable collection of Agent Skills for industrial automation and smart-home engineering. Each skill uses the open `SKILL.md` format and lives under `.github/skills/`, which VS Code supports for repository-level GitHub Copilot skills.

## Skills

### Industrial automation

- `automation-architecture` — scope control systems, interfaces, requirements, and commissioning evidence.
- `plc-engineering` — design and review PLC sequences, interlocks, and structured logic.
- `industrial-communications` — plan and troubleshoot industrial protocols and networks.
- `instrumentation-control` — select, scale, and diagnose instruments and control loops.
- `hmi-scada` — build operator workflows, alarms, trends, and clear status displays.
- `industrial-troubleshooting` — isolate automation faults from evidence and plan safe checks.

### Smart home and IoT

- `home-assistant` — configure Home Assistant entities, automations, dashboards, and integrations.
- `esphome-iot` — build maintainable ESPHome configurations for connected devices.
- `smart-home-integrations` — connect Matter, Thread, Zigbee, Z-Wave, MQTT, and local APIs.
- `node-red-automation` — create maintainable event-driven flows and integrations.
- `iot-security` — assess and improve smart-home device and network security.

## Use in VS Code

Open this repository in VS Code with the GitHub Copilot harness. Copilot discovers project skills from `.github/skills/`. In the Agent Customizations editor, review the Skills list or invoke a skill from chat with `/` followed by its name. If using a Codex harness, enable the experimental Codex integration in VS Code; Codex also supports its native `.agents/skills/` location.

To reuse skills across workspaces, copy the individual skill folders into the personal skill directory for your agent. VS Code Copilot uses `~/.copilot/skills/`; Codex uses `~/.agents/skills/`.

## Notes

These skills provide engineering guidance. They do not replace site standards, device manuals, hazard analysis, electrical isolation, or commissioning approval. Confirm actual equipment, firmware, network topology, and applicable safety requirements before making changes to live systems. Do not put credentials, tokens, or private network secrets in skill files.
