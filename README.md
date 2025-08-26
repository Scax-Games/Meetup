# UHC Meetup

A competitive **UHC Meetup plugin** built for smooth gameplay, fast data handling, and easy scalability.  
Powered by **Redis** + **MongoDB**, optimized map generation, and real-time sync between servers.  

[![Java](https://img.shields.io/badge/Java-8%2B-blue)](https://www.java.com/) 
[![Spigot](https://img.shields.io/badge/Spigot-1.8.8%2B-green)](https://www.spigotmc.org/) 
[![Redis](https://img.shields.io/badge/Redis-supported-orange)](https://redis.io/) 
[![MongoDB](https://img.shields.io/badge/MongoDB-supported-brightgreen)](https://www.mongodb.com/) 

---

## Installation

1. Download the latest release from **[Releases](./releases)**.  
2. Put the `.jar` file inside your `/plugins` folder.  
3. Configure `config.yml` with your database credentials.  
4. Restart the server & DONE.

Dependencies:
- Spigot/Paper **1.8.8+**  
- Redis server  
- MongoDB instance
  
Tech:
- Java 8+
- Spigot/Paper 1.8.8
- Redis (server sync)
- MongoDB (player stats)
- Packet-based border system  (1 of 1)

---

### Configuration
```yaml
border-stages:
  - 200
  - 100
  - 75
  - 50
  - 25
shrink-interval: 5m

scenarios-enabled:
  - NoClean
  - TimeBomb
  - CutClean
  - HasteyBoys

mongodb:
  uri: "mongodb://127.0.0.1:27017"
  database: "uhc_meetup"

redis:
  host: "127.0.0.1"
  port: 6379
  password: ""
```

### Redis Payload (JSON)
```json
{
  "server": "EU-MEETUP-01",
  "players": 47,
  "alive": 39,
  "spectators": 8,
  "border": "100x100",
  "scenarios": ["TimeBomb", "NoClean"]
}
```

### Mongo
Instant write on kills, deaths, wins.

Asynchronous → 0 lag impact.

```json
{
  "uuid": "playerUUID",
  "name": "Sonbahar",
  "kills": 213,
  "wins": 47,
  "deaths": 166,
  "gamesPlayed": 213,
  "kdRatio": 1.28,
  "winRate": "22%"
}
```

### Game Flow
1) Players join lobby
2) Voting starts (NoClean, TimeBomb, etc.)
3) Map system generates a valid seed
4) Game starts with most voted scenario.
5) Borders shrink in configured stages
6) Stats updated instantly in MongoDB
7) Redis sync keeps LOBBBY SERVERS updated with live game state.

---

### Map Management
Auto-generates Meetup-friendly seeds:
No mountains
Balanced biomes
Fair terrain height
Multiple validation filters → only valid seeds used.

### Border Management
Stages: 200x200 → 100x100 → 75x75 → 50x50 → 25x25
Server-side pre-processing for performance
Packet-based client updates for lag-free shrinking
