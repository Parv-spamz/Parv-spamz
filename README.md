<div align="center">

# Parv Arora

### Data • Science • Business • Analytics

<br/>

<img src="https://raw.githubusercontent.com/Parv-spamz/Parv-spamz/output/github-contribution-grid-snake-dark.svg" alt="GitHub Contribution Snake" width="860" />

<table align="center" width="860" style="border-collapse: collapse; border: none; margin: 12px auto 0 auto;">
  <tr align="center">
    <td align="center" width="45%" style="border: none; padding: 4px;">
      <a href="https://github.com/Parv-spamz">
        <img height="195" src="https://github-stats-extended.vercel.app/api/top-langs?username=Parv-spamz&layout=compact&langs_count=6&bg_color=0d1117&title_color=38bdf8&text_color=c9d1d9&border_color=30363d&border_radius=8" alt="Top Languages" />
      </a>
    </td>
    <td align="center" width="55%" style="border: none; padding: 4px;">
      <a href="https://github.com/Parv-spamz">
        <img height="195" src="https://streak-stats.demolab.com/?user=Parv-spamz&background=0d1117&border=30363d&stroke=30363d&ring=38bdf8&fire=38bdf8&currStreakNum=38bdf8&sideNums=c9d1d9&currStreakLabel=8b949e&sideLabels=8b949e&dates=8b949e&border_radius=8" alt="GitHub Streak" />
      </a>
    </td>
  </tr>
</table>

</div>

---

## Technical Competencies

<div align="center">

<p align="center">
  <sub><b>LANGUAGES</b></sub><br/>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,java,cpp,ts,js,html,css&theme=dark" alt="Programming Languages" />
  </a>
</p>

<p align="center">
  <sub><b>CORE SYSTEMS &amp; DATABASES</b></sub><br/>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=postgres,sqlite,mysql,docker,linux,bash&theme=dark" alt="Core Systems and Databases" />
  </a>
</p>

<p align="center">
  <sub><b>TOOLING &amp; FRAMEWORKS</b></sub><br/>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=flask,react,tailwind,git,githubactions,postman&theme=dark" alt="Tooling and Frameworks" />
  </a>
</p>

</div>

---

## Featured Systems & Projects

### 01. CRoyaleAI — AI That Plays Clash Royale
`Game AI · Machine Learning · Reinforcement Learning`

An AI agent that learns to play Clash Royale using match replays and simulated games. It chooses which card to play and where to place it without accessing information hidden from the player.

- **Learns from Real Matches:** Uses 14,818 matches and over 3.5 million training records to learn how to play.
- **Makes Its Own Decisions:** Learns which cards to use, when to act, and where to place troops.
- **Tests and Improves Its Strategy:** Trains in a C++ game simulator and predicts troop and projectile movement to help account for input delays.

**Tech Stack:** `Python` `C++` `Spatial Transformer Model` `PPO Reinforcement Learning` `Android Engine Tools`

