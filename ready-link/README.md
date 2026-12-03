# READY-LINK

**Don't just find a hospital. Find one ready to treat.**

An interactive prototype of an ambulance–hospital coordination platform for Mumbai. It matches a patient's medical needs to hospitals, gets explicit hospital acceptance (time-limited token), tracks preparation milestones, handles backup-hospital diversion, and updates hospital reliability from handoff outcomes.

> **All data is SIMULATED.** No integration with BMC, 108 or any real hospital system. Not a medical device; the readiness score is not a diagnosis or a guarantee of treatment.

## Run

No install needed. It is a single static file.

- Open `index.html` in any modern browser, or
- Run `python -m http.server 8000` in this folder and visit http://localhost:8000

To host on GitHub Pages: push the repo, then Settings → Pages → deploy from the `main` branch, root folder.

## Features

- Three role dashboards: Ambulance/Dispatcher, Hospital Coordinator, Control Room
- Eligibility filters for mandatory requirements (e.g. cardiologist, ICU) plus an explainable weighted score:
  capability 30%, confirmed resources 25%, travel time 15%, preparation 15%, data freshness 10%, reliability 5% (prototype weights, not clinically validated)
- Accept/decline with a 15-minute acceptance token (records acceptance only; no bed reservation)
- Preparation milestones, backup hospital, diversion alert and confirmation
- Simulated peak traffic and monsoon flood zones on a schematic map
- Offline simulation with dispatcher phone-confirmation warning
- Handoff history and reliability analytics

## Demo walkthrough (cardiac emergency)

1. Ambulance tab: register the emergency.
2. Hospital A is excluded (no cardiologist); Hospital B is recommended; send the request.
3. Hospital tab: accept and generate the token; mark milestones ready.
4. Click "Simulate losing ICU capacity" to trigger the diversion alert.
5. Ambulance tab: confirm diversion to Hospital C, then accept it on the Hospital tab.
6. Complete handover and check the Control Room tab for updated reliability.

## Structure

```
index.html   # entire app (HTML + CSS + vanilla JS)
README.md
```

## Roadmap

React + Tailwind frontend, FastAPI + SQLite backend, WebSocket updates, Leaflet/OSRM routing, ML-based scoring.
