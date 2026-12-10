# OpsPilot — Enterprise Operations Management Platform

<div align="center">

  <p>An enterprise-grade operations control center and real-time dashboard featuring live system metrics, incident response workflows, and operational telemetry monitoring.</p>

  [![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://opspilot-enterprise-operations-dash-rust.vercel.app/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
  [![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
  [![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
  
  <a href="https://opspilot-enterprise-operations-dash-rust.vercel.app/"><strong>Explore the Live Demo »</strong></a>

</div>

<p align="center">
  <img src="./opspilot.PNG" alt="OpsPilot Enterprise Operations Dashboard Screenshot" width="100%" />
</p>

---

## 📌 Overview

**OpsPilot Enterprise Operations Dashboard** is a high-performance administrative and operational monitoring console designed for enterprise environments. It provides real-time telemetry, incident management workflows, infrastructure health tracking, and robust analytical widgets tailored for DevOps and system reliability engineering (SRE) teams.

---

## ✨ Features

- **⚡ Real-Time Telemetry & Monitoring:** Dynamic widgets displaying cluster health, CPU/Memory utilization, latency percentiles, and live service status indicators.
- **🚨 Incident Response Workflows:** Comprehensive incident triage panel allowing operators to track, escalate, and resolve active alerts with severity levels and audit logs.
- **📊 Advanced Data Visualization:** Interactive charts and metrics grids built for high-density data presentation with minimal latency.
- **♿ Accessibility & Ergonomics:** Fully keyboard-navigable interface with strict focus management, ARIA live regions, and high-contrast design principles.
- **🔒 Robust Type Safety:** End-to-end TypeScript architecture guaranteeing reliable data contracts across operational streams and component boundaries.
- **🎨 Modern Enterprise UI:** Crafted with Tailwind CSS and Framer Motion for sleek dark/light modes, fluid micro-interactions, and responsive layout scaling.

---

## 🚀 Tech Stack

- **Frontend Framework:** [React 19](https://react.dev/)
- **Build Tool:** [Vite](https://vitejs.dev/)
- **Language:** [TypeScript 5.x](https://www.typescriptlang.org/)
- **Styling & Animations:** [Tailwind CSS](https://tailwindcss.com/), [Framer Motion](https://www.framer.com/motion/)
- **Charts & UI Primitives:** Custom telemetry components, Lucide icons, and Radix primitives.
- **Deployment:** [Vercel](https://vercel.com/)
- **Workflow & AI Acceleration:** Engineered with advanced AI-assisted patterns for rapid state modeling, telemetry mock generation, and robust edge-case handling.

---

## 🖥️ How It Works

1. **Monitor Operations:** Access the main telemetry dashboard to inspect overall system health, active nodes, and key performance indicators (KPIs).
2. **Manage Incidents:** Navigate to the incident response center to review ongoing alerts, acknowledge warnings, and trigger automated remediation workflows.
3. **Filter & Analyze:** Use global filters and time-range selectors to drill down into specific regional clusters or microservices performance metrics.

---

## 🛠️ Getting Started

Follow these steps to run the project locally:

### Prerequisites

- **Node.js:** `v18.0.0` or higher
- **Package Manager:** `npm`, `yarn`, or `pnpm`

### Installation & Run

1. **Clone the repository:**
```bash
git clone https://github.com/fmadihi/opspilot-enterprise-operations-dashboard.git
cd opspilot-enterprise-operations-dashboard
npm install
