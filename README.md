# Arena.GG — League of Legends Stat Tracker

A Drexel University CI 102/103 team project for looking up League of Legends
players, ranked information, and recent matches. The application pairs a React
frontend with a small Express proxy for Riot Games API requests.

This public portfolio copy was migrated from **CI10x-2023 / Group08** on Drexel
GitLab. It preserves the team's project and credits; it is not an official Riot
Games product. See [MIGRATION.md](MIGRATION.md) for the source revision and changes.

## What is implemented

- Player search, a player information panel, and ranked queue summaries.
- Recent-match displays with participant statistics and item, rune, and spell
  information, including Arena-oriented display logic.
- A home page, a data page, and an About page with the original team credits.
- An Express/Axios proxy with `/player`, `/ranked`, and `/recentGames` routes.

**Status:** a historical academic prototype, not a maintained live statistics
service. Some panels contain placeholder content, and current Riot API
compatibility has not been established.

## Architecture

```text
Browser: React app on localhost:3000
    -> Express proxy on localhost:4000
        -> Riot account, summoner, league, and match APIs
```

| Path | Purpose |
| --- | --- |
| `proxyServer.js` | Backend routes and Riot API calls |
| `package.json`, `package-lock.json` | Proxy dependencies and development command |
| `lol-tracker/src/pages/` | Home, player search/data, and About pages |
| `lol-tracker/src/components/` | Player, ranked, match, and team-member displays |
| `lol-tracker/src/components/constantData.js` | Recorded game-data lookup tables |
| `lol-tracker/src/css/` | Application styles |
| `lol-tracker/public/` | Static assets and team images |

## Local setup

Use a Node.js/npm environment compatible with the checked-in lockfiles and a
Riot developer API key. Install both dependency sets from the repository root:

```bash
npm ci
cd lol-tracker
npm ci
cd ..
```

Start the proxy in terminal 1. Keep your key outside the source code:

```bash
# Bash
export RIOT_API_KEY="your-own-key"
npm start
```

```powershell
# PowerShell
$env:RIOT_API_KEY = 'your-own-key'
npm start
```

Start the frontend in terminal 2:

```bash
cd lol-tracker
npm start
```

Open `http://localhost:3000`. The frontend currently calls the proxy at
`http://localhost:4000` directly. The `.env.example` file documents the required
variable; this project does **not** automatically load `.env` files.

## Build and tests

From `lol-tracker/`:

```bash
npm run build
npm test -- --watchAll=false
```

The checked-in test is the original Create React App placeholder, which expects
a “learn react” link that the current UI does not contain. It is not an
application regression suite, and it should not be interpreted as passing
coverage of the tracker.

## Known limitations

- The recorded game-data version is `14.2.1`; static tables and external assets
  may no longer match the live game.
- `getSummonerIDbyRiotID` does not await its PUUID lookup. Riot-ID handling and
  React search-state updates need further work before reliable live use.
- `/recentGames` uses historical request/loop behavior and has no rate-limit or
  caching strategy.
- Some “Recently Played With” values are static placeholders. The separate
  analysis helper is not wired into the proxy.
- API errors are not handled consistently. The proxy is a local prototype;
  review error serialization, CORS, and credentials before deploying it.
- The frontend is not a standalone GitHub Pages app: it depends on the backend
  and uses browser-history routes requiring an appropriate host configuration.

## Team and attribution

The original About page lists:

| Team member | Role recorded in the project |
| --- | --- |
| Abdul Chaudhry | Product Owner & Leader |
| Caleb Liang | Lead Developer |
| Hein Pham | Backend Developer |
| Ubaid Khan | Frontend Developer |

React scaffolding and its original README are retained in `lol-tracker/`.
League of Legends, Riot game data, and game artwork belong to their respective
owners. External artwork/data URLs and the original non-affiliation notice are
preserved. No new license is assigned to third-party or team material.
