<h1 align="center">🚨 n8n Sentinel Circuit-Breaker Engine</h1>
<h3 align="center">Production-Grade Three-State Fault Isolation, Stateful Exponential Backoff with Full Jitter & Self-Healing Telemetry Pipeline</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Distributed_Systems-007ACC?style=for-the-badge&logo=diagrams.net&logoColor=white" alt="Architecture">
  <img src="https://img.shields.io/badge/Automation-n8n_Core-FF6C37?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/State_Management-Stateful_Static_Data-38A169?style=for-the-badge&logo=javascript&logoColor=white" alt="State Management">
  <img src="https://img.shields.io/badge/Resilience-100%25_Deterministic-F54E42?style=for-the-badge&logo=dependabot&logoColor=white" alt="Resilience">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge" alt="License">
</p>

<p align="center">
  <img src="assets/workflow-canvas.png" alt="n8n Sentinel Circuit-Breaker Canvas View" width="100%">
</p>

---

## 📖 The Philosophy: The Zero-AI Pure Engineering Challenge

In an industry currently infatuated with wrapping every problem in a prompt, the **n8n Sentinel Circuit-Breaker Engine** was born from a deliberate constraints-driven challenge:

> *"Build a resilient, production-grade distributed systems pattern natively inside a visual automation runner using **zero AI agent nodes**, zero LLMs, and zero black-box orchestration."*

While AI orchestration is powerful, foundational backend resilience patterns are timeless. When a high-throughput webhook ingress handles mission-critical backend transactions (such as player matchmaking queues, payment processing gateways, or external analytical triggers), failure to manage downstream network degradation results in system-wide cascading failure. 

This engine is a **100% deterministic, stateful solution** that brings textbook software engineering principles—State Machines, Exponential Backoff, Randomized Full Jitter, Canary Probes, and Dead-Letter Queues—directly onto the visual canvas. It proves that the tool is merely the implementation vehicle; the architecture always comes first.

---

## 🏗️ The Complete Three-State Machine Topology

Unlike basic automation flows that retry a failing node indefinitely until the server crashes, Sentinel implements the complete textbook **Three-State Circuit Breaker State Machine** (`CLOSED`, `OPEN`, `HALF_OPEN`).

```text
       ┌───────────────────────── [ CLOSED ] ─────────────────────────┐
       │                                                              │
(5x Continuous Fails)                                         (Canary Probe Success)
       │                                                              │
       ▼                                                              ▲
   [ OPEN ] ───(Heartbeat Pass)───► [ HALF_OPEN ] ───(Probe Fail)─────┘
```

### 🟢 1. CLOSED State (System Normal)
Traffic flows unimpeded through the primary route. Ingress payloads strike the target infrastructure natively. The system stays vigilant, watching response headers for $< 400$ validation.

### 🔴 2. OPEN State (Fault Isolation & Shielding)
If the downstream target suffers a major outage (5 consecutive terminal execution failures), the circuit breaker trips to `OPEN`. Long-term static storage is locked. Any new incoming requests are intercepted immediately at the gate on step one and safely diverted straight to the Dead-Letter Queue (DLQ) without ever hitting the degraded server. This shields your infrastructure from API congestion and database lockups.

### 🔵 3. HALF_OPEN State (The Canary Test)
Instead of reopening the floodgates completely when a background health test passes, the circuit advances cautiously to `HALF_OPEN`. It allows exactly one canary request through.
* **If the canary succeeds:** The circuit fully resets to `CLOSED`, and regular traffic lanes resume.
* **If the canary fails:** The engine realizes the recovery was an illusion, protects the server from a thundering herd problem, and immediately hard-trips back to `OPEN` without wasting system resources on unnecessary retry loops.

---

## ⚡ Core Engineering Highlights

### 🧠 Stateful Architecture via Global Memory Space
Workflows are traditionally treated as stateless, isolated runs. Sentinel breaks this limitation by utilizing n8n's long-term static database scope via `$getWorkflowStaticData('global')`. This allows memory to persist seamlessly across completely separate execution instances, giving the engine a persistent memory of system health across thousands of inbound webhooks.

### 🎲 Exponential Backoff with Full Jitter Math
Most superficial workflows implement fixed delays during an outage, causing a synchronized retry storm when thousands of failed requests wake up and hit the server at the exact same millisecond. Sentinel completely eliminates this by running an asynchronous algorithmic backoff calculation with randomized full jitter inside a native JS runtime node:

$$\text{TempWait} = \min\left(\text{MaxBackoff}, \, \text{Base} \times 2^{\text{Attempt}}\right)$$

$$\text{FinalSleep} = \text{Random}(0, \, \text{TempWait})$$

This distributes network load symmetrically across time, smoothing out traffic spikes during infrastructure recovery.

### 🫀 Independent Async Heartbeat Recovery Loop
The self-healing aspect runs completely out-of-band via an automated cron trigger running every 2 minutes. A guard constraint ensures it stays completely dormant unless `circuitState === 'OPEN'`. The moment an outage occurs, the heartbeat wakes up, conducts isolated target diagnostic pings, and safely guides the system back online via the `HALF_OPEN` state.

---

## 🛠️ Step-by-Step Local Setup

### Prerequisite
* An active instance of **n8n** (Self-hosted Docker, Cloud, or Desktop).

### 📦 Installation
1. Download the `workflow.json` file from this repository.
2. Open your n8n workspace canvas.
3. Click on the three dots in the upper right-hand corner and select **Import from File** (or simply press `Ctrl + V` anywhere directly on the canvas grid).
4. Connect your ingress webhooks to the **Webhook Trigger** node.

### 🔧 Configuration Environment
Inside the canvas, you only need to update your base destination endpoints inside two specific nodes:
* **HTTP Request Node:** Change the URL target to point to your main upstream production backend API.
* **Heartbeat Ping Test Node:** Point the URL to your service's official health check destination (e.g., `https://api.yourdomain.com/v1/health-check`).

---

## 🧪 Master Validation Test Matrix

To test the system flawlessly without taking down a real live backend, use a free mocking API like `httpstat.us` to simulate state transitions:

1. **Verify the Happy Path (CLOSED):** Set your target URL inside the HTTP node to `https://httpstat.us/200`. Fire a webhook payload. Watch it instantly clear the health gate and route cleanly into *Process Completed Successfully*.
2. **Verify the Tripping Path (OPEN):** Swap the URL to `https://httpstat.us/500`. Trigger the webhook consecutively. Watch the engine dynamically increment retry counts, scale back wait times using randomized jitter, and on the 5th attempt, instantly change global memory to `OPEN` and drop the item cleanly into the Dead-Letter Queue (DLQ).
3. **Verify Infrastructure Shielding:** Leave the URL at `500`. Fire a brand new webhook payload. Observe that the execution route immediately skips the HTTP node entirely, protecting your server from further strain, and routes the request directly to safety.
4. **Verify the Canary Recovery Loop (HALF_OPEN):** Set the Heartbeat Ping node to `https://httpstat.us/200`. Manually click "Test Step" on The Heartbeat. Watch it evaluate the open state, pass verification, change memory state to `HALF_OPEN`, and wait for the next incoming webhook to prove system health.

---

## ⚖️ License & Community Contribution

This project is 100% free, open-source software released under the permissive **MIT License**. It is built entirely using vanilla, out-of-the-box n8n core capabilities without commercial tier lockouts. Pull requests, performance optimizations, and regional architecture forks are highly welcomed.
