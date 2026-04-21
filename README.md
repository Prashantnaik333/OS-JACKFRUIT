# Jackfruit: Multi-Container Supervised Runtime

## 1. Team Information

* **Name:** PRASHANT DEVENDRA NAIK  **SRN:** PES1UG24AM199
* **Name:** PRADYUN  P URS  **SRN:** PES1UG24AM195

---

## 2. Comprehensive Setup & Execution

### 2.1 Environment Preparation (Ubuntu 24.04)

```bash
sudo apt update && sudo apt install -y build-essential linux-headers-$(uname -r)
```

### 2.2 Root Filesystem Setup

```bash
mkdir -p rootfs-base rootfs-alpha rootfs-beta
wget https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz
tar -xzf alpine-minirootfs-*.tar.gz -C rootfs-base
cp -a ./rootfs-base/. ./rootfs-alpha/
cp -a ./rootfs-base/. ./rootfs-beta/
cp memory_hog cpu_hog io_pulse ./rootfs-alpha/
cp memory_hog cpu_hog io_pulse ./rootfs-beta/
```

### 2.3 Build and Load

```bash
# Compile workloads as static binaries
gcc -static -O2 -o cpu_hog cpu_hog.c
gcc -static -O2 -o memory_hog memory_hog.c
gcc -static -O2 -o io_pulse io_pulse.c

# Build everything
make clean && make

# Load the kernel monitor module
sudo insmod monitor.ko

# Verify device node exists
ls -l /dev/container_monitor

# Create log directory
mkdir -p /tmp/jackfruit_logs
```

### 2.4 Run the Supervisor and Containers

```bash
# Terminal 1 — start supervisor
sudo ./engine supervisor /home/prashant/Downloads/jackfruit/rootfs-alpha

# Terminal 2 — start containers
sudo ./engine start alpha /home/prashant/Downloads/jackfruit/rootfs-alpha /memory_hog 30 --soft 50 --hard 100
sudo ./engine start beta  /home/prashant/Downloads/jackfruit/rootfs-beta  /cpu_hog 30

# Check status
sudo ./engine ps
sudo ./engine logs alpha

# Stop containers
sudo ./engine stop alpha
sudo ./engine stop beta

# Unload module
sudo rmmod monitor
dmesg | tail
```

---

## 3. Demo Evidence & Screenshots

### Environment Preparation
Rootfs-alpha populated with statically compiled test binaries (cpu_hog, io_pulse, memory_hog). Monitor module loaded and confirmed via `lsmod`.

![env_prep](screenshot\env_prep.png)

---


### Pre-flight Environment Check
Ubuntu 24.04 detected, kernel headers found, monitor module loaded, /dev/container_monitor exists. Preflight passed.

![env_check](screenshot/env_check.png)

---

### Supervisor Initialization
Supervisor daemon started, bound to UNIX domain socket at `/tmp/jackfruit.sock`, log directory at `/tmp/jackfruit_logs`.

![supervisor_init](screenshot/supe_int.png)

---

### Container Start Execution
CLI client communicates with supervisor via UNIX socket to launch container 'alpha' with memory_hog workload, soft limit 50MB, hard limit 100MB.

![container_start](screenshot/alpha.png)

---

### Host-Side Process Tracking (ps)
Supervisor `ps` command shows alpha running with PID 9163, state=running, soft=50MB, hard=100MB.

![ps_output](screenshot/ps_row.png)

---

### Supervisor Connection
Connection established between host and Supervisor

![supervisor_lifecycle](screenshot/connection.png)

---

### System Jail & Chroot Verification
Container 'alpharun' launched with `/bin/sh -c "ls -F /"` showing only the Alpine filesystem — container is fully isolated from the host Ubuntu filesystem.

![sys_jail](screenshot/jail.png)

---

### Kernel Hard Limit Enforcement
`dmesg` shows the kernel module registering pid 9283 (memtest2), issuing a SOFT LIMIT warning at ~30MB RSS, then delivering SIGKILL when RSS exceeded the 50MB hard limit.

![hard_limit](screenshot/limit.png)

---

### Multi-Container Concurrency (ps)
Multiple containers tracked simultaneously — alpha (running), alpharun (exited 127), memtest (killed), memtest2 (killed by hard limit), beta (exited). State correctly reflects kernel-enforced kills vs normal exits.

![multi_container](screenshot/concurrency.png)

---

### Supervisor Multi-Tenancy Logs
Supervisor managing multiple container PIDs concurrently — alpha, alpharun, memtest, memtest2, beta, beta1, beta2 all tracked with individual log files.

![supervisor_logs](screenshot/logs.png)



---

## 4. Engineering Analysis

### 4.1 Isolation Logic

