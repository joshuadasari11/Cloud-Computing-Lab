# Performance Analysis of Type-1 and Type-2 Hypervisors
## Proxmox VE (Type-1) vs VMware Workstation (Type-2)

**Deep Learning / Systems Lab Coursework — KLE Technological University**

This experiment studies virtual-machine performance under two hypervisor types: **Proxmox VE (Type-1)** and **VMware Workstation (Type-2)**. The lab manual describes creating comparable Ubuntu virtual machines and using **Sysbench** to measure CPU performance.

This README documents the **VMware Workstation (Type-2) portion** using the six execution screenshots supplied for this run.

---

## 1. Aim

To inspect the Ubuntu virtual machine configuration, monitor its CPU, memory and disk resources, and measure CPU performance using Sysbench in a Type-2 hypervisor environment.

## 2. Objectives

- Identify the guest operating system and virtualized hardware.
- Inspect CPU, memory and disk information from Ubuntu.
- Monitor running processes and resource utilization.
- Install and verify Sysbench.
- Run a CPU benchmark and record its performance statistics.
- Keep the observations available for comparison with the Type-1 hypervisor results.

## 3. Environment and Tools

| Component | Observed / specified details |
|---|---|
| Hypervisor under test | VMware Workstation |
| Hypervisor category | Type-2 |
| Guest operating system | Ubuntu 22.04.5 LTS |
| Kernel shown | Linux 6.8.0-138-generic |
| Architecture | x86-64 |
| CPU model shown | Intel(R) Core(TM) i7-14700 |
| CPU(s) reported by guest | 8 |
| Memory reported by guest | 7.7 GiB |
| Root filesystem shown | 20 GB |
| Benchmark utility | Sysbench 1.0.20 |

**Configuration note:** The lab manual recommends configuring the VMware VM with **2 vCPUs and 2 GB RAM**. The supplied screenshots instead report **8 CPUs** and approximately **7.7 GiB RAM** inside Ubuntu. Therefore, these screenshots document the run as actually captured; they do not prove that the VM used the manual's recommended 2-vCPU / 2-GB configuration. If the instructor requires an exact configuration match, change the VMware VM settings and repeat the measurements before submitting.

## 4. Commands Used

Run the following commands in the Ubuntu terminal.

### 4.1 Identify the operating system and VM

```bash
hostnamectl
```

Displays the hostname, operating system, kernel, architecture and virtualization information.

### 4.2 Inspect CPU information

```bash
lscpu
```

Displays CPU architecture, CPU count, model name, cores and virtualization-related information.

### 4.3 Inspect memory

```bash
free -h
```

Displays total, used, free and available RAM in a human-readable format.

### 4.4 Inspect disk space

```bash
df -h
```

Displays filesystem capacity, used space, available space and mount points.

### 4.5 Monitor live system activity

```bash
top
```

Displays running processes, CPU usage, memory usage and load average. Press `q` to exit.

### 4.6 Update package information

```bash
sudo apt update
```

Refreshes the package lists from the configured Ubuntu repositories.

### 4.7 Install Sysbench

```bash
sudo apt install sysbench -y
```

Installs the Sysbench benchmarking utility. The `-y` option automatically confirms the installation prompt.

### 4.8 Verify Sysbench installation

```bash
sysbench --version
```

The captured output reports:

```text
sysbench 1.0.20
```

### 4.9 Run the CPU benchmark

```bash
sysbench cpu --cpu-max-prime=20000 run
```

Runs the Sysbench CPU test using a prime-number limit of 20,000. The benchmark reports the event rate, execution time and latency statistics.

**Thread note:** The captured run reports `Number of threads: 1`, which is Sysbench's default. This is a single-thread benchmark, not an 8-thread benchmark.

## 5. Execution Screenshots

The screenshots below are the original supplied screenshots. They are kept unchanged and in a separate section.

### Screenshot 1 — CPU information (`lscpu`)

<img width="1316" height="696" alt="lscpu" src="https://github.com/user-attachments/assets/fffcac7f-0020-448e-9c9c-be5d68605fb4" />


