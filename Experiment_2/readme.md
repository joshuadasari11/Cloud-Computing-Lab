# Experiment 2: Memory Performance Analysis
## Virtual Machine vs Docker Container

**Systems / Cloud Lab Coursework — KLE Technological University**

This experiment measures memory performance with **Sysbench** on an Ubuntu virtual machine (VMware Workstation) and inside a **Docker container**, using the same benchmark parameters.

This README documents one run in each environment.

---

## 1. Aim

To compare memory write performance of a virtual machine and a Docker container using Sysbench.

## 2. Objectives

- Run the Sysbench memory test in the Ubuntu VM.
- Run the same test inside a Docker container.
- Record throughput, total time and latency.
- Calculate the difference between the two environments.

## 3. Environment and Tools

| Component | Observed details |
|---|---|
| Hypervisor | VMware Workstation |
| Guest OS | Ubuntu |
| Container platform | Docker, run from inside the Ubuntu VM |
| Container image | `vm-container-benchmark` |
| Benchmark | Sysbench 1.0.20 (LuaJIT 2.1.0-beta3) |
| Block size / total size | 1 MiB / 10 GiB |
| Threads | 4 |
| Operation / scope | write / global |

**Configuration note:** The container ran inside the same VM, so this compares a process in the VM with a container on that VM. The container command did not set the recommended `--cpus=4 --memory=8g` limits. The VM's CPU and RAM allocation was not captured.

## 4. Commands Used

### 4.1 VM test

```bash
mkdir -p ~/vm-vs-container-performance/results/raw/memory/vm
sysbench memory \
  --memory-block-size=1M \
  --memory-total-size=10G \
  --threads=4 \
  run
```

### 4.2 Container test

```bash
mkdir -p ~/vm-vs-container-performance/results/raw/memory/container
docker run --rm \
  vm-container-benchmark \
  sysbench memory \
  --memory-block-size=1M \
  --memory-total-size=10G \
  --threads=4 \
  run
```

`--rm` removes the container when the test ends. Both tests write 10 GiB in 1 MiB blocks using 4 threads.

## 5. Execution Screenshots

### Screenshot 1 — VM memory benchmark

<img width="1536" height="1045" alt="vm-memory-benchmark" src="https://github.com/user-attachments/assets/e9d2d15c-0f30-4e98-a386-575073633a8d" />


### Screenshot 2 — Container memory benchmark

<img width="1536" height="1046" alt="container-memory-benchmark" src="https://github.com/user-attachments/assets/1f4686c0-f829-422b-9fd8-35c407fea2fd" />


### Figure 1 — Comparison chart

<img width="2100" height="675" alt="memory-comparison" src="https://github.com/user-attachments/assets/bd009f7e-8c65-49b5-a529-aa8cb7c14e57" />


## 6. Observed Results

| Metric | VM | Container |
|---|---:|---:|
| Throughput (MiB/s) | 108,900.87 | 123,725.89 |
| Operations per second | 108,900.87 | 123,725.89 |
| Total time (s) | 0.0931 | 0.0819 |
| Total events | 10,240 | 10,240 |
| Minimum latency (ms) | 0.02 | 0.02 |
| Average latency (ms) | 0.03 | 0.03 |
| Maximum latency (ms) | 3.04 | 1.13 |
| 95th percentile latency (ms) | 0.03 | 0.03 |
| Latency sum (ms) | 341.60 | 312.08 |

### Meaning of the results

- **Throughput:** Data written per second. Higher is better.
- **Total time:** Time needed to write 10 GiB. Lower is better.
- **Latency:** Time to complete one 1 MiB write. Lower is better.

## 7. Observation and Comparison

| Metric | Formula | Container relative to VM |
|---|---|---:|
| Throughput | (C − VM) / VM × 100 | 13.61% higher |
| Total time | (VM − C) / VM × 100 | 12.03% lower |
| Maximum latency | (VM − C) / VM × 100 | 62.83% lower |
| Average latency | Reported values | No visible difference |

The container recorded higher throughput in this run. Average and 95th percentile latency were the same at the reported precision.

## 8. Important Notes

1. Only one run was captured per environment. The manual asks for 10.
2. Each run lasted under 0.1 s, so small scheduling delays can noticeably change the result.
3. Because the container ran inside the VM, the difference cannot be attributed to the container avoiding virtualization overhead. This run does not identify its cause.
4. Maximum latency reflects a single slowest event and is not a reliable basis for comparison on its own.
5. Resource usage (`htop`, `vmstat`, `docker stats`) was not captured.

## 9. Conclusion

In this run the container achieved **123,725.89 MiB/s** against **108,900.87 MiB/s** for the VM, about **13.61% higher**, with the same average latency of **0.03 ms**. A single very short run is not enough to conclude that containers are faster for memory operations; repeated runs under matched resource limits are needed.

---

**End of Experiment 2**
