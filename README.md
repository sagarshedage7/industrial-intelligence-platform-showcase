# FactoryMind AI: A Local-First Physical AI Platform for the Shop Floor

<!-- add image: ![FactoryMind AI hero infographic](images/hero-infographic.png) -->
<!-- IMAGE: hero-infographic.png — CHALLENGE / SOLUTION / IMPACT poster for FactoryMind AI (prompt in infographic-prompts.md). -->

*See · Analyse · Optimise · Transform*

Industrial engineering still runs on a stopwatch, a clipboard and a handful of samples. An engineer times five cycles and calls it a standard. Trolleys go missing and nobody knows where they are parked. A blocked exit or a bearing about to fail is spotted only after it causes trouble. FactoryMind AI is my attempt to turn ordinary cameras, sensors and plant data into measurements an engineer can trust. It runs on a single local PC.

---

## The problem

Most shop-floor improvement work is held back by data collection, not by analysis:

| Problem | How it's done today |
|---|---|
| Cycle time & time study | Stopwatch, a handful of cycles |
| Material handling | Trolleys go missing and nobody knows where they are |
| Line balancing | Bottlenecks are found by walking the line |
| Safety | Hazards are noticed too late |
| Machine breakdowns | No early warning |
| Layout drift | Blocked aisles and exits go unnoticed |

Cloud AI platforms could help, but many plants won't send video off site. Many engineers also, rightly, distrust numbers that come from a black box.

## What FactoryMind AI does

FactoryMind AI is a modular web platform that brings computer vision, optimisation, IoT ingest and a local language model together on one plant PC. Its modules fall into five groups:

- **Measure.** Motion study with pose tracking on ordinary video: activity timelines, work-element classification and a full time study with rating and allowances, exported as PDF/Excel reports. It also covers spaghetti diagrams and travel heatmaps, robot-cell and AMR utilisation, golden-sample visual inspection, posture screening (RULA/REBA), and LiDAR floor scans that detect new, missing or moved objects and blocked keep-clear zones.
- **Plan.** Line balancing with OR-Tools CP-SAT, layout optimisation with DXF import and export, from-to matrices and Sankey flow maps, line-simulation scenarios with energy per part and investment figures (NPV, IRR, payback). It also includes a bridge to Autodesk FlexSim that builds the line, finds the bottleneck and searches for the cheapest line that meets the target.
- **Operate.** Trolley tracking from printed colour-and-number plates read by any camera, with optional RFID. Open-vocabulary asset search ("find trolley 24"). Machine data ingest over CSV, REST, MQTT and OPC UA for OEE and WIP. Vibration-based condition monitoring with per-bearing trends and days-to-alarm forecasts.
- **Safety.** CCTV alerts for fire and smoke, missing helmets, a person down and people under a lifted load, each confirmed by a person. A risk register, and emergency alerting with full-screen alarms on every LAN screen, phone messages and calls, three-level escalation and drill mode. This only raises alerts; the certified fire system stays in control.
- **System.** A local LLM copilot, reports, an honest per-feature maturity status, and users, roles and device tokens.

<!-- add image: ![Motion study screen](images/screenshot-motion-study.png) -->
<!-- IMAGE: Screenshot needed. Motion Study: a video with the pose skeleton overlay, the activity timeline below it and the time-study summary panel. Use a public or simulated clip, never real plant footage with identifiable people. -->

## The honesty rule

One design choice matters most: **every number is labelled as measured, calculated or AI-suggested.** AI-inferred activity labels start as drafts for review. Human corrections keep a before/after history. Engineering calculations are deterministic and reproducible. The copilot only phrases facts that come from deterministic tools, and a grounding check flags any number it can't trace back to a source. A KPI is computed only when the source data can actually support it.

## How it works

The platform is a modular monolith. A Next.js UI talks to a FastAPI backend with an embedded PostgreSQL database (with pgvector for image search). Heavy work runs in separate worker processes that claim jobs from a database-backed queue, send heartbeats, and are retried automatically if they stall. Workers can run on the same PC or on extra GPU machines that share the database and storage.

For a motion-analysis job, a worker samples frames from the video and runs batched YOLO pose detection on the GPU. It tracks people with ByteTrack, computes kinematic features, classifies each frame with a configurable rule engine, then smooths and merges the labels into activity segments. Finally it renders an annotated H.264 video.

```mermaid
flowchart LR
    subgraph Sources
        V[CCTV / phone / tripod video]
        M[Machine data: MQTT, OPC UA, CSV]
        S[Vibration sensors]
        L[LiDAR point clouds]
        F[Fire panel / gas detectors]
    end
    Sources --> API[FastAPI backend + embedded PostgreSQL / pgvector]
    API --> Q[(Job queue)]
    Q --> W[GPU workers: YOLO detection & pose, ByteTrack, CLIP search]
    API --> O[Optimisation: OR-Tools CP-SAT, simulation, FlexSim bridge]
    API --> LLM[Local LLM via Ollama - optional]
    W --> API
    API --> UI[Next.js + Tailwind UI]
    API --> AL[Alarm screens on the plant LAN]
```

