# Ticketmaster+

**Event discovery, state-change detection and asynchronous notifications.**

A Python event-monitoring project that watches configured artists and attractions, compares event data across polling cycles, and reports meaningful changes through Discord.

> Personal engineering project · Historical implementation · Not affiliated with Ticketmaster

## Why I built it

I wanted to catch newly announced New York Knicks watch parties at Madison Square Garden during the playoffs without repeatedly checking event listings. That turned into a broader engineering problem: monitor multiple attractions, distinguish genuinely new information from unchanged data, and deliver useful alerts even when a notification request fails.

## Engineering highlights

| Component | Implementation |
| --- | --- |
| Discovery | Polling and event lookup through the Ticketmaster Discovery API |
| Event modeling | Structured attraction, venue and event representations |
| Change detection | New events, ticket-status changes, price changes and sale-date changes |
| Orchestration | Asyncio-based monitoring, heartbeat and shutdown coordination |
| Persistence | Local JSON snapshots for restart-aware monitoring |
| Notification delivery | Discord embeds and a disk-backed retry queue |
| Deployment | Python 3.13 container and volume-backed state |

## Architecture

```mermaid
flowchart TD
    A[Configured attractions] --> B[Monitor orchestrator]
    B --> C[Event monitor]
    B --> D[Status monitor]
    C --> E[Discovery API client]
    D --> E
    C --> F[Change detection]
    D --> F
    F <--> G[Persisted event state]
    F --> H[Discord notifier]
    H <--> I[Retry queue]
```

The diagram focuses on the event-monitoring subsystem rather than the repository's historical browser and transport experiments.

## Repository guide

| Path | Responsibility |
| --- | --- |
| [main.py](main.py) | Configuration and async application entry point |
| [api/](api/) | API client and endpoint definitions |
| [models/](models/) | Attraction, event and venue models |
| [monitors/](monitors/) | Discovery, status checks and lifecycle orchestration |
| [notifications/](notifications/) | Formatting, sending and queuing notifications |
| [utils/state.py](utils/state.py) | Persistent monitor state |
| [Dockerfile](Dockerfile) | Container packaging |

See [engineering notes](docs/engineering-notes.md) for state transitions, reliability trade-offs and a future validation plan.

## Development and status

The original runtime targets Python 3.13 and uses asyncio, aiohttp and curl_cffi. The repository includes historical configuration and packaging files. It is not a currently verified production service.

The legitimate data interface for a future supported deployment is the [Ticketmaster Discovery API](https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/), used within its documented permissions and rate limits. Do not use multiple credentials to circumvent quotas or use the historical browser, cookie or challenge-related experiments to bypass access controls. Complete purchases through the official ticketing interface.

The repository still contains those experiments and compiled artifacts; this documentation update does not remove or validate them. Do not execute unreviewed binaries or expose credentials. No current live integration, delivery guarantee, automated coverage or throughput claim is made.

## Author

[Habib](https://github.com/hxbib) · [GitHub portfolio](https://github.com/hxbib)

Ticketmaster+ is an independent project and is not endorsed by Ticketmaster or Madison Square Garden.
