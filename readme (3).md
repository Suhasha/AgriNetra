<div align="center">

# 🌱 AgriNetra — Smart Farming Assistant

**Offline-First Edge AI & IoT Precision Agriculture Platform**

[![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0+-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4+-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Edge AI](https://img.shields.io/badge/Architecture-Offline--First_Edge_AI-10B981?style=for-the-badge&logo=probot&logoColor=white)](#system-architecture)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

*Empowering farmers with real-time crop diagnostics, autonomous irrigation intelligence, and zero-connectivity Edge AI treatment advisories.*

[Explore Features](#-key-features) • [System Architecture](#-system-architecture) • [Workflows](#-interactive-workflows) • [Quick Start](#-getting-started) • [Project Structure](#-project-structure)

</div>

---

## 🌟 Overview

**AgriNetra** is a next-generation smart farming dashboard built to bridge the gap between field-level IoT telemetry and actionable agronomic decisions. Designed for rural environments with intermittent or zero internet connectivity, it combines **Edge AI inference**, **real-time sensor monitoring**, **disease progression tracking**, and **localized cost & dealer advisories** into a single unified interface.

---

## 🏗️ System Architecture

AgriNetra operates on a resilient **3-tier Edge-to-Dashboard architecture**, ensuring uninterrupted field intelligence even when offline:

```mermaid
flowchart LR
    subgraph Field["🌾 Field Layer (IoT Nodes)"]
        S1[💧 Soil Moisture Sensors]
        S2[🌡️ Temp & Humidity Nodes]
        S3[📷 Crop Canopy Cameras]
    end

    subgraph Edge["⚡ Edge AI Gateway (Offline-First)"]
        GW[📡 Local IoT Gateway]
        ML[🧠 On-Device Vision & Risk Models]
        DB[(💾 Local Cache & Sync Engine)]
    end

    subgraph UI["🖥️ AgriNetra Dashboard"]
        D1[📊 Telemetry & Risk Gauges]
        D2[🦠 Disease & Canopy Analytics]
        D3[💊 Treatment & Cost Advisory]
        D4[🚨 Real-Time Alert Engine]
    end

    S1 & S2 --> GW
    S3 --> ML
    GW --> ML
    ML --> DB
    DB --> D1 & D2 & D3 & D4
```

---

## ✨ Key Features

| Module | Capabilities & Components | Impact |
| :--- | :--- | :--- |
| **📊 Farm Command Dashboard** | `FarmHealthBanner`, `TelemetryGrid`, `RiskGauges`, `SoilMoistureChart`, `FieldPerformance`, `IrrigationCard` | Instant 360° visibility into farm health, water needs, and field-level risk distribution. |
| **🌿 Crop Health Analytics** | `CanopyAnalysisCard`, `GrowthStageTimeline`, `NutrientDeficiencyGrid`, `HealthAreaComparison` | Track phenological growth stages and pinpoint nitrogen, phosphorus, or potassium deficiencies early. |
| **🦠 AI Disease Diagnostics** | `DiseaseResultCard`, `DiseaseProgressionChart`, `TreatmentProtocolCard` | Detect leaf pathogens at the edge, forecast spread velocity, and generate step-by-step protocols. |
| **💊 Treatment & Cost Advisory** | `TreatmentWorkflowStepper`, `CostCalculatorCard`, `BeforeAfterCard`, `DealerMapCard` | Estimate exact dosage and treatment ROI, visualize recovery outcomes, and locate nearby agri-dealers. |
| **⚡ Edge AI & Hardware Monitor** | `ArchitectureFlowDiagram`, `GatewayMetricsCard`, `ModelPerformanceCard`, `NodeHardwareGrid` | Monitor Edge AI inference latency, model accuracy, battery health, and IoT node uptime. |
| **🚨 Smart Alerts Engine** | `ActiveAlertsFeed`, `AlertFilterBar`, `AlertCard`, `AlertHistoryLog` | Filterable, priority-ranked alerts for critical moisture drops, pest outbreaks, and hardware faults. |
| **🎯 Live Jury & Demo Mode** | `DemoControlsPanel`, `JuryDemoModal`, `DemoDisclaimerBanner` | Built-in simulation controls to trigger live scenarios, stress-test alerts, and present effortlessly. |

---

## 🔄 Interactive Workflows

### 1. Disease Detection to Treatment Execution
How AgriNetra transforms a raw field scan into a verified recovery plan:

```mermaid
flowchart TD
    A[📷 Capture Leaf / Canopy Image] --> B{🧠 Edge AI Inference}
    B -->|Healthy| C[✅ Log to Growth Timeline]
    B -->|Pathogen Detected| D[🦠 Generate Disease Result & Confidence]
    D --> E[📈 Plot Disease Progression Curve]
    E --> F[📋 Load Treatment Protocol]
    F --> G[🧮 Calculate Dosage & Cost ROI]
    G --> H[📍 Locate Verified Local Agri-Dealers]
    H --> I[🪜 Track Steps via Workflow Stepper]
    I --> J[📸 Compare Before & After Recovery]
```

### 2. Automated Alert & Irrigation Decision Loop

```mermaid
stateDiagram-v2
    [*] --> Monitoring: IoT Telemetry Stream
    Monitoring --> ThresholdCheck: Soil Moisture & Env Data
    ThresholdCheck --> Optimal: Within Safe Bounds
    Optimal --> Monitoring
    ThresholdCheck --> Warning: Anomaly Detected
    Warning --> AIRecommendation: Generate Priority Action
    AIRecommendation --> IrrigationTrigger: Activate / Schedule Irrigation
    IrrigationTrigger --> AlertLogged: Update Alert History Log
    AlertLogged --> Monitoring
```

---

## 🛠️ Tech Stack

- **Core Framework:** React + TypeScript
- **Build Tool:** Vite (fast HMR & optimized production bundles)
- **Styling:** Tailwind CSS + PostCSS
- **Data Visualization:** Interactive Telemetry Charts, Risk Gauges & Progression Graphs
- **Architecture:** Modular Component-Driven Design with Offline-First Edge AI Simulation

---

## 📂 Project Structure

```text
smart-farming-main/
├── public/                        # Static assets (icons, leaf.svg)
├── src/
│   ├── components/
│   │   ├── advisory/              # CostCalculator, DealerMap, BeforeAfter, WorkflowStepper
│   │   ├── alerts/                # AlertCard, AlertFilterBar, AlertHistoryLog
│   │   ├── common/                # AIStatus, QuickActions, Loading/Empty/Error states
│   │   ├── crop-health/           # CanopyAnalysis, GrowthStageTimeline, NutrientDeficiencyGrid
│   │   ├── dashboard/             # TelemetryGrid, RiskGauges, SoilMoisture, IrrigationCard
│   │   ├── demo/                  # DemoControlsPanel, JuryDemoModal
│   │   ├── disease/               # DiseaseResultCard, ProgressionChart, TreatmentProtocol
│   │   ├── edge/                  # ArchitectureFlow, GatewayMetrics, ModelPerformance, NodeGrid
│   │   └── environment/           # EnvironmentalTrendChart
│   └── App.tsx                    # Main application layout & routing
├── docs/                          # PRD & TRD documentation
├── index.html                     # HTML entry point
├── package.json                   # Dependencies & npm scripts
└── postcss.config.js              # PostCSS / Tailwind configuration
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** `v18.0+`
- **npm** `v9.0+`

### Installation & Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd smart-farming-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser to launch the dashboard.

4. **Build for production**
   ```bash
   npm run build
   ```

---

## 📖 Documentation

Comprehensive product and technical specifications are included in the repository:
- **PRD:** `PRD_Smart_Farming_Assistant.docx` — Product vision, user personas, and functional requirements.
- **TRD:** `TRD_Smart_Farming_Assistant.docx` — System architecture, Edge AI specifications, and data models.

---

## 🗺️ Roadmap

- [x] Real-time Farm Telemetry & Risk Gauge Dashboard
- [x] Edge AI Disease Detection & Treatment Protocol Engine
- [x] Interactive Cost Calculator & Local Dealer Locator
- [x] Built-in Jury / Presentation Demo Mode
- [ ] Live LoRaWAN / MQTT Hardware Broker Integration
- [ ] Multilingual Voice Advisory for Regional Farmers
- [ ] Mobile PWA Offline Sync Support

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

<div align="center">
  <sub>Built with 💚 for Sustainable & Intelligent Agriculture</sub>
</div>