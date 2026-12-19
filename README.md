# MRS GLORY — BR Rank Glory Bot Web System

Free Fire BR (Battle Royale) Rank Glory automation web system, powered by **aiohttp**.

## Features
- Web portal with user accounts, credits, coupons and launch controls
- Guild dashboard for squad-bot launching (per-region: BD, IND, ME, PK, VN, TH, BR, NA)
- Live console & admin panel (squad management, logs, quick tools, engine controls)
- Guest account generator with stylized names and in-game fallbacks

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run
python app.py
```

The web server starts on port **20000** by default:

- User Portal      → http://localhost:20000/
- Guild Dashboard  → http://localhost:20000/dashboard
- Live Console     → http://localhost:20000/index
- Admin Panel      → http://localhost:20000/admin-panel

### Custom port
```bash
set PORT=20001        # Windows
PORT=20001 python app.py   # Linux / macOS
```

### Admin account
- **Username:** `admin`
- **Password:** `MRS` (can be overridden with the `ADMIN_PASSWORD` env var;
  the stored hash is auto-resynced at startup)

> Runtime data files (`users.json`, `accounts.json`, `teams/`, `token_cache.json`,
> etc.) are **not included** in the repo — they are generated automatically on
> first run.

## Project Layout

| File | Purpose |
|---|---|
| `app.py` | Main aiohttp web app (auth, API routes, admin) |
| `br_engine.py` | Bot engine (squad bots, UDP shards, registration) |
| `guest_generator.py` | Guest account generation (stylized names) |
| `MRS_X.py` / `MRS_XT.py` | Aliases for protobuf modules |
| `MRSEFF_pb2.py`, `MRSTeam_pb2.py` | Generated protobuf modules |
| `templates/` | Web UI (login, dashboard, console, admin) |
| `assets/` | Static assets (logo, etc.) |
| `requirements.txt` | Python dependencies |

## Notes
- Guest names use stylized Unicode "cyber" font (e.g. `𝚌𝚈𝘽𝙀𝚁_<suffix>`).
  If the game rejects Unicode, plain ASCII fallbacks (`FF_`, `MRS_`, `vai_`
  prefixes) are kept in the registration candidate chain.
- `teams/` directory is created automatically and stores squad group state.
