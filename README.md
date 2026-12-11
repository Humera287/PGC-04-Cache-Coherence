# Experiment 4: Cache Coherence (MSI, MESI, MOESI) and NUMA Memory Access Performance

**Course:** Parallel and GPU Computing (PGC)  
**Experiment:** 4  
**Platform used in the reference runs:** Ubuntu inside VMware Workstation

## 1. Objective

This experiment studies how cache-coherence protocols maintain consistency between the private caches of multiple processor cores and examines the performance effects of false sharing and NUMA memory placement.

The experiment focuses on:

- Simulating the **MSI, MESI and MOESI** cache-coherence protocols.
- Comparing adjacent and padded counters to demonstrate **false sharing**.
- Measuring memory-sweep performance with local and remote NUMA placement.
- Comparing execution time and correctness as the number of OpenMP threads changes.

The experiment handout uses a two-counter example: two threads increment separate counters. The counters are placed either on the same cache line (adjacent layout) or on separate cache lines (padded layout).

## 2. Background

### Cache coherence

Each processor core may have a private cache. When multiple cores cache the same memory line, a write by one core must be communicated to the other caches so that stale copies are not used. Cache coherence protocols coordinate these state changes.

![Cache coherence and snooping architecture](images/cache_coherence_snooping.png)

*Figure 1. Conceptual view of private caches coordinating through a snooping coherence interconnect.*

### Protocols covered

| Protocol | States | Main feature |
|---|---|---|
| MSI | Modified, Shared, Invalid | Basic write-invalidate protocol |
| MESI | Modified, Exclusive, Shared, Invalid | Exclusive state allows a clean private line to move to Modified without an extra bus transaction |
| MOESI | Modified, Owned, Exclusive, Shared, Invalid | Owned state allows a dirty line to be shared while its owner supplies the data |

The protocol simulator is a software model. It does not change the actual coherence protocol implemented by the host processor.

![Coherence simulator terminal screenshot](images/04_coherence_sim.png)

*Figure 7. Terminal output from the MSI, MESI and MOESI simulator.*

### False sharing

Coherence is maintained at cache-line granularity, not separately for each variable. If two threads update different variables that occupy the same cache line, the line can repeatedly move between their caches. This is called **false sharing**. Padding or aligning the counters so that they occupy separate cache lines can reduce this traffic.

![False sharing versus padded counters](images/false_sharing_diagram.png)

*Figure 2. Adjacent counters can share one cache line; padding places them on separate lines.*

### NUMA

In a Non-Uniform Memory Access (NUMA) system, memory is associated with NUMA nodes. Access to memory local to a thread's node can be faster than access to memory attached to another node. Linux tools such as `numactl` can control CPU and memory placement.

A virtual NUMA layout inside VMware does not necessarily reproduce the physical latency difference of a real multi-socket machine. If the host has one physical memory domain, local and remote virtual-node measurements may be similar.

![NUMA architecture](images/numa_architecture.png)

*Figure 3. NUMA nodes connect processors and their local memory through an interconnect.*

## 3. Repository contents

```text
PGC-04-Cache-Coherence-NUMA-main/
├── .gitignore
├── Makefile
├── README.md
├── Exp_4_Cache_Coherence_NUMA.pdf
├── images/
│   ├── 01_env_packages.png
│   ├── 02_gcc_openmp_verify.png
│   ├── 03_numa_topology.png
│   ├── 04_coherence_sim.png
│   ├── 05_false_sharing_numa_sweep.png
│   ├── 06_compare_numa.png
│   ├── cache_coherence_snooping.png
│   ├── false_sharing_diagram.png
│   └── numa_architecture.png
├── outputs/
│   ├── 01_system_and_environment.txt
│   ├── 02_coherence_sim_output.txt
│   ├── 03_false_sharing_output.txt
│   ├── 04_numa_sweep_output.txt
│   ├── 05_compare_numa_output.txt
│   ├── 06_numa_cross_node_output.txt
│   └── 07_cache_stride_cliff_output.txt
├── results/
│   ├── cache_stride_cliff.png
│   ├── false_sharing_execution_time.png
│   ├── numa_access_comparison.png
│   └── protocol_bus_transactions.png
├── scripts/
│   ├── benchmark_visualizer.py
│   ├── generate_diagrams.py
│   └── run_all.sh
└── src/
    ├── cache_stride_cliff.c
    ├── coherence_sim.c
    ├── coherence_sim.py
    ├── compare_numa.c
    ├── false_sharing.c
    ├── numa_cross_node_sharing.c
    └── numa_sweep.c
```

## 4. Software requirements

The experiment handout specifies:

- Ubuntu 22.04 LTS
- GCC and build tools (`build-essential`)
- OpenMP support provided by GCC
- `numactl` and `hwloc`
- Python 3
- VMware Workstation Pro (for the virtual-machine setup)

### Environment setup screenshots