**Security & privacy.** Video and plant data stay on the plant PC, and no cloud service or paid AI API is required. There are four roles (viewer, operator, engineer, admin), scoped device tokens for sensor gateways and an audit log with a hash chain. LAN access is off by default and limited to networks you allow. The project also has a written threat model.

## Tech stack

- **Backend:** Python 3.12, FastAPI, SQLAlchemy + Alembic, embedded PostgreSQL + pgvector
- **Frontend:** Next.js, TypeScript, Tailwind CSS (an industrial dark theme)
- **Vision:** Ultralytics YOLO (detection and pose), YOLO-World (open-vocabulary detection), ByteTrack, CLIP, OpenCV, CUDA PyTorch
- **Optimisation & simulation:** Google OR-Tools CP-SAT, Autodesk FlexSim (via an add-in bridge)
- **Integration:** MQTT, OPC UA, REST/CSV ingest, RFID
- **AI copilot:** Ollama (local LLM)
- **Ops:** PowerShell setup/start/stop/health/backup/restore scripts for Windows, plus a pytest suite with 400+ tests

## Workflow walkthrough

1. **Set up once** on a Windows PC. One script prepares the environment, models, database and UI, and another starts everything and runs a health check.
2. **Try it without hardware.** Most modules have a "Create simulated sample" button, and simulated data is always labelled as such.
3. **Upload a video** of a workstation. The job runs on the GPU with live progress.
4. **Review the timeline.** Correct, split or relabel activity segments, and every change is kept in a history.
5. **Get the study.** Standard time, value-added ratio and cycle statistics with confidence intervals, exported to PDF or Excel.
6. **Plan improvements.** Balance the line against takt, try layout alternatives and check them in simulation.
7. **Ask the copilot** "where is the bottleneck?". It answers from the computed facts.

<!-- add image: ![Line balancing and layout screen](images/screenshot-line-balancing.png) -->
<!-- IMAGE: Screenshot needed. Assembly Analysis / Factory Layout: station assignment against takt and a before/after layout with material-flow arrows. -->

<!-- add image: ![Safety and emergency alerts](images/screenshot-safety-alerts.png) -->
<!-- IMAGE: Screenshot needed. Safety Monitor alert list with a person-confirmation step, or the full-screen emergency alarm in drill mode. Use simulated data only. -->

## Results so far

All figures come from the project's own test reports. Most were measured on simulated or public data, not on a production line.

| Check | Result | Data |
|---|---|---|
| Trolley plate reading | 597 of 600 plate views read, 0 wrong numbers | Simulated trolleys composited on real factory footage |
| Robot cycle counting | 38 of 39 cycles matched, within ~0.6 s | 2.5 h public recording of a robot cell |
| FlexSim validation | Optimised line ~111 parts/h vs 57 today, and FactoryMind predicted 111 | FlexSim model of a sample line |
| Layout optimisation | −72% material travel by moving 3 machines | Sample layout |
| Floor-scan change detection | 6 of 6 planted changes found, 0 false findings on a re-scan | Simulated LiDAR scans of a sample hall |
| Helmet detection | mAP50 0.896 on the trained helmet model | Training/validation set |

<!-- add image: ![Architecture infographic](images/architecture-infographic.png) -->
<!-- IMAGE: architecture-infographic.png — sources → local platform → measure/plan/operate/safety outputs (prompt in infographic-prompts.md). -->

## Limitations and roadmap

The project keeps a detailed and frank limitations list. The headline items:

- **Activity recognition** is a rule-based heuristic, not a trained model. On held-out public clips its agreement with reference labels is still low, so timelines are drafts for engineer review until it has been checked on your own footage.
- **Small or distant people** are often missed by the pose model. The operator should fill a good part of the frame.
- **Live CCTV/RTSP streaming** isn't connected yet; only uploaded video files are processed.
- **HTTPS isn't built in**, so LAN deployments need a reverse proxy. Production use calls for a dedicated, password-protected PostgreSQL.
- **Fire/smoke detection** found 2 of 3 test fires, with false alarms on 2 of 34 clips. Sparks aren't detected reliably.
- **Ultralytics YOLO is AGPL-3.0**, which affects any distribution.

The roadmap fills gaps in each use-case area: method-drift checks against an approved standard, proposed methods with estimated savings, blocked-aisle and blocked-exit detection, label and barcode verification, push/pull ergonomics, and warehouse picking routes.

---

Source code is private. Interested in a demo or collaboration? Reach out via my portfolio: https://sagarshedage7.github.io
