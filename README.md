# ⚡ City Power Grid Simulator

An interactive power grid simulation - simulate electricity demand changes, watch voltage levels, and trigger blackouts when overloaded!

![Power Grid Simulator](https://img.shields.io/badge/Status-Operational-green)

## Features

- **Real-time simulation** - Watch demand fluctuate automatically
- **Voltage monitoring** - See voltage drop when grid is stressed
- **Blackout system** - Triggers when voltage hits 0, auto-restores after 10s
- **4 Power consumers** - Residential, Commercial, Industrial, Infrastructure
- **Interactive controls** - Pause, add load spikes, reduce load, reset

## How to Use

Simply open `index.html` in your browser - no installation needed!

```bash
# Or run with local server (optional)
npx serve .
```

## Controls

| Button | Action |
|--------|--------|
| Pause/Start | Toggle automatic simulation |
| Load Spike | Add sudden demand spike |
| Reduce Load | Lower demand across all consumers |
| Reset | Restore grid to normal |

## Tech Stack

- Vanilla JavaScript (no frameworks required)
- Dark sci-fi UI with Orbitron font
- CSS animations and glowing effects

## License

MIT