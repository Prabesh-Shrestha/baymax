# 🤖 Baymax Care Companion — ROS2 Repair Challenge

> “Hello. I am Baymax, your personal healthcare companion.”

---

## Overview

Baymax Care Companion is a ROS 2–based distributed system that simulates a healthcare monitoring robot.

The system consists of three main nodes:

1. **Vitals Publisher** – Simulates patient heart rate and oxygen saturation.
2. **Filter Node** – Applies moving average filtering to smooth sensor noise.
3. **Triage Node** – Evaluates filtered vitals and determines care status.

The entire system runs inside a Dockerized ROS 2 Humble environment.

---

## Current Status

Baymax used to operate correctly.

At present, the system behavior is degraded or incorrect.

Your task is to diagnose, repair, and restore full functionality.

---

## Environment Setup

From the repository root:

### Build

```bash
docker compose build
````

### Start Container

```bash
docker compose up -d
```

### Enter Container

```bash
docker compose exec baymax bash
```

### Launch System

```bash
ros2 launch baymax_care_companion baymax_pipeline.launch.py
```

---

## Expected System Behavior (When Fully Correct)

When functioning properly:

* All three nodes should launch.
* Vitals should publish continuously.
* Filtered topics should update in real-time.
* Triage node should output appropriate status messages.

---

## Expected ROS Graph

The following nodes must be running:

```
/baymax_vitals_pub
/baymax_filter_node
/baymax_triage_node
```

---

## Expected Topics

```
/baymax/vitals/heart_rate_bpm
/baymax/vitals/spo2_pct
/baymax/vitals/heart_rate_bpm_filtered
/baymax/vitals/spo2_pct_filtered
```

---

## Expected Runtime Output

Under normal conditions, Baymax should print messages such as:

```
You are satisfied with your care. SpO2=97.1% HR=78.3
```

Occasionally:

```
Attention required: SpO2=91.8% HR=115.2
```

Rarely:

```
EMERGENCY: SpO2=88.2% HR=130.5
```

The system should continuously update and reflect realistic behavior.

---

# 📋 Deliverables

You must submit:

1. A corrected version of the repository.
2. A written report: `DEBUG_REPORT.md`
3. Required screen recoreded video of the code functioning when running the command.  

---

# 📑 Required Report Structure (`DEBUG_REPORT.md`)

Your report must contain the following sections:

---

## 1. Summary of Issues Identified

For each issue found:

* File name
* Root cause
* Why the system failed or misbehaved

---

## 2. Debugging Methodology

Explain:

* How you identified the issue
* What ROS tools or techniques you used
* Why your fix is correct

---

## 3. Fix Implementation

For each fix:

* What you changed
* Why the change resolves the issue
* Why it does not introduce side effects

---

## 4. Verification

Explain how you verified:

* All nodes launch successfully
* Topics publish correctly
* Triage behavior is correct
* System remains stable

---

# 📸 Required Screenshots

You must include screenshots demonstrating the following:

### 1. Node List

Output of:

```bash
ros2 node list
```

Showing all three nodes running.

---

### 2. Topic List

Output of:

```bash
ros2 topic list
```

Showing all expected topics.

---

### 3. Live Filtered Topic Data

Output of:

```bash
ros2 topic echo /baymax/vitals/spo2_pct_filtered
```

Showing continuously updating values.

---

### 4. Correct Triage Behavior

Terminal output demonstrating:

* Normal condition message
* Attention condition
* Emergency condition

---

# Submission Requirements

Submit:

* Git repository (or patch/PR)
* `DEBUG_REPORT.md`
* Screenshots folder (e.g., `/evidence`)

---

# Final System Status (Target)

```
Baymax Care Companion v1.0

System state: OPERATIONAL
Diagnostic state: CLEAR
Care capability: FULL

Patient status: MONITORED
```

Restore Baymax to full functionality.

```
