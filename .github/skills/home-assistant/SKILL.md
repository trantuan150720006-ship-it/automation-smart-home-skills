---
name: home-assistant
description: Configure, explain, or troubleshoot Home Assistant dashboards, entities, integrations, scripts, and automations.
---

# Home Assistant

Create maintainable configurations that reflect actual entities and device behavior. Verify current Home Assistant syntax and integration capabilities against the installed release when they may have changed.

- Ask for the relevant entity IDs, integration, Home Assistant version, and desired behavior. Keep examples clearly marked when IDs are illustrative.
- Prefer built-in integrations and native automation actions where they meet the requirement. Keep YAML, UI-created configuration, blueprints, and package conventions consistent with the user's setup.
- Define triggers, conditions, actions, mode, restart behavior, timeouts, and fallback behavior. Avoid loops or repeated notifications caused by state flapping.
- Account for `unknown`/`unavailable`, delayed state updates, duplicate triggers, and restart/reload behavior.
- Use helpers for reusable user-configurable values and name entities clearly. Avoid hard-coded credentials, tokens, and sensitive location data.
- For dashboards, show useful state and controls with explicit confirmation of command outcomes.
- Explain how to validate configuration and inspect traces/logs. Recommend a non-critical test entity before applying an automation to locks, alarms, garage doors, heating, or other consequential devices.
- When diagnosing, inspect entity history, integration logs, automation traces, and device availability before changing unrelated components.

Do not change live device state or apply a configuration unless the user explicitly requests the action and the target is clear.
