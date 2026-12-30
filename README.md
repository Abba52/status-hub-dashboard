# Status Hub — ops & service-health telemetry dashboard

A single-page operations dashboard, **NimbusOps — Service Health**, built in plain HTML, CSS and vanilla JavaScript. It shows live (simulated) telemetry for a set of services: KPI cards with SVG sparklines, a service table with status filters, an alert banner and a searchable event log you can acknowledge, plus CSV export.

**Live preview:** https://abba52.github.io/demos/monitoring-dashboard.html
**Run locally:** open `index.html` in any browser — no build, no server, no libraries, no sign-up.

> All telemetry in this demo is **simulated in the browser**. It is a UI/UX and front-end engineering showcase, not connected to any real infrastructure.

---

## What's on the screen

| Area | Details |
|---|---|
| Header | Title, **Pause live data** toggle, **Export CSV** button, live indicator |
| KPI cards (4) | CPU, Memory, Latency, Error rate — current value, change vs. ~30 ticks ago, and a 40-point SVG sparkline |
| Alert banner | Turns amber when there are unacknowledged warnings/criticals; one-click **Acknowledge latest alert**; shows "all clear" when none are open |
| Services table | 7 services (API Gateway, Auth, Payments, Search, Notifications, Database, Background Jobs) with Status, CPU, Latency, Error rate, 30-day uptime and last-check time |
| Status filter pills | **All · Healthy · Degraded · Down** with live counts; plus a text search across services |
| Event log | Timestamped events with severity (info / warning / critical), searchable, and an **Acknowledge** button per row; unacknowledged count shown |
| Footer | Demo label and credit link |

## How it works

- **Simulation tick every 2 s.** Each service has a baseline (CPU, latency, error rate, uptime) and a random walk around it, clamped to sane ranges. `tick()` also spawns short **degraded** or **down** incidents (2–7 ticks) and writes an event when a service changes state.
- **Status thresholds.** A service becomes **Degraded** when CPU ≥ 85 %, latency ≥ 480 ms or error rate ≥ 4 %; **Down** while a down incident is active. Status is recomputed each tick and drives the pills, row badges and banner.
- **Sparklines are hand-drawn SVG.** `renderSparkline(svg, values, color)` sets a `points` polyline scaled to a fixed `viewBox="0 0 200 46"` with `preserveAspectRatio="none"`, so the chart stretches to any card width without a charting library or canvas. The last point is marked and the colour follows the metric's threshold level.
- **Historic buffer.** Each KPI keeps the last 40 values (`HISTORY_LEN`); older points are shifted out, so the sparkline always shows a rolling window.
- **Pause** stops the interval so you can read or screenshot a moment; the badge switches to "paused".
- **Alert acknowledgement** marks the event `acked = true`; acknowledged alerts leave the banner and the count updates.

## CSV export

Clicking **Export CSV** builds a UTF-8 (BOM-prefixed) CSV in the browser and downloads it as `nimbusops-event-log-YYYYMMDD-HHMM.csv`:

| Column | Example |
|---|---|
| `Timestamp (ISO)` | `2026-12-28T18:30:02.114Z` |
| `Severity` | `CRITICAL` / `WARNING` / `INFO` |
| `Service` | `Payments` |
| `Event` | `Payments latency 520 ms above 480 ms threshold` |
| `Acknowledged` | `Yes` / `No` |

Values containing commas, quotes or newlines are quoted per RFC 4180, and the BOM makes Excel open UTF-8 cleanly.

## Features

- **Zero dependencies** — no React, no chart library, no CDN; `index.html` + `styles.css` only.
- **Responsive** — cards reflow to a single column on phones; table and log scroll horizontally.
- **Accessible** — `aria-live` status regions for the banner and toast, labelled SVG sparklines (`role="img"`), keyboard-friendly buttons, text labels alongside colour badges.
- **Easy to wire to real data** — replace the `tick()` simulation with a `fetch()` to your monitoring API and keep the rendering functions (`renderKpis`, `renderServices`, `renderEvents`, `renderSparkline`) unchanged.

## Files

| File | Purpose |
|---|---|
| `index.html` | The dashboard: markup, page styles and all JavaScript (simulation, rendering, export) |
| `styles.css` | Shared base stylesheet (tokens, demo bar, footer) |

## Full kit (Selar)

The **Ops & Service-Health Dashboard Template** on Selar adds a standalone dashboard, a guide and a checklist:

- Selar listing: https://selar.com/ops-service-health-dashboard — $12 (₦15,000)
- Storefront (all kits): https://selar.com/m/abba52

## Honest notes

- The numbers are simulated for demonstration; nothing here is a real uptime figure.
- No external requests are made and nothing you click is sent anywhere.

## License

MIT — see [LICENSE](LICENSE).
