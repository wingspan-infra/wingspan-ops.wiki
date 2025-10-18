# 🛰️ Wingspan Data Hub

> _“If it’s not broken, it’s probably still in Jita.”_

Welcome to the **Wingspan Data Hub** — a modern reimagining of the classic Short Circuit tool, lovingly rebuilt to survive the wilds of wormhole space and the developer’s caffeine intake.  
You can visit the live version here:  
👉 **[ops.deliverynetwork.space](https://ops.deliverynetwork.space/)**

---

## 🚀 What Is This?

The Data Hub is a central web tool designed to support Wingspan and friends in navigating, tracking, and occasionally flexing about their wormhole escapades.  
Originally built as a replacement for an aging tool, this shiny new version is faster, cleaner, and slightly less likely to catch fire.

It’s powered by:
- Go backend (custom ESI client & routing engine)
- EVE Online SSO for authentication
- Hourly-updated system kill data
- Static stargate maps for routing
- Enough logging to make a CCP dev blush

---

## 🧰 What Can It Do?

### 🕳️ Live Wormhole Connections
Stop manually scanning that C2 — you can now view **real-time connections** pulled from EVE-Scout’s public API.  
See what’s open, what’s closing, and where your next terrible idea might lead.

---

### 🧭 Route Planner (“Short Circuit”)
Plot a route through wormhole space faster than you can say “mass critical”.  
Whether you’re escaping a hunter or planning an op, the Short Circuit map helps you find the shortest, safest, or most chaotic path between systems.

---

### 🧑‍🚀 Character Lookup
Need to know if that random pilot in local is trouble?  
Type their name and get instant info.  
Misspell it, and you’ll be politely mocked by the lookup tool.

---

### 📈 Agent Leaderboard
Finally, **a leaderboard for people who stare at probe scanners all day**.  
Tracks agent scan counts so you can brag (or quietly sob) about your productivity.

---

### 💥 Kill Data Feed
Powered by EVE’s ESI API, the Data Hub automatically fetches **system kill data every hour**, saving it locally for quick lookup and route planning insights.

---

## 🧠 How It Works (Under the Hood)

| Component | Description |
|------------|--------------|
| **Backend** | Written in Go, using internal packages for ESI, routing, and updating |
| **Updater** | Background worker that fetches and caches system kill data hourly |
| **Graph Engine** | Loads EVE’s `mapSolarSystemJumps.csv` to build a static stargate graph |
| **Authentication** | EVE Online SSO via OAuth2 |
| **Templates** | Lightweight HTML with Go’s `template.FuncMap` for dynamic content |
| **Session Store** | Gorilla Sessions, secured by your environment key |
| **Data Source** | EVE-Scout API + CCP’s ESI endpoints |

---

## 🪙 Support the Hub

Running servers costs ISK — or at least real-world equivalents.  
If you find this tool useful (or mildly entertaining), consider fueling the dev’s caffeine reserves:

☕ **Buy the dev a coffee**  
🪙 **Send some PLEX**  
❤️ **Or just leave nice feedback in the form!**

---

## 🛠️ Future Plans

- Enhanced wormhole chain visualization  
- System intel overlays  
- Expanded leaderboards  
- API endpoints for integration with other tools  
- Maybe… dark mode? (If we remember.)

---

## 🙏 Credits

Huge thanks to:
- **EVE-Scout** for their Thera connections API  
- **CCP Games** for ESI and the occasional existential dread  
- **Wingspan Agents** who test this by immediately breaking it  
- Everyone who still believes in spreadsheets in space

---

### 🧾 TL;DR
**ops.deliverynetwork.space** = Wormholes, routes, kills, and chaos — all in one place.  
Fast. Functional. Frequently refactored.

---