The runtime uses `unshare(CLONE_NEWPID | CLONE_NEWUTS | CLONE_NEWNS)` in the child after fork to enter three Linux namespaces:

* **UTS Namespace:** `sethostname()` sets a per-container hostname without affecting the host.
* **Mount Namespace:** `chroot()` into the Alpine rootfs restricts the filesystem view. `/proc` is mounted fresh inside so process enumeration is scoped to the container's PID namespace.
* **PID Namespace:** The container's first process gets PID 1 inside the namespace. The host kernel still assigns real host PIDs, but the container cannot see host processes.

What the host still shares: the network stack, the same kernel, and the same physical memory — full isolation requires additional namespaces (network, IPC, user).

### 4.2 IPC and Logging

* **Control Plane:** UNIX Domain Sockets (`AF_UNIX`) for CLI to Supervisor communication. Bidirectional and connection-oriented — superior to FIFOs for request/response cycles.
* **Data Plane:** Each container's stdout/stderr is captured via a `pipe()`. A producer thread reads from the pipe into a bounded ring buffer (64KB). A consumer thread drains the ring buffer to a per-container log file on disk.
* **Synchronization:** `pthread_mutex_t` protects ring buffer fields. `pthread_cond_t not_empty` and `not_full` implement efficient blocking for the producer-consumer pattern without busy-waiting.

Race condition without locks: both producer and consumer threads access `head`, `tail`, and `count` concurrently. A context switch mid-update causes lost data, double-writes, or buffer corruption.

### 4.3 Kernel Module Monitoring

The monitor tracks **Resident Set Size (RSS)** — physical memory pages currently in RAM.

* **Mechanism:** A kernel thread polls every 500ms using `get_mm_rss()` directly — faster and more reliable than user-space `/proc` polling.
* **Locking:** A `mutex` protects the tracked process linked list. Chosen over spinlock because the ioctl path may sleep during memory allocation (`kmalloc`).
* **Soft limit:** Logs a `printk` warning once when RSS first exceeds the threshold.
* **Hard limit:** Sends `SIGKILL` via `send_sig()` and removes the entry from the list.
* **Stale entry cleanup:** If a PID no longer exists, the entry is removed automatically on next poll cycle.

### 4.4 Memory Management

RSS measures physical pages currently in RAM. It does not count swapped-out pages or uninitialized malloc'd memory. `memory_hog` uses `memset()` to touch every allocated page so RSS actually grows — without this, `malloc` alone would not increase RSS.

Soft and hard limits serve different purposes: soft is a warning allowing operators to react; hard is enforcement ensuring system protection. Enforcement belongs in kernel space because user-space polling has scheduling delays — a process can spike and exhaust memory before a user-space daemon wakes up.

### 4.5 Scheduling Behavior

Two `cpu_hog` containers run concurrently. The container with `nice -n 19` gets significantly less CPU time than the default-nice container, consistent with CFS weight-based scheduling (weight ratio ~68:1). I/O-bound containers (`io_pulse`) voluntarily yield via `usleep()`, receiving fast wakeups from the scheduler's sleeper bonus without starving CPU-bound containers.

---

## 5. Design Tradeoffs

| Subsystem | Choice | Tradeoff | Justification |
|-----------|--------|----------|---------------|
| Isolation | `unshare()` post-fork | Child briefly shares parent namespaces before unshare | Simpler than `clone()` with flags; equivalent outcome |
| Logging | Pipe + ring buffer + threads | More complex than direct write | Decouples container speed from disk I/O; demonstrates bounded-buffer |
| CLI to Supervisor | UNIX socket | More setup than FIFO | Bidirectional, connection-oriented, clean request/response |
| Memory monitoring | Kernel module, 500ms poll | Brief overshoot possible | Faster than `/proc` polling; demonstrates LKM patterns |
| Static binaries | `-static` flag | Larger binary size | Runs inside Alpine without host shared libraries |

---

## 6. Scheduler Experiment Results

### Experiment 1: Two CPU-bound containers, different priorities

| Container | Nice | Observed |
|-----------|------|----------|
| cpu_normal | 0   | Completes more iterations, higher CPU% |
| cpu_low    | 19  | Fewer iterations in same wall time |

CFS weight ratio is approximately 68:1 (weight 1024 vs weight 15), consistent with observed results.

### Experiment 2: CPU-bound vs I/O-bound

| Container | Type | Behavior |
|-----------|------|----------|
| cpu_hog | CPU-bound | Saturates core, long time slices |
| io_pulse | I/O-bound | Short bursts, fast wakeup after each sleep |

I/O-bound container shows lower latency per iteration due to CFS sleeper bonus — processes that voluntarily sleep are scheduled sooner when they wake up.
  