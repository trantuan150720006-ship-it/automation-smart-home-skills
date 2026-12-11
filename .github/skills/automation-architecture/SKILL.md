---
name: automation-architecture
description: Plan or review industrial automation architectures, requirements, interfaces, and commissioning evidence. Use for new control-system scopes or cross-discipline design decisions.
---

# Automation architecture

Turn the user's process goal into a clear, bounded control-system design. Keep process requirements, control behavior, interfaces, and verification evidence connected.

- Establish the process objective, operating modes, constraints, known hazards, and acceptance criteria. Mark assumptions and unresolved inputs.
- Identify boundaries between PLCs, drives, robots, instruments, HMI/SCADA, safety systems, and external services. State which system owns each value and command.
- Describe sequences as observable states and transitions. Define permissives, interlocks, fault behavior, restart behavior, and manual or maintenance modes where relevant.
- Capture I/O, communications, alarms, and operator actions at the level needed for the requested deliverable. Keep tag names and units consistent.
- Separate standard control from safety functions. Do not claim a standard PLC, network, or software interlock provides a safety-rated function.
- Make degraded communications, power loss, stale data, and sensor failure behavior explicit when they affect the process.
- Provide a traceable verification plan: requirement, test stimulus, expected response, and recorded evidence. Distinguish design review from field commissioning.
- Ask for the missing site-specific facts that materially affect a design; otherwise proceed with labeled assumptions.

Do not initiate writes to live controllers, devices, or cloud services unless the user has specifically requested that action and the target and change are clear.
