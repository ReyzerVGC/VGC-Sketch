# VGC Sketch

Named after the move **Sketch** (permanently recording a move for future use), **VGC Sketch** is a self-hosted, local-first scrimmage, matchup, and team-prep notebook for competitive VGC players. Designed to run in a single **Docker** container backed by **SQLite**, it lets you log practice sets, paste Showdown team exports, and track recurring habits—with zero cloud accounts or telemetry.

## Core Features
- **One-Command Self-Hosting:** Deploy locally or on a homelab with Docker Compose and a single SQLite volume.
- **Showdown Export Ingestion:** Paste Open Team Sheets or Poképastes directly to snapshot your team versions and opponent archetypes.
- **Structured Game Plans:** Attach lead pairings, preserve targets, pivot lines, and Tera-commit plans to specific matchups.
- **Turn-1 Habit & Mistake Tagging:** Quickly tag games with lightweight labels (e.g., `passive-turn-1`, `missed-calc`, `over-predicted`, `clean-endgame`) to surface recurring patterns over a season.
- **Matchup Win-Rate Matrix:** Filter performance by team version, lead duo, opponent core, and Best-of-1 vs. Best-of-3 sets.
- **Full Data Ownership:** Export your entire notebook as JSON, CSV, or Markdown anytime.

## Tech Stack
- **Backend:** Go (REST API + static file server)
- **Database:** SQLite (WAL mode)
- **Frontend:** React + TypeScript
- **Deployment:** Docker / Docker Compose

## Quick Start

```bash
git clone https://github.com/your-org/vgc-sketch.git
cd vgc-sketch

# Start the app on http://localhost:3000
docker compose up -d
```

### Example `docker-compose.yml`
```yaml
services:
  sketch:
    build: .
    ports:
      - "3000:8080"
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

## Roadmap
- [ ] Direct import from `vgc-analytic` post-game summaries
- [ ] Bo3 game-2/game-3 adaptation notes linked within a single set
- [ ] Printable PDF / Markdown tournament prep sheet generator

## License
MIT
