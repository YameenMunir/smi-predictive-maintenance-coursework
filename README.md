# SMI Predictive Maintenance — CW1 Technical Feasibility Report

**Module:** CSI_6_ARI — Artificial Intelligence  
**Institution:** London South Bank University (LSBU)  
**Lecturer:** Dr Bugra Alkan  
**Assessment:** Coursework 1 (CW1) — 30% of Module Mark  
**Submission Deadline:** 03/03/2026 at 18:00  

---

## Project Overview

This repository contains the research, architecture design, and supporting materials for a **Technical Feasibility Report** on an AI-driven predictive maintenance decision-support system for **Seiryu Mobility Industries (SMI)**, Fleet Systems Division.

SMI is a heavy-duty vehicle manufacturer and fleet operator. The system targets **rare, safety-critical failures** in an auxiliary subsystem responsible for **braking and suspension stability**. Failures are infrequent but can lead to unplanned roadside incidents and major operational disruption. The goal is to detect early indicators of failure before breakdowns occur, using periodic diagnostic snapshots collected from vehicles in operation.

---

## Research Identifier (RI)

The coursework scope is defined by an assigned Research Identifier:

| Component | Code | Description |
|-----------|------|-------------|
| Application Type | **T1** | Failure Detection (Supervised: predicting specific fault classes) |
| Methodological Family | **M4** | Ensemble & Hybrid (Stacking, Boosting, Physics-Informed ML) |
| Search Source | **S3** | SpringerLink |

**RI: T1-M4-S3**

The literature search focused on: *"Ensemble and hybrid ML methods for supervised failure detection in vehicle/industrial diagnostic systems"*, sourced primarily from SpringerLink.

---

## Repository Contents

| File | Description |
|------|-------------|
| `docs/CSI_6_ARI CW1.docx` | Final technical feasibility report (source document) |
| `docs/ARI 2526 CW1 Specification.pdf` | Official coursework specification from LSBU |
| `architecture/End-to-End SMI Predictive Maintenance System Architecture.drawio` | System architecture diagram (draw.io) |
| `literature/s10462-024-11021-9.pdf` | Reviewed paper 1 (SpringerLink) |
| `literature/s10489-024-06206-2.pdf` | Reviewed paper 2 (SpringerLink) |
| `literature/s10791-025-09823-8.pdf` | Reviewed paper 3 (SpringerLink) |
| `literature/s11831-022-09727-6.pdf` | Reviewed paper 4 (SpringerLink) |
| `literature/s13202-025-02070-z.pdf` | Reviewed paper 5 (SpringerLink) |
| `literature/s42452-025-06827-3.pdf` | Reviewed paper 6 (SpringerLink) |

> All 6 reviewed papers are sourced from SpringerLink, satisfying the database constraint (minimum 4 of 6 required from the assigned database S3).

---

## System Architecture

The proposed end-to-end architecture is organised across four deployment zones:

```
[VEHICLE EDGE] → [BACKEND PLATFORM] → [AI LAYER] → [OPERATIONS]
```

### Architecture Modules

| # | Module | Zone | Key Functions |
|---|--------|------|---------------|
| 1 | **On-Vehicle Data Acquisition** | Vehicle Edge | Braking sensors (pressure, wheel speed), suspension/stability sensors, ECU/OBD diagnostics, timestamp + vehicle ID |
| 2 | **Telemetry / Data Transfer** | Vehicle Edge → Backend | Periodic snapshot upload, secure transmission, vehicle gateway to backend |
| 3 | **Ingestion & Logging** | Backend Platform | Data validation, de-duplication, event/time alignment, message queue/API |
| 4 | **Fleet Data Store** | Backend Platform | Time-series DB, maintenance history, labels store, metadata (model, mileage) |
| 5 | **Data Validation & Pre-Processing** | Backend Platform | Missing value handling, outlier filtering, feature construction, class imbalance handling, time-aware/chronological train-validation split |
| 6 | **Model Development (Offline)** | AI Layer | Imbalance-aware ensemble classifiers (GBDT, XGBoost, stacking architectures), hybrid pipeline, hyperparameter tuning, recall-focused optimisation (failure class priority) |
| 7 | **Failure Detection Inference** | AI Layer | Input: latest diagnostic snapshot → Output: probabilistic failure risk score; threshold policy; probability calibration; risk-adjusted threshold tuning |
| 8 | **AI Maintenance Agent** | AI Layer | Risk scoring & ranking, recommended actions, priority queue, explainability summary, uncertainty awareness, human-in-the-loop validation (optional override) |
| 9 | **Decision-Support Outputs** | AI Layer → Operations | Ranked alerts (high/medium/low), maintenance dashboard, work-order trigger |
| 10 | **Monitoring, Audit & Continuous Improvement** | Operations | Performance monitoring, data drift detection, alert outcome tracking, feedback loop (outcomes → labels store), retrain trigger, concept drift detection |

