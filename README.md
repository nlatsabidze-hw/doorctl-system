# DoorCTL — Warehouse Door Control System

A full-stack IoT system for controlling warehouse loading-dock doors remotely, from a mobile web app or a physical RF remote — with a security model designed so that **only authenticated, authorized users can operate the doors or manage the system**.

Built and deployed on a live site: three doors run on it today — a loading-dock door and two yard gates — across two controllers.

🔗 **Live demo (fully interactive, simulated data):** https://doorctl-demo.netlify.app

🔧 **Full hardware build, wiring diagrams & photos:** [Hackster.io write-up](https://www.hackster.io/lnodari97/doorctl-secure-warehouse-door-control-with-esp32-0e208b)

> The live demo runs entirely in the browser with mock data — doors animate but control no real hardware. Sign in with `admin / demo123` (or `operator` / `viewer`, same password) to explore each role.

---

## Overview

Warehouse staff open and close loading-dock doors from their phones through an installable PWA, or from a handheld 433 MHz remote. Every action is authenticated, role-checked, and logged. The system was built to close a specific gap: making sure that a public-facing web app could never be used by an unauthorized person — or an under-privileged one — to operate the doors or read sensitive data.

---

## Architecture

Four layers, each with a single clear responsibility:

```mermaid
flowchart LR
    PWA["📱 PWA (Netlify)<br/>Sign-in · door UI · history"]
    EF["⚡ Supabase Edge Functions<br/>JWT · WebAuthn · roles · schedules · door commands"]
    DB["🗄️ Supabase Postgres<br/>Users · logs · RLS"]
    BLYNK["☁️ Blynk Cloud<br/>Command bridge"]
    ESP["🔌 ESP32 Firmware<br/>Relays · RF remote · STOP"]
    DOOR["🚪 Loading Dock Door"]

    PWA -->|every request| EF
    EF --> DB
    EF -->|authorised door commands| BLYNK
    BLYNK --> ESP
    ESP --> DOOR
    ESP -->|logs| DB
```

- **PWA (frontend)** — installable web app hosted on Netlify. Handles login, biometric auth, the door UI, activity history, and user management.
- **Supabase Edge Functions (backend)** — Deno/TypeScript functions that issue and verify tokens, run the WebAuthn challenge-response flow, enforce roles, and carry out door commands. The app sends only "door + action"; the server decides whether it goes through.
- **Supabase Postgres + RLS** — stores users, roles, schedules, and logs. The browser never queries the tables directly; all access goes through Edge Functions using the service-role key.
- **ESP32 firmware** — drives the relays, listens to the physical STOP button and the 433 MHz remote, and reports connection, remote and STOP-button events to the log.

Blynk Cloud is used purely as a lightweight command bridge between the server and the microcontroller. The browser never talks to it, and its credentials are never part of the web app.

---

## Security

Security is the core of this project, not an afterthought. The web app ships a public Supabase key by design (as intended for Supabase's publishable keys), so that key alone can never be enough to operate a door or perform a privileged action.

- **Server-side door control** — every open, close and stop passes through the Edge Function. It verifies the session, then reads the user's role, location and allowed hours from the database before anything reaches a controller, and writes the activity log itself, so the name in the log is the verified one.

- **JWT-based authorization** — on login, the server issues an HMAC-SHA256 token signed with a secret that lives only on the server. Tokens are minted and verified with the Web Crypto API (no external JWT dependency). Every door command and every admin request must carry a valid token.

- **WebAuthn biometric login** — fingerprint / Face ID login uses a real challenge-response flow. The credential's public key is registered and stored server-side; each login verifies a signature against it (`@simplewebauthn/server`). The private key never leaves the device, so biometric login cannot be spoofed by replaying a username.

- **Server-side role enforcement** — every endpoint that controls a door, manages users or deletes logs re-checks the caller's role **directly from the database on every call**, rather than trusting the role baked into the token. A downgrade takes effect immediately, without waiting for the token to expire.

- **Login throttling** — repeated failed password attempts are limited on the server.

- **RLS + Edge Function pattern** — the browser never reads the tables directly. Row-Level Security protects the tables, and all sensitive operations are funneled through Edge Functions that hold the service-role key.

- **Three-tier roles** — `admin`, `operator`, and `read_only`, applied consistently across the UI, the door controls, and the backend.

---

## Features

- Remote door control (open / close / stop) from any mobile browser
- Installable PWA — works like a native app, offline-aware shell
- Biometric login (fingerprint / Face ID) via WebAuthn
- Role-based access: `admin` / `operator` / `read_only`
- Per-user access schedules (allowed hours and days), enforced on the server in local time
- Activity log with timestamps, grouped by week
- Live ESP32 connection status and connection history
- Physical 433 MHz remote operating in parallel with the app
- Physical STOP button wired directly to the microcontroller

---

## Tech Stack

**Hardware**
- ESP32 microcontroller
- 2-channel relay module (Active HIGH)
- QIACHIP RX480E 433 MHz RF receiver + YK04 remote
- Physical STOP button

**Firmware**
- Arduino framework (C++), WiFiMulti, ArduinoOTA, NTP
- Blynk (command bridge), HTTP logging to Supabase

**Backend**
- Supabase — Postgres, Row-Level Security, Edge Functions (Deno / TypeScript)
- JWT (HMAC-SHA256, Web Crypto), WebAuthn (`@simplewebauthn/server`)

**Frontend**
- Vanilla JS PWA (no framework), hosted on Netlify

---

## Repository Structure

```
doorctl-system/
├── firmware/
│   ├── warehouse-door-1.ino     # ESP32 firmware (Door 1)
│   └── config.example.h         # Firmware config template
└── pwa/
    ├── index.html               # The progressive web app (demo build, mocked backend)
    └── config.example.js        # PWA config template
```

> Real credentials live in `config.h` / `config.js`, which are gitignored and never committed. Copy the `.example` files, fill in your own values, and keep them local.

---

## Getting Started

**Firmware**
1. Copy `firmware/config.example.h` → `config.h` and fill in your Blynk token, WiFi networks, Supabase URL/key, and OTA password.
2. Flash `warehouse-door-1.ino` to an ESP32 (Arduino IDE).

**PWA**
1. Copy `pwa/config.example.js` → `config.js` and fill in your Supabase URL and publishable key.
2. Serve the `pwa/` folder (e.g. deploy to Netlify).

**Backend**
- Create a Supabase project, add the `users` and `logs` tables with RLS, and deploy an Edge Function that handles login, WebAuthn, door commands, and the admin endpoints. The function itself is not part of this repository.
- Store the Blynk device tokens as Edge Function secrets. They never belong in the PWA.

---

## Hardware Overview

| GPIO | Function |
|------|----------|
| 26   | OPEN relay (Active HIGH) |
| 27   | CLOSE relay (Active HIGH) |
| 25   | Physical STOP button |
| 32   | Remote OPEN |
| 33   | Remote CLOSE |
| 14   | Remote STOP |

Full wiring diagrams, schematics, and build photos are available in the Hackster.io write-up.

---

## Roadmap

- Fold the remaining doors onto shared controllers (the yard box already drives two gates from one ESP32; the PWA supports up to four doors)
- Make the OTA hostname door-specific when additional doors come online
- Command reconciliation: reconcile firmware-reported signals against app logs so the two records have to agree

---

## Status

🔧 **In production** — three doors in daily use: one loading dock and two yard gates, on two controllers.

---

_Built by [nlatsabidze-hw](https://github.com/nlatsabidze-hw)._