[View Source](https://github.com/Parv-spamz/CRoyaleAI)
<p align="right">
  <a href="https://github.com/Parv-spamz/CRoyaleAI">
    <img src="https://img.shields.io/badge/View%20Source-GitHub-0d1117?style=for-the-badge&logo=github&logoColor=38bdf8&labelColor=161b22" height="30" alt="View Source" />
  </a>
</p>

---

### 02. HEATtoLOAD — India Peak Electricity Demand & Thermal Sensitivity
`Empirical Econometrics · Climate Risk · Energy Telemetry · Production Glassmorphism`

An end-to-end, reproducible empirical investigation quantifying the non-linear relationship between ambient temperature, humidity, and daily peak electricity demand across 16 major Indian states (>85% of national consumption).

- **Grid-India & ERA5 Telemetry:** Pairs 735 consecutive days of official SCADA telemetry with ECMWF ERA5 reanalysis to isolate weather-driven cooling demand.
- **Thermal Sensitivity Modeling:** Discovers a national marginal sensitivity of +2,761.9 MW/°C (+1.62%/°C) with state-level cooling inflection thresholds between 22°C and 27°C.
- **Glassmorphic Cockpit:** Interactive analytics cockpit with real-time scenario simulation, 10/10 verified test suite, and cryptographically hashed claims.

**Tech Stack:** `Python` `DuckDB` `Polars` `ECMWF ERA5` `Grid-India SCADA` `LightGBM` `JavaScript` `CSS Glassmorphism` `Pytest`

[View Source](https://github.com/Parv-spamz/HeatToLoad)
<p align="right">
  <a href="https://github.com/Parv-spamz/HeatToLoad">
    <img src="https://img.shields.io/badge/View%20Source-GitHub-0d1117?style=for-the-badge&logo=github&logoColor=38bdf8&labelColor=161b22" height="30" alt="View Source" />
  </a>
</p>

---

### 03. GradeNest — Multi-School Academic Records & Credential Platform
`[Private Project]` • `Full-Stack Development · Multi-Tenant SaaS · Cryptographic Verification`

A multi-tenant school management platform that brings marks entry, maker-checker review, report card generation, certificates, exams, timetables, and fee ledgers into one database-isolated system.

- **Maker-Checker Marks Workflow:** Subject teachers enter marks, class teachers verify or return lists and submit merged class spreadsheets, and administrators generate and release whole-class report card batches.
- **Database-Level Tenant Isolation:** Enforces PostgreSQL Row-Level Security (RLS) on every tenant table, dynamic assignment-based permissions, `httpOnly` cookie sessions with CSRF protection, Keycloak OIDC, and an append-only audit log.
- **Tamper-Evident PDFs & AI Insights:** Renders sealed report cards and certificates via Gotenberg with SHA-256 hashes, QR verification endpoints, versioned corrections, and Gemini-powered teacher remark suggestions across 40+ pages.

**Tech Stack:** `Next.js 16` `React 19` `FastAPI` `Python` `PostgreSQL 16 (RLS)` `Celery` `Redis` `Gotenberg` `Keycloak` `Tailwind CSS` `Gemini` `SHA-256 QR`

---

### 04. CPU Scheduling Visualiser — Interactive 3D OS Scheduler
`Operating Systems · 3D WebGL · Interactive Simulation`

An interactive 3D ATX motherboard simulation that visualizes how CPU scheduling algorithms—FCFS, SJF, Priority, and Round Robin—dispatch processes from storage to RAM and onto the CPU core, one event at a time.

- **Real-Time 3D Hardware Pipeline:** Procedurally built with React Three Fiber and Three.js; processes travel from the SSD across the board, queue in DDR5 ready-queue slots, and execute on the CPU socket with a live time-slice ring.
- **Pure TypeScript Scheduling Engine:** Simulates preemptive and non-preemptive FCFS, SJF, Priority, and Round Robin algorithms, backed by 104 Vitest unit tests, a synchronized Gantt chart scrubber, and shareable URL state.
- **Algorithm Comparison & Metrics:** Benchmarks all four algorithms side-by-side on the same workload—reporting waiting, turnaround, and response times, CPU utilization, context switches, and CSV export.

**Tech Stack:** `TypeScript` `React 19` `Three.js` `React Three Fiber` `Zustand` `Vite` `Vitest`

[Live Demo](https://cpu-scheduling-visualiser.netlify.app/#w=0.6.2,0.2.1,0.4.3&a=fcfs&q=2&p=0&h=1) · [View Source](https://github.com/Parv-spamz/CPU-scheduling-visualiser)
<p align="right">
  <a href="https://cpu-scheduling-visualiser.netlify.app/#w=0.6.2,0.2.1,0.4.3&a=fcfs&q=2&p=0&h=1">
    <img align="left" src="https://img.shields.io/badge/Live%20Demo-Launch%203D%20App%20%E2%86%97-0284c7?style=for-the-badge&logo=netlify&logoColor=38bdf8&labelColor=0d1117" height="30" alt="Live Demo" />
  </a>
  <a href="https://github.com/Parv-spamz/CPU-scheduling-visualiser">
    <img src="https://img.shields.io/badge/View%20Source-GitHub-0d1117?style=for-the-badge&logo=github&logoColor=38bdf8&labelColor=161b22" height="30" alt="View Source" />
  </a>
</p>

---

### 05. Canteen Sales Regression — Demand Forecasting & Kitchen Analytics
`Machine Learning · Demand Forecasting · Retail Analytics`

An end-to-end sales analytics and Random Forest demand forecasting system that turns 5,970 canteen orders across 180 days into a 7-day kitchen preparation schedule.

- **Zero-Filled Demand Modeling:** Aggregates order logs into a 1,260-row daily demand table and trains a scikit-learn Random Forest pipeline on a strict chronological split (Test R² = 0.716, MAE = 1.53 portions).
- **Actionable Kitchen Forecasting:** Generates per-item 7-day preparation plans with projected units, expected revenue, and peak demand days to reduce food waste and stockouts.
- **Interactive Analytics Dashboard:** Multi-tab Streamlit and Plotly interface tracking KPIs, 7-day moving revenue trends, hourly rush windows, product shares, and feature importances.

**Tech Stack:** `Python` `scikit-learn` `Pandas` `NumPy` `Streamlit` `Plotly` `Pytest`

[View Source](https://github.com/Parv-spamz/canteen-sales-regression)
<p align="right">
  <a href="https://github.com/Parv-spamz/canteen-sales-regression">
    <img src="https://img.shields.io/badge/View%20Source-GitHub-0d1117?style=for-the-badge&logo=github&logoColor=38bdf8&labelColor=161b22" height="30" alt="View Source" />
  </a>
</p>

---

### 06. Doctor Appointment Scheduling System
`Healthcare · Web Development · Automation`

A doctor appointment system that adjusts the schedule when a procedure runs late and helps patients avoid unnecessary waiting.

- **Adjusts Appointment Times:** Uses procedure durations to update later appointments when delays occur.
- **Sends Text Messages:** Uses Twilio to notify patients about schedule changes.
- **Simple Booking Interface:** Provides a dark-themed web interface for doctors to manage schedules and patients to book appointments.

**Tech Stack:** `Python` `Flask` `HTML` `JavaScript` `SQLite` `Twilio SMS`

[View Source](https://github.com/Parv-spamz/Parv_Arora_Anshika_Trikha_Doctor_Appointment_Scheduling_System)
<p align="right">
  <a href="https://github.com/Parv-spamz/Parv_Arora_Anshika_Trikha_Doctor_Appointment_Scheduling_System">
    <img src="https://img.shields.io/badge/View%20Source-GitHub-0d1117?style=for-the-badge&logo=github&logoColor=38bdf8&labelColor=161b22" height="30" alt="View Source" />
  </a>
</p>

---

<p align="center">
  <a href="https://github.com/Parv-spamz">
    <img width="100%" src="https://raw.githubusercontent.com/Parv-spamz/Parv-spamz/output/activity-graph.svg?v=1" alt="GitHub Activity Trends"/>
  </a>
</p>

<div align="center">

<table align="center" width="860">
  <tr align="center">
    <td align="center" width="50%">
      <a href="mailto:aro.parth@gmail.com">
        <img src="https://img.shields.io/badge/Direct%20Inquiries-aro.parth%40gmail.com-0d1117?style=flat-square&logo=gmail&logoColor=38bdf8&labelColor=161b22" height="32" alt="Direct Mail" />
      </a>
    </td>
    <td align="center" width="50%">
      <a href="https://www.linkedin.com/in/parv-arora2209/">
        <img src="https://img.shields.io/badge/Professional%20Network-parv--arora2209-0d1117?style=flat-square&logo=linkedin&logoColor=38bdf8&labelColor=161b22" height="32" alt="LinkedIn" />
      </a>
    </td>
  </tr>
  <tr align="center">
    <td align="center" width="50%">
      <a href="https://github.com/Parv-spamz">
        <img src="https://img.shields.io/badge/Developer%20Identity-Parv--spamz-0d1117?style=flat-square&logo=github&logoColor=38bdf8&labelColor=161b22" height="32" alt="GitHub" />
      </a>
    </td>
    <td align="center" width="50%">
      <a href="https://www.instagram.com/parv.spamz/?hl=en">
        <img src="https://img.shields.io/badge/Visual%20%2F%20Personal-%40parv.spamz-0d1117?style=flat-square&logo=instagram&logoColor=38bdf8&labelColor=161b22" height="32" alt="Instagram" />
      </a>
    </td>
  </tr>
</table>

</div>