### Screenshot 2 — Operating system and virtualization information (`hostnamectl`)

<img width="1316" height="696" alt="hostnamectl" src="https://github.com/user-attachments/assets/57e9127f-00ec-4988-91e7-ac9bf51a7cb0" />


### Screenshot 3 — Memory, disk and live process monitoring

<img width="1316" height="696" alt="free_h" src="https://github.com/user-attachments/assets/f0244ec5-c5bb-4e1d-b13c-105b57084a4f" />


### Screenshot 4 — Sysbench version verification

<img width="1316" height="696" alt="Sysbench_ver" src="https://github.com/user-attachments/assets/9fa9696b-4fa6-4767-affa-facc7d7201a7" />


### Screenshot 5 — Sysbench installation

<img width="1316" height="696" alt="Sysbench_install" src="https://github.com/user-attachments/assets/aae35f55-48e0-4da6-baf9-ea797f926ba8" />


### Screenshot 6 — CPU benchmark result

<img width="1316" height="696" alt="Sysbench_cpu" src="https://github.com/user-attachments/assets/ff93e0a9-69ee-454b-9713-f1ccf1fb94bc" />


## 6. Observed Results

The following values are read from the supplied CPU benchmark screenshot.

| Metric | Observed result |
|---|---:|
| Sysbench version | 1.0.20 |
| CPU test threads | 1 |
| Prime number limit | 20,000 |
| Total execution time | 10.0003 s |
| Total number of events | 17,588 |
| Events per second | 1,758.60 |
| Minimum latency | 0.55 ms |
| Average latency | 0.57 ms |
| Maximum latency | 1.11 ms |
| 95th percentile latency | 0.61 ms |

### Meaning of the results

- **Events per second:** Number of benchmark events completed per second. A higher value indicates higher throughput for this test.
- **Total execution time:** Time taken by the benchmark run.
- **Latency:** Time taken to complete an individual event. Lower latency generally indicates faster event processing.
- **Prime number limit:** The upper limit used by the CPU workload to generate prime-number calculations.

These values describe this particular VM run. A fair Type-1 versus Type-2 comparison requires the same guest OS, virtual CPU and RAM allocations, benchmark command, thread count and test conditions.

## 7. Observation and Comparison

| Parameter | Type-2 run documented here |
|---|---|
| Hypervisor | VMware Workstation |
| Hypervisor type | Type-2 |
| Guest OS | Ubuntu 22.04.5 LTS |
| CPU model shown | Intel Core i7-14700 |
| CPUs reported by guest | 8 |
| Memory reported by guest | 7.7 GiB |
| Root filesystem | 20 GB |
| Benchmark | Sysbench CPU |
| Events per second | 1,758.60 |
| Average latency | 0.57 ms |

The Type-1 comparison values should be entered after completing the Proxmox VE run. Do not compare results collected with different VM resource allocations as though the configurations were identical.

## 8. Important Notes

1. The screenshots document the VMware/Ubuntu terminal portion only; they do not show the Proxmox VE setup.
2. The manual's recommended VM configuration is 2 vCPUs and 2 GB RAM, but the captured guest reports 8 CPUs and 7.7 GiB RAM.
3. `sysbench cpu ... run` used one thread in the captured output. Keep the thread count consistent when comparing hypervisors.
4. CPU benchmark results can vary with host workload, VM settings, background processes, power management and virtualization overhead.
5. The CPU model reported inside a VM does not by itself identify the physical host's complete hardware configuration.

## 9. Conclusion

The VMware Workstation virtual machine was inspected using Ubuntu system commands, and Sysbench 1.0.20 was installed and used to perform a CPU benchmark. The captured run completed in **10.0003 seconds**, recorded **17,588 events**, achieved **1,758.60 events per second**, and reported an average latency of **0.57 ms**.

This provides the Type-2 benchmark observation for the experiment. A valid performance comparison with Proxmox VE should be made only after matching the virtual machine resource allocations and benchmark settings on both hypervisors.

---

**End of Type-2 Hypervisor Performance Analysis**
