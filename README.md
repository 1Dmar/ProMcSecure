
<div align="center">

# 🔒 ProMcSecure

<img src="https://img.shields.io/badge/version-1.6--blueviolet?style=for-the-badge" />
<img src="https://img.shields.io/badge/minecraft-1.8--1.21-green?style=for-the-badge" />
<img src="https://img.shields.io/badge/Java-8%2B-orange?style=for-the-badge&logo=java" />
<img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" />

<br/><br/>

### A powerful secure HTTP API plugin for Minecraft servers
**Powered by ProMcBot × ProMcSecure**

*Control your Minecraft server through a highly secure REST API — execute commands, monitor players, track playtime, and more.*

[📥 Download](../../releases/latest) · [🐛 Report Bug](../../issues) · [💡 Request Feature](../../issues)

</div>

---

It connects a Bukkit-compatible Minecraft server to the ProMc backend and provides authenticated server telemetry while keeping Minecraft gameplay independent from backend availability.

## Version

**Version:** 1.6  
**Java:** Java 8 bytecode (`major version 52`)  
**API:** Bukkit-compatible

---

## Features

### Minecraft Telemetry

ProMcSecure currently sends real server telemetry for:

- `heartbeat`
- `player_count`
- `player_join`
- `player_leave`

Telemetry is generated from the Minecraft server runtime rather than simulated data.

---

## Secure Telemetry

Telemetry requests are protected using:

- Bearer authentication
- HMAC signing
- Timestamp validation
- Nonce protection
- Stable event IDs
- Server-scoped identity
- Instance-scoped identity
- Idempotent event processing
- Bounded event payloads
- Bounded batches
- Duplicate-safe delivery
- Retry-safe requests

The backend can distinguish newly accepted events from duplicate events.

---

## Reliable Delivery

ProMcSecure 1.6 includes a bounded durable local telemetry spool.

When the backend or internet connection is temporarily unavailable, telemetry can be stored locally and recovered later.

The plugin supports:

- Durable local telemetry storage
- Startup recovery
- Retry handling
- Backend timeouts
- Acknowledgement-based removal
- Asynchronous shutdown flushing
- Bounded staging queues
- In-memory fallback when the durable spool cannot accept more data

The durable spool uses a dependency-free base64/tab record format.

---

## Performance

Network and telemetry persistence operations are designed to avoid blocking the Minecraft main thread.

Filesystem operations such as telemetry writing, recovery, syncing, and shutdown draining are handled asynchronously where implemented.

Backend outages therefore do not stop normal Minecraft gameplay.

---

## Backend Failure Handling

The plugin is designed to continue operating when the backend is temporarily unavailable.

Handled failure scenarios include:

- Backend outage
- Internet outage
- Request timeout
- Invalid backend response
- Authentication failure
- Retry and reconnect scenarios
- Duplicate telemetry delivery

Telemetry can remain queued locally until the backend becomes available again.

---

## Event Identity

Each telemetry event receives a stable event identity.

The backend uses the server, instance, and event identity to provide safe and idempotent ingestion.

This prevents the same telemetry event from being processed repeatedly when requests are retried.

---

## Installation

1. Download the ProMcSecure JAR.
2. Place the JAR inside your Minecraft server's:

```text
plugins/

3. Start the server.


4. Configure the plugin using the configuration provided with the project.


5. Connect the plugin to the ProMc backend using the required authentication/provisioning information.




---

Compatibility

ProMcSecure is built using Bukkit-compatible APIs.

The plugin is compiled to:

Java 8
major version: 52

Runtime certification for every Paper, Spigot, and Minecraft version has not been completed.

Do not consider a specific Minecraft version officially certified unless it has been tested separately.


---

Reliability

The plugin includes safeguards for long-running server operation:

Bounded queues

Durable local telemetry storage

Startup recovery

Retry handling

Timeout handling

Duplicate protection

Stable event identities

Asynchronous telemetry processing

Graceful shutdown flushing


Reliability mechanisms are bounded so they do not grow without limits during prolonged outages.


---

ProMc Integration

ProMcSecure is designed to work with the ProMc backend and ProMcBot ecosystem.

The telemetry flow is:

Minecraft Server
       │
       ▼
 ProMcSecure
       │
       ├── heartbeat
       ├── player_count
       ├── player_join
       └── player_leave
       │
       ▼
Authenticated Telemetry
       │
       ▼
 ProMc Backend
       │
       ▼
 ProMcBot / Dashboard


---

Security

Telemetry requests include security controls intended to prevent unauthorized and replayed requests.

The telemetry protocol validates:

Authentication

HMAC signatures

Timestamps

Nonces

Event identity

Server scope

Instance scope


Malformed or invalid telemetry should not be treated as valid server data.


---

Testing

The 1.6 implementation includes local verification for the plugin telemetry and reliability components.

Verified areas include:

Telemetry event identity

Telemetry normalization

Invalid timestamp rejection

Duplicate-safe ingestion

Durable spool recovery

Telemetry spool writing

Telemetry spool shutdown handling

Security limits


The final plugin artifact was successfully built using Java 8 bytecode.


---

Runtime Status

The plugin implementation is complete enough for organized testing and staging.

However, full production certification still requires testing against real external infrastructure, including:

A real Paper/Spigot server

The production ProMc backend

Real heartbeat traffic

Real player events

Real network failure scenarios


Therefore, this project does not claim universal runtime certification for every Minecraft server version.


---

Project

ProMcSecure
Part of the ProMc ecosystem.

Main project:

https://github.com/1Dmar/Mybott


---

License

See the repository license for the applicable license and usage terms.

هذا الإصدار **متعمد أنه ما يحتوي على `/prosec` ولا Permissions ولا ميزات حماية وهمية**؛ لأن الملفات التي عندي لا تثبت وجودها. كما أن التقرير يؤكد أن الـPlugin مبني بـJava 8 وأن الـtelemetry والـspool تم تنفيذهما واختبارهما محليًا، بينما اختبار Paper/Spigot الفعلي ما زال خارجيًا. 1