The following screenshots document the package installation, compiler/OpenMP verification, and NUMA topology inspection included with this repository.

![Ubuntu package installation](images/01_env_packages.png)

*Figure 4. Installing the required Ubuntu packages.*

![GCC and OpenMP verification](images/02_gcc_openmp_verify.png)

*Figure 5. Verifying GCC and OpenMP support.*

![NUMA topology output](images/03_numa_topology.png)

*Figure 6. CPU and NUMA topology reported by the VM.*

Install the required packages:

```bash
sudo apt update
sudo apt install build-essential numactl hwloc python3 python3-pip -y
```

The graph-generation script additionally uses Matplotlib and NumPy:

```bash
python3 -m pip install matplotlib numpy
```

Check the compiler and OpenMP installation:

```bash
gcc --version
echo '#include <omp.h>' | gcc -E -fopenmp -xc - > /dev/null && echo "OpenMP OK"
```

Inspect the available CPU and NUMA topology:

```bash
lscpu | grep -E "Socket|Core|Thread|NUMA"
numactl --hardware
lscpu -e
```

Use the NUMA node and CPU numbers reported by your own system. Do not assume that every VM exposes two usable NUMA nodes.

## 5. Programs and execution

Run commands from the repository's root directory.

### Program 1 — MSI, MESI and MOESI simulator

**File:** `src/coherence_sim.py`

The simulator models two cores and records cache-state transitions and coherence events for adjacent and padded counter layouts.

Run:

```bash
python3 src/coherence_sim.py 1000
```

The argument is the number of iterations. The simulator reports state traces and event totals, including bus reads, read-for-ownership requests, upgrades, invalidations, write-backs and cache-to-cache transfers.

A native C simulator is also present as an additional implementation:

```text
src/coherence_sim.c
```

### Program 2 — False-sharing benchmark

**File:** `src/false_sharing.c`

Compile:

```bash
mkdir -p bin
gcc -O2 src/false_sharing.c -fopenmp -o bin/false_sharing
```

Run the adjacent and padded layouts:

```bash
OMP_NUM_THREADS=2 ./bin/false_sharing adjacent
OMP_NUM_THREADS=2 ./bin/false_sharing padded
```

The program reports the layout, thread count, final counter total and elapsed time. Both layouts should produce the expected total. The timing difference depends on the processor, VM configuration and system load.

![False-sharing and NUMA sweep terminal screenshot](images/05_false_sharing_numa_sweep.png)

*Figure 8. Supplied terminal capture showing false-sharing and NUMA sweep runs.*

### Program 3 — NUMA memory sweep

**File:** `src/numa_sweep.c`

Compile:

```bash
gcc -O2 src/numa_sweep.c -fopenmp -o bin/numa_sweep
```

Run with CPU and memory bound to node 0 (local placement):

```bash
OMP_NUM_THREADS=2 numactl --cpunodebind=0 --membind=0 ./bin/numa_sweep
```

Run threads on node 0 with memory bound to node 1 (remote placement):

```bash
OMP_NUM_THREADS=2 numactl --cpunodebind=0 --membind=1 ./bin/numa_sweep
```

These commands require the indicated NUMA nodes to exist and be available. If node 1 is not available, the remote-placement test cannot be performed on that system. Record this limitation rather than treating a different command as a remote test.

### Program 4 — Combined comparison benchmark

**File:** `src/compare_numa.c`

Compile and run:

```bash
gcc -O2 src/compare_numa.c -fopenmp -o bin/compare_numa
./bin/compare_numa
```

The program compares adjacent and padded counters using 1, 2 and 4 threads, checks the final count, and runs a memory sweep using 1 and 2 threads. Its output provides the comparison tables for execution time and correctness.

![Combined comparison benchmark screenshot](images/06_compare_numa.png)

*Figure 9. Supplied terminal capture of the combined comparison benchmark.*

### Additional programs included in this repository

The following are extensions beyond the core tasks described in the Experiment 4 handout:

- `src/cache_stride_cliff.c` — explores the effect of changing the spacing between counters.
- `src/numa_cross_node_sharing.c` — compares thread placement within and across NUMA nodes.
- `src/coherence_sim.c` — native C implementation of the coherence simulator.

These optional programs are included because they are part of the supplied repository. Their outputs should be treated as reference runs and verified on the machine where the experiment is repeated.

## 6. Build and run using the repository scripts

The repository includes a Makefile and a shell script. Inspect their targets and commands before running them, especially if your machine does not expose the same NUMA topology as the reference environment.

Typical Makefile commands:

```bash
make
make run
make visualize
make clean
```

The script can be run with:

```bash
chmod +x scripts/run_all.sh
./scripts/run_all.sh
```

If a target or command is not supported by your local configuration, run the individual program commands from Section 5 instead.

## 7. Reference output and observations

**Important:** The text files in `outputs/` and the screenshots in `images/` are the execution records supplied in this repository. Their timings are reference values from that environment, not guaranteed results for every machine. Run the programs on your own VM and replace or clearly identify the reference measurements before submitting your own experimental results.