### Feedback Loop (Critical)

Confirmed maintenance outcomes flow from Module 9 back through Module 10 into the labels store (Module 4), enabling continuous model retraining and performance improvement over time.

---

## Report Structure (CW1)

The technical feasibility report follows this section structure:

1. **Literature Selection and Review Scope** (~150 words) — inclusion/exclusion criteria, scope boundaries, reproducible search protocol, database compliance
2. **Comparative Analysis of Technical Approaches** (~750 words) — critical synthesis across pre-processing methods, modelling strategies, evaluation metrics, and decision-support considerations
3. **Summary Table of Reviewed Works** — structured table covering all 6 papers (reference, database, dataset, pre-processing, models, metrics, decision-support element, key contribution, key limitation)
4. **Gap Analysis and Feasibility Requirements** (~200 words) — technically precise gaps identified across reviewed literature, linked to deployment constraints
5. **System Architecture Specification for SMI** (~250 words) — rationale for the end-to-end architecture, data flow, AI maintenance agent role, and alignment with literature gaps
6. **References** — IEEE or Harvard style
7. **AI Statement** — declaration of AI tool usage

**Word count target:** ~1,500 words (max 2,000), excluding title page, captions, tables, and bibliography.

---

## Mark Distribution

| Component | Weight |
|-----------|--------|
| Literature selection protocol and review scope | 10% |
| Comparative technical analysis | 30% |
| Summary table of reviewed works | 15% |
| Gap analysis and feasibility requirements | 15% |
| System architecture specification | 20% |
| Academic writing quality and presentation | 10% |

---

## Key Technical Design Decisions

### Problem Formulation
- **Task type:** Binary/multi-class supervised failure detection
- **Input:** Periodic diagnostic snapshots (multi-sensor, ECU/OBD data)
- **Output:** Probabilistic failure risk score with calibrated thresholds
- **Challenge:** Severe class imbalance (rare failure events), distribution shift over vehicle lifetime

### Methodology Justification (M4 — Ensemble & Hybrid)
- **GBDT / XGBoost:** Strong performance on tabular diagnostic data; inherently handles missing features; effective with SMOTE/class-weight rebalancing
- **Stacking architectures:** Combine diverse base learners to reduce variance and improve recall on rare failure class
- **Recall-focused optimisation:** In safety-critical settings, missed failures (false negatives) carry a higher operational cost than false alarms — metric selection prioritises recall and F-beta with β > 1

### Evaluation Strategy
- Chronological (time-aware) train/validation split to prevent data leakage
- Metrics: Recall, Precision, F2-score, AUC-PR (preferred over AUC-ROC under class imbalance), Matthews Correlation Coefficient
- Decision threshold tuned against asymmetric cost function (missed failure >> false alarm)

### AI Maintenance Agent
- Consumes calibrated risk scores from the inference module
- Outputs ranked, explainable alerts with uncertainty estimates
- Supports human-in-the-loop override for borderline cases
- Audit trail maintained for all recommendations and outcomes

---

## Submission

- **Format:** Single PDF file
- **Filename:** `CSI_6_ARI_2526_CW1_<Student_ID>.pdf`
- **Submission via:** Module Moodle site
- **Late deadline:** 10/03/2026 at 18:00

---

## Academic Integrity

All reviewed sources are properly cited. AI tools were used to assist with organisation and language — all content, analysis, and critical judgements are the author's own. The student remains fully responsible for accuracy of all cited sources and submitted content.

> Pass mark for CW1: 30/100. Overall module pass: 40/100 (CW1 = 30%, CW2 = 70%).
