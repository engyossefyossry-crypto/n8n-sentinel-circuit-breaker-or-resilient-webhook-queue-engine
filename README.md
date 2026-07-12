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
