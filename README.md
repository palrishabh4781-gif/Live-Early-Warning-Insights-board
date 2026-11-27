# Live Early-Warning Insights Board

A responsive, frontend-based real-time monitoring and early-warning dashboard built using **pure HTML5, CSS3, and JavaScript (ES6+)** with zero external libraries or backend dependencies.


## Key Features

- **Live Events Dashboard:** Real-time simulated metric stream with KPI cards (Total Events, Events/Min, Active Anomalies, Critical Alerts) and an HTML5 `<canvas>` live telemetry line chart.
- **Manual Event Entry (`+ New Entry`):** Add custom events (Source Node, Metric %, Message) directly into the live stream, charts, alerts, and incident feed.
- **Analytics & Donut Chart:** Live Average/Peak/Lowest load metrics, Normal Rate, Severity Donut Chart, and per-node event distribution bars.
- **Anomaly Detection:** Real-time system health score, anomaly status indicator (`STABLE`, `WARNING`, `CRITICAL`), and recent spike log.
- **Alerts & Sound Notifications:** Dismissible warning/critical alert banners, Alerts Center history, and Web Audio API sound alerts with a Mute/Unmute toggle.
- **Threshold Settings:** Configurable Warning & Critical threshold sliders, stream speed control, and automatic persistence via `localStorage`.
- **Incident Feed:** Searchable and severity-filterable log with **Acknowledge (`Ack`)** and **Delete (`Del`)** actions per entry.
- **Reports (Import / Export):** Export session logs as **CSV** or **JSON**, or import existing `.json` / `.csv` datasets into the dashboard.
- **Dark & Light Theme:** 1-click theme switcher saved automatically in `localStorage`.

---

## Technologies Used

- **HTML5:** Semantic layout, `<canvas>`, `<datalist>`, and accessible forms.
- **CSS3:** CSS Custom Properties (`:root` variables), CSS Grid, Flexbox, keyframe animations, and responsive media queries.
- **JavaScript (ES6+):**
  - DOM Manipulation & In-Memory Event Streaming
  - HTML5 Canvas 2D API (Line Chart & Donut Chart)
  - Web Storage API (`localStorage`)
  - Web Audio API (`AudioContext`)
  - `FileReader` & `Blob` API (CSV / JSON Import & Export)

---

## Project Structure

```text
live-early-warning-insights-board/
├── index.html      # Complete dashboard structure & application logic
├── styles.css      # Responsive styling, Dark/Light themes, & UI components
└── README.md       # Project documentation
