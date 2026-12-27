# AquaSentinel: water quality monitoring

An early-warning system for polluted mine water, built by team ICT Baddies for the MICT SETA hackathon in
September 2026. Sensors watch the water, clear rules decide when there is a problem, and staff get an incident to
act on.

![AquaSentinel home page](docs/home.png)

## How it works

```
ESP32 sensors -> Firebase -> threshold rules -> incident -> AI-written report -> staff dashboard
```

- **Sensors:** an ESP32 board measures conductivity, water level, water flow and CO2 gas.
- **Rules decide, not AI:** fixed thresholds in `functions/thresholds.js` set how serious a reading is.
- **AI explains:** Gemini turns a confirmed incident into a readable report. It cannot change the severity.
- **Dashboard:** live sites, incidents, tasks and system logs.
- **Roles:** Firestore rules give field officers, compliance managers and viewers different permissions, and nobody
  can change their own role.

## What's in it

| Folder | What it holds |
|---|---|
| `*.html`, `js/`, `css/` | The website and dashboard |
| `functions/` | Cloud Functions: readings, incidents, AI reports |
| `firestore.rules` | Who can read and change what |
| `esp32-bridge/` | Sensor firmware and an earlier USB bridge, kept for reference |
| `3d-models/` | Printable parts for the tank and sensor stand |
| `seed/` | Demo accounts and data |

[SETUP.md](SETUP.md) explains how to run it with your own Firebase project.

## Limits

- This is a hackathon prototype. The mine, staff and incidents in the demo are invented.
- The thresholds for water level, flow and gas are placeholders and need real calibration.
- The conductivity reading is a low-cost stand-in, not a laboratory measurement.

## Team

This was a group project. The [commit history](https://github.com/smvisionworks/water-quality-monitoring/commits/main) shows who
committed what.
