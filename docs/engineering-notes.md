# Engineering notes

## Monitoring subsystem

The system separates event discovery from status rechecks. `MonitorOrchestrator` coordinates the lifecycle, while attraction, event and venue models carry upstream information into the monitoring layer.

Conceptually, an observation is compared with the previously known event state. A new event, changed sale status, price change or changed sale date may produce a notification. An unchanged observation should not generate another change alert.

## Delivery and persistence

`StateManager` persists local monitor state. `WebhookQueue` exposes operations for loading, saving, enqueuing and retrying pending notifications. This separates transient notification failures from the main polling workload.

The existence of a persisted queue does not demonstrate exactly-once delivery. A crash around delivery and state persistence can create ambiguous outcomes; these require explicit tests and documented semantics.

## Operational trade-offs

The project uses asyncio and separates models, API access, monitors, notifications and utilities. This makes the core easier to reason about than a single large polling script. However, the historical repository also contains multiple experimental browser extensions, binaries and transport-related components that do not belong in a minimal event-monitoring distribution.

The Docker health check currently verifies that process 1 exists. It does not verify recent successful discovery or notification delivery. Dependencies are only partially pinned. These are limitations, not production-readiness claims.

Any future live integration should use authorized API access with a single documented quota budget, honor provider responses, avoid access-control circumvention and leave ticket purchasing to the user.

## Verification roadmap (not implemented by this refresh)

| Area | Proposed offline check |
| --- | --- |
| Event transitions | Recorded or synthetic event fixtures for new, changed and unchanged observations |
| Models | Missing, optional and malformed upstream fields |
| State | Restart behavior and corrupted-state handling |
| Notifications | Mock delivery, transient failures and duplicate observations |
| Lifecycle | Task cancellation and graceful shutdown |
| Health | Last successful poll and queue age as diagnostic signals |
| Packaging | Remove unrelated artifacts, lock dependencies and add CI |

No runtime benchmarks or test results are claimed. The documentation describes the historical implementation and identifies future work.
