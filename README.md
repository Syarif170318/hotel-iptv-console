# Hotel IPTV Console

An in-room TV system for hotels: an admin console, TV screens in the rooms, real-time updates, and casting per room.

## What it does
- Admin console for channels, displays, slides and guest data
- Launchers for Android TV and Samsung Hospitality TVs (Tizen)
- Real-time screen updates over WebSocket
- Cast and screen mirroring per room
- Guest data from manual input, Excel or PMS import
- Installers for Windows and Linux

## Overview
```mermaid
flowchart LR
  PMS[Hotel PMS] --> S[Console server]
  Admin[Admin console] --> S
  S -- WebSocket --> A[Android TV]
  S -- WebSocket --> T[Samsung Tizen TV]
```

## How it works

```mermaid
sequenceDiagram
  actor A as Hotel staff
  participant C as Console server
  participant TV as Room TV
  TV->>C: Register device on first start
  A->>C: Set display, slides, channels and guest data
  C-->>TV: Push update over WebSocket
  TV->>C: Guest order or chat request
  C-->>A: Show request in the console
```

## What is inside

| Module | Responsibility |
| :--- | :--- |
| TV configuration | Devices, displays, buttons, slides and theme designer |
| Guest services | Guest orders, service catalog, order reports and notifications |
| Content | Channels, media, banners, alerts, weather, flights and exchange rates |
| Integration | Simphony POS menu and order posting, WhatsApp messages, PMS guest import |
| Casting | Per room cast network and session management |
| Licensing | Machine based license check for server and TVs |

## Engineering details

- Excel import and export for guest and item data
- Multi language content
- Installers for Windows and Linux

**Stack:** PHP, Vue.js, Java, Kotlin, JavaScript, MySQL

---

## 🔒 Source code

The **full source code of this project exists and is kept in a private repository**. This page is the public overview. I can show the code and a live demo during an interview.