### Protocol simulator

The Experiment 4 handout's sample output illustrates the following behavior for the two-counter trace:

- With adjacent counters, both cores contend for the same cache line, causing repeated coherence activity.
- With padded counters, the counters occupy separate lines, so the two cores do not invalidate each other's counter line.
- MESI can use the Exclusive state for a clean line held by one core.
- MOESI can use the Owned state to allow a dirty line to be shared without the same forced memory write-back behavior as MSI/MESI in the modeled scenario.

The handout's sample event totals for 1,000 iterations are:

| Layout | Protocol | Bus transactions | Invalidations | Write-backs | Cache-to-cache transfers |
|---|---:|---:|---:|---:|---:|
| Adjacent | MSI | 4000 | 1999 | 1999 | 0 |
| Adjacent | MESI | 3999 | 1999 | 1999 | 0 |
| Adjacent | MOESI | 3999 | 1999 | 0 | 1999 |
| Padded | MSI | 4 | 0 | 0 | 0 |
| Padded | MESI | 2 | 0 | 0 | 0 |
| Padded | MOESI | 2 | 0 | 0 | 0 |

These are simulator sample counts from the handout, not hardware performance-counter readings.

### False sharing

The expected correctness check is that adjacent and padded layouts both produce the required final count. Padding is expected to reduce cache-line ping-pong when multiple threads update counters that would otherwise share a line.

The actual speedup is machine-dependent. Use your own measured times when reporting a performance comparison.

### NUMA placement

Compare the local and remote memory-sweep timings only when both requested NUMA nodes are available and the binding commands complete successfully. On a single-socket host or a virtualized environment where virtual nodes share the same physical memory subsystem, the measured difference may be very small or inconsistent.

### Scalability

The combined benchmark compares 1, 2 and 4 threads for the counter workload. More threads do not guarantee a proportional speedup: scheduling overhead, cache-coherence traffic, memory bandwidth and the number of available virtual CPUs all affect the result.

## 8. Performance graphs

The `results/` directory contains four PNG graphs generated by `scripts/benchmark_visualizer.py`. They are embedded below so the results can be viewed directly on the GitHub README page.

### Graph 1 — Cache-coherence protocol events

![Protocol bus transactions graph](results/protocol_bus_transactions.png)

*Figure 10. Simulated bus transactions and coherence events for MSI, MESI and MOESI. These are simulator counts, not physical hardware-counter measurements.*

### Graph 2 — False-sharing execution time

![False-sharing execution time graph](results/false_sharing_execution_time.png)

*Figure 11. Adjacent versus padded counter execution-time comparison across thread counts.*

### Graph 3 — NUMA memory access comparison

![NUMA access comparison graph](results/numa_access_comparison.png)

*Figure 12. Reference memory-sweep timings for local and remote NUMA placement. Similar values can occur in a VM backed by one physical memory domain.*

### Graph 4 — Cache-line stride analysis

![Cache stride cliff graph](results/cache_stride_cliff.png)

*Figure 13. Optional stride benchmark illustrating the effect of separating counters across cache lines.*

The graphs are based on the benchmark values embedded in the supplied visualizer script. They are useful as illustrations of those reference runs; they should not be described as measurements from a new run unless regenerated using that run's data. The screenshot images in `images/` and the charts in `results/` are already present in this repository; no image files need to be added separately if you keep those folders unchanged.

Regenerate the graphs from the repository root:

```bash
python3 scripts/benchmark_visualizer.py
```

## 9. Running the experiment carefully

1. Record the VM's CPU allocation and memory allocation.
2. Check the NUMA topology with `numactl --hardware` and `lscpu -e`.
3. Compile each program using the commands above.
4. Run the simulator and record its protocol event totals.
5. Run adjacent and padded false-sharing cases with the same thread count.
6. Run the combined benchmark and record its correctness and timing tables.
7. Run local/remote NUMA tests only if the required nodes are available.
8. Repeat timing runs under similar system conditions and report the measurements actually observed.
9. Keep reference output separate from newly collected output.

For more reliable timing comparisons, close unnecessary applications, use the same thread count for paired tests, and repeat each configuration several times. Report the measurement method used.

## 10. Conclusion

The experiment demonstrates that cache coherence maintains consistent data across cores, while the MSI, MESI and MOESI protocols differ in their state transitions and coherence traffic. The two-counter example illustrates false sharing: independent variables can still cause cache-line invalidations when they occupy the same line. Padding separates the counters and can reduce this overhead.

The NUMA portion demonstrates how CPU affinity and memory placement can affect memory access. The size of the local-versus-remote difference depends on the actual hardware and virtualization setup. Therefore, topology information and measured results must be reported alongside the timing values.

---

**Reference:** `Exp_4_Cache_Coherence_NUMA.pdf` (Experiment 4 handout included in this repository).
