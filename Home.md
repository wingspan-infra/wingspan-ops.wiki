# 🛰️ Wingspan Data Site

> _“If it’s not broken, ask the IT director.”_

Welcome to the **Wingspan Data Hub** — a modern reimagining of the classic Short Circuit tool.

You can visit the live version here:  
👉 **[ops.deliverynetwork.space](https://ops.deliverynetwork.space/)**

---

## 🚀 What Is This?

The whole site was cobbled together because I never login anymore and I got annoyed by ghosting techs, so i thought I would join in. 
Originally built as a replacement for an aging tool, this shiny new version is faster, cleaner, and slightly less likely to catch fire.

It’s powered by:
- Go backend (custom ESI client & routing engine)
- EVE Online SSO for authentication
- Hourly-updated system kill data
- Static stargate maps for routing
- Enough logging to make a CCP dev wake up.

---

## 🧰 What Can It Do?

### 🕳️ Live Wormhole Connections
Stop manually scanning that C2 — you can now view **real-time connections** pulled from EVE-Scout’s public API.  
See what’s open, what’s closing, and where your next empty wormhole is going to be.

---

### 🧭 Route Planner (“Short Circuit”)
Plot a route through wormhole space faster than you can say “fine delph”.  
Whether you’re escaping a hunter or planning an op, the Short Circuit map helps you find the shortest route.

---

### 🧑‍🚀 Character Lookup
Need to know if that random pilot in local is trouble?  
Type their name and get instant info.  
Misspell it, and you’ll be politely mocked by the lookup tool.

---

### 📈 Agent Leaderboard
Finally, **a leaderboard for people who stare at probe scanners all day**.  
Tracks agent scan counts so you can resent your corp mates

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

🪙 **Send some PLEX**  
❤️ **Or just leave nice feedback in the form!** 
[Feeback](https://docs.google.com/forms/d/e/1FAIpQLScqckET-TchCiLYNrs7Ln0VqtqwEI7buZpUEnwUVHCqgcoX7g/viewform)

---

## 🛠️ Future Plans?

- Enhanced wormhole chain visualization  
- Expanded leaderboards (turnur connections) 
- Additional end points  
- Maybe… dark mode if I can face CSS management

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
