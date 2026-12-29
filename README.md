# Hotel IPTV Console

An in-room TV system for hotels: an admin console, TV screens in the rooms, real-time updates, and casting per room.

## What it does
- Admin console for channels, displays, slides and guest data
- Launchers for Android TV and Samsung Hospitality TVs (Tizen)
- Real-time screen updates over WebSocket
- Cast and screen mirroring per room
- Guest data from manual input, Excel or PMS import
- Installers for Windows and Linux

## Flow
```mermaid
flowchart LR
  PMS[Hotel PMS] --> S[Console server]
  Admin[Admin console] --> S
  S -- WebSocket --> A[Android TV]
  S -- WebSocket --> T[Samsung Tizen TV]
```

**Stack:** PHP, Vue.js, Java, Kotlin, JavaScript, MySQL

---

*Portfolio showcase. The source code is private and is not distributed. A demo and technical discussion are available on request.*
