# KIPiA Tools 2.0

A lightweight, responsive browser toolkit for instrumentation and automation professionals.

## Included tools
- 4–20 mA linear signal converter (current ↔ engineering value)
- Pressure unit converter (bar, MPa, kPa, PSI, kgf/cm²)
- Russian and English interface

## Deployment
This is a static site. GitHub Pages serves `index.html` from the repository root.

The app intentionally does not register a service worker. It unregisters the previous KIPiA Tools worker and clears its old cache on startup to prevent stale app-shell responses.

## Privacy
Calculations run locally in the browser. No entered values are sent to a server.
