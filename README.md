<div align="center">

# AgriNetra — Smart Farming Assistant

**Offline-First Edge AI & IoT Precision Agriculture Dashboard**

[![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.2-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.1-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?style=for-the-badge&logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![Recharts](https://img.shields.io/badge/Recharts-2.12-22B5BF?style=for-the-badge)](https://recharts.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

*Empowering farmers with real-time IoT telemetry, lightweight Edge AI disease detection, automated irrigation insights, and actionable treatment cost advisories — engineered to operate seamlessly even in low-connectivity rural environments.*

</div>

---

## Overview

**AgriNetra** is a full-featured precision agriculture web application built with React, TypeScript, and Tailwind CSS. It unifies multi-sensor IoT field telemetry, canopy & crop health analytics, CNN-based plant disease diagnostics, edge gateway monitoring, and interactive treatment planning into a single responsive interface with multi-language (`i18n`) support and built-in live presentation/jury demo controls.

---

## System Architecture

```mermaid
flowchart TB
    subgraph FieldLayer["Field & IoT Sensor Layer"]
        S1["Soil Moisture & pH Probes"]
        S2["Temp / Humidity / Canopy Sensors"]
        S3["Leaf Camera Capture"]
    end

    subgraph EdgeLayer["Offline-First Edge AI Gateway"]
        G1["Local Telemetry Aggregator"]
        G2["Lightweight CNN Inference Engine"]
        G3["Rule & Risk Scoring Engine"]
    end

    subgraph AppLayer["AgriNetra Dashboard (React + TypeScript + Vite)"]
        D1["Farm Health & Telemetry Grid"]
        D2["Crop Health & Canopy Analytics"]
        D3["Disease Detection & Protocols"]
        D4["Treatment Cost & Dealer Map (Leaflet)"]
        D5["Edge Node & Model Metrics"]
        D6["Alerts Feed & Jury Demo Controls"]
    end

    S1 --> G1
    S2 --> G1
    S3 --> G2
    G1 --> G3
    G2 --> G3
    G1 --> D1
    G1 --> D2
    G2 --> D3
    G3 --> D4
    G3 --> D6
    G1 --> D5
    G2 --> D5
```

---

## Disease-to-Treatment Advisory Workflow

```mermaid
flowchart LR
    A["Crop Scan / Telemetry Anomaly"] --> B["Edge CNN Disease Detection"]
    B --> C["DiseaseResultCard & Progression Chart"]
    C --> D["TreatmentProtocolCard"]
    D --> E["TreatmentWorkflowStepper"]
    E --> F["CostCalculatorCard & Before/After Projection"]
    F --> G["DealerMapCard (Nearby Agro-Inputs)"]
```

---

## Automated Alert & Irrigation State Machine

```mermaid
stateDiagram-v2
    [*] --> Optimal : Soil Moisture & Canopy Nominal
    Optimal --> Watch : Moisture Drop / Early Stress Signal
    Watch --> Optimal : Rain / Scheduled Irrigation
    Watch --> CriticalAlert : Threshold Breached or Disease Detected
    CriticalAlert --> ActionTriggered : PriorityActionBanner + Irrigation / Treatment Activated
    ActionTriggered --> Monitoring : Post-Treatment Tracking
    Monitoring --> Optimal : Recovery Verified
```

---

## Feature Matrix

| Module | Directory | Key Capabilities |
| :--- | :--- | :--- |
| **Farm Dashboard** | `src/components/dashboard/` | Farm health banner, glance widget, priority action alerts, soil moisture & crop health charts, risk gauges, field performance, irrigation card, AI recommendations |
| **Crop Health Analytics** | `src/components/crop-health/` | Canopy analysis, growth stage timeline, health area comparisons, nutrient deficiency grid |
| **Disease Diagnostics** | `src/components/disease/` | Disease detection result cards, progression charts, structured treatment protocols |
| **Treatment & Advisory** | `src/components/advisory/` | Step-by-step treatment workflow, interactive cost calculator, before/after outcome comparison, Leaflet nearby dealer map |
| **Edge AI & Hardware** | `src/components/edge/` | Architecture flow diagram, gateway latency & uptime metrics, ML model performance card, IoT node hardware grid |
| **Environmental Trends** | `src/components/environment/` | Multi-variable environmental trend visualizations via Recharts |
| **Alerts & History** | `src/components/alerts/` | Severity-filtered active alerts, alert cards, historical incident logs |
| **Live Demo Controls** | `src/components/demo/` | Interactive demo controls panel and jury walkthrough modal for live hackathon & stakeholder presentations |
| **Localization & Shared UI** | `src/i18n/`, `src/components/common/` | Multi-language support, AI status indicator, quick actions, loading/empty/error states |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core Framework** | React 18, TypeScript 5, Vite 5 |
| **Routing & State** | React Router DOM v6, React Context API, Custom Hooks |
| **Styling & Icons** | Tailwind CSS 3, PostCSS, Autoprefixer, Lucide React |
| **Data Visualization** | Recharts (telemetry, progression, and risk charts) |
| **Geospatial & Maps** | Leaflet & React-Leaflet (nearby agro-dealer & field mapping) |

---

## Project Structure

```text
smart-farming-main/
├── public/                              # Static public assets (icons, SVGs)
├── src/
│   ├── components/
│   │   ├── advisory/                    # Cost calculator, dealer map, workflow stepper
│   │   ├── alerts/                      # Alert cards, filter bar, history log
│   │   ├── common/                      # AI status, quick actions, UI states
│   │   ├── crop-health/                 # Canopy, growth stages, nutrient grid
│   │   ├── dashboard/                   # Telemetry grid, charts, gauges, irrigation
│   │   ├── demo/                        # Demo controls & jury demo modal
│   │   ├── disease/                     # Disease detection, progression & protocols
│   │   ├── edge/                        # Edge architecture, gateway & node hardware
│   │   └── environment/                 # Environmental trend charts
│   ├── context/                         # Global React state providers
│   ├── data/                            # Structured telemetry & advisory datasets
│   ├── hooks/                           # Custom React hooks
│   ├── i18n/                            # Localization & language resources
│   ├── pages/                           # Application route views
│   ├── types/                           # TypeScript interfaces & domain models
│   ├── utils/                           # Helper utilities
│   ├── App.tsx                          # Root application component
│   └── main.tsx                         # Vite entry point
├── PRD_Smart_Farming_Assistant.docx     # Product Requirements Document
├── TRD_Smart_Farming_Assistant.docx     # Technical Requirements Document
├── index.html                           # HTML shell
├── package.json                         # Dependencies & npm scripts
├── tailwind.config.js                   # Tailwind CSS configuration
├── tsconfig.json                        # TypeScript configuration
├── vite.config.ts                       # Vite bundler configuration
└── README.md                            # Project documentation
```

---

## Getting Started

### Prerequisites

- **Node.js** v18 or higher
- **npm** v9 or higher

### Installation & Local Development

1. **Clone the repository**
   ```bash
   git clone [https://github.com/Suhasha/AgriNetra.git](https://github.com/Suhasha/AgriNetra.git)
   cd AgriNetra
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```
   Open the local URL printed in your terminal (typically `http://localhost:5173`).

4. **Build & preview for production**
   ```bash
   npm run build
   npm run preview
   ```

---

## Documentation

Complete product and technical specifications are included in the repository root:
- `PRD_Smart_Farming_Assistant.docx` / `PRD_content.txt` — Product Requirements Document
- `TRD_Smart_Farming_Assistant.docx` / `TRD_content.txt` — Technical Requirements Document

---

## Roadmap

- [x] Real-time IoT telemetry & farm health dashboard
- [x] Crop health canopy, nutrient, and growth stage tracking
- [x] Edge AI disease detection UI & treatment workflow
- [x] Cost calculator & Leaflet nearby dealer locator
- [x] Jury demo controls & multi-language scaffolding
- [ ] Live MQTT / LoRaWAN hardware broker integration
- [ ] ONNX / TensorFlow Lite on-device model inference bridge
- [ ] SMS / voice advisory notifications for feature-phone farmers

---

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to fork the repository and open a pull request.

## License

This project is licensed under the **MIT License**.
