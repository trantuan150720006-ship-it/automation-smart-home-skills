---
name: plc-engineering
description: Design, explain, review, or troubleshoot PLC logic, sequences, interlocks, and I/O behavior for industrial controls.
---

# PLC engineering

Produce logic that a controls engineer can review and commission. Match the requested PLC platform and language; do not assume ladder, structured text, scan behavior, or instruction semantics are identical across vendors.

- Start with the operating sequence, modes, inputs, outputs, permissives, interlocks, faults, and reset conditions.
- Represent sequences with explicit states and transitions. Define what happens on power-up, mode change, timeout, abort, and recovery.
- Use descriptive tags, units, and comments. Distinguish raw I/O from scaled engineering values and commanded outputs from feedback.
- Make timers, latches, edge detection, retentive data, and reset behavior explicit. Avoid hidden dependence on scan order when a clearer structure is possible.
- Explain each rung or code section in terms of the machine behavior it implements. Include relevant assumptions and likely failure modes.
- Keep personnel and equipment safety functions within the appropriate safety-rated design and validation process. A normal PLC program is not a substitute.
- For code reviews, prioritize behavior-changing faults, race conditions, unsafe restart paths, missing diagnostics, and inadequate test coverage.
- Propose simulation or offline checks before field use. Identify the exact I/O and conditions needed for any commissioning test.

Never download or modify a live PLC project unless explicitly asked and the controller, project version, and change scope are unambiguous.
