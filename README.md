# 🚀 Hermes: Accelerating Long-Latency Load Requests via Off-Chip Prediction

**Author**: Harsh Vishwakarma  
**Institution**: IIIT Delhi  
**Course**: Computer Architecture – Midterm Project  
**Group**: 38 (Solo)

---

## 📌 Problem Statement

Modern processors suffer performance bottlenecks due to long-latency memory fetches. Even with sophisticated prefetchers and large on-chip caches, many load requests still stall waiting for off-chip memory. The delay is compounded by the time spent confirming cache misses across multiple levels.

---

## 🎯 Motivation

Despite architectural advances, off-chip memory access remains a critical performance limiter. Prefetchers often mispredict, and cache hierarchies introduce latency just to confirm a miss. This project aims to address these inefficiencies by predicting off-chip loads early and bypassing cache lookup delays.

---

## 🧠 Proposed Solution: Hermes

Hermes introduces a perceptron-based off-chip load predictor called **POPET**. It:

- Learns patterns from program features (e.g., PC sequences, byte offsets)
- Predicts which loads will miss all cache levels
- Initiates early memory fetches while cache lookup continues in parallel

This speculative strategy reduces critical path latency for off-chip loads and improves performance under various system configurations.

---

## ⚠️ Limitations

- **Prediction Accuracy**: False positives increase memory traffic and DRAM contention
- **Class Imbalance**: Only ~5% of loads go off-chip, making training biased
- **Prefetcher Interference**: Distinguishing program loads from prefetcher-induced loads is challenging

---

## 🧪 Experimental Setup

- Simulator: [ChampSim](https://github.com/ChampSim/ChampSim)
- Configuration: 8-core, 2-channel DRAM
- Workload Type: Homogeneous (same trace on all cores)
- Warmup: 10M instructions  
- Simulation: 50M instructions

### 🧵 Trace Files Used

| Trace | Description |
|-------|-------------|
| 602.gcc_s | Compiler workload |
| 603.bwaves_s | Scientific simulation |
| 605.mcf_s | Combinatorial optimization |
| 621.wrf_s | Weather forecasting |
| 631.deepsjeng_s | AI search algorithm |

---

## 📊 Key Results

### IPC Comparison (8-Core)

| Trace | Baseline IPC | SPP IPC | Speedup |
|-------|--------------|---------|---------|
| gcc_s | 3.0110 | 1.0077 | 0.335 |
| bwaves_s | 3.7170 | 0.5429 | 0.146 |
| mcf_s | 1.0078 | 0.1340 | 0.133 |
| wrf_s | 1.7011 | 0.2551 | 0.150 |
| deepsjeng_s | 9.7250 | 1.2137 | 0.125 |

### DRAM Congestion (AVG DBUS CONGESTED CYCLE)

| Trace | Baseline (8-core) | SPP (8-core) |
|-------|-------------------|--------------|
| gcc_s | 2.93 | 3.07 |
| bwaves_s | 3.20 | 3.15 |
| mcf_s | 4.11 | 3.64 |
| wrf_s | 5.83 | 3.83 |
| deepsjeng_s | 16.93 | 13.78 |

---

## 🧮 Performance Metrics

- **IPC**: Instructions per cycle  
- **LLC MPKI**: Last-Level Cache Misses per Kilo Instructions  
- **Individual Speedup (IS)**: IPC with prefetcher / IPC without  
- **Weighted Speedup (WS)**: Sum of individual speedups  
- **Harmonic Speedup (HS)**: Harmonic mean of speedups  
- **Unfairness**: Ratio of max to min speedup across cores

---

## 📚 Reference

Patel, M. et al. *Hermes: Accelerating Long-Latency Load Requests via Perceptron-Based Off-Chip Load Prediction*. IEEE/ACM MICRO 2024.

---

## 🛠️ How to Run

```bash
bin/champsim-8core-2ch \
  --warmup-instructions 10000000 \
  --simulation-instructions 50000000 \
  ~/ChampSim/traces/<trace>.champsimtrace.xz
