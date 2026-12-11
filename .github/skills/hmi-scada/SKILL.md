---
name: hmi-scada
description: Design or review HMI and SCADA operator workflows, alarms, trends, navigation, and control feedback for industrial systems.
---

# HMI and SCADA

Make the operator's next decision clear while preserving context and accurate feedback about equipment state.

- Identify users, tasks, operating modes, abnormal situations, and the decisions the screen must support.
- Show process state, units, quality, and freshness. Do not imply a command succeeded until feedback confirms the resulting state.
- Use consistent navigation, tag names, units, alarm priorities, and visual conventions. Reserve strong color for meaningful status or abnormal conditions.
- Design alarms around an actionable response: cause, consequence, priority, and operator action. Avoid duplicating alarms for one underlying fault.
- Separate alarm notification from historical trends and routine status. Use time ranges and units that help diagnose the process.
- Make command controls deliberate: show current state, intended action, permissives, confirmation where consequence warrants it, and rejection reason.
- Consider loss of communications, stale data, role permissions, screen size, and operator workload.
- Review screens against representative normal, startup, shutdown, fault, and recovery scenarios.

Never recommend suppressing or hiding alarms as a substitute for resolving their cause or rationalizing them through the site's process.
