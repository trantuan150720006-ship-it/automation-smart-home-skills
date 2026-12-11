---
name: node-red-automation
description: Create or troubleshoot Node-RED flows for industrial or smart-home event processing and integrations.
---

# Node-RED automation

Design flows so a maintainer can follow each message from input to decision to side effect. Confirm Node-RED and node package versions before using version-specific features.

- Clarify sources, message shape, timing, destination, and the consequence of duplicate, delayed, or missing messages.
- Keep flows grouped by function and label nodes, wires, configuration nodes, and environment variables clearly.
- Validate message properties and types at boundaries. Handle malformed input, missing fields, stale values, reconnects, and retries deliberately.
- Avoid unbounded loops, duplicate injectors, and retries that can repeat non-idempotent actions. Use deduplication or state checks when appropriate.
- Keep credentials in Node-RED's credential store or deployment secret mechanism; do not place them in exported flow JSON.
- For MQTT or HTTP inputs, validate topic/path and payload before any command is issued.
- Separate observation and simulation from live output. Test with debug nodes or a mock endpoint before connecting actuators.
- Explain deployment, rollback, logging, and how to confirm the resulting state without exposing sensitive payloads.

Treat deploys and live flow changes as external side effects. Perform them only when explicitly requested for a known instance and flow.
