# Senior Embedded Software Engineer | C/C++ | Embedded Linux/RTOS | Performance Optimization & AI Inference

I develop **embedded C/C++ software** across embedded Linux, RTOS, and bare-metal systems, targeting Arm Cortex-M/A, ESP32, and RISC-V platforms. My background includes real-time and multithreaded software, device drivers, communication protocols, digital signal processing, memory-efficient design, hardware/software integration, and performance optimization.

My recent engineering work includes embedded AI inference runtimes, architecture-specific INT8 kernels, SIMD and assembly optimization, multicore execution, and FPGA-based acceleration. I contribute to semiconductor-vendor-maintained open-source libraries, emphasizing correctness, API compatibility, benchmark-driven optimization, and validation on physical hardware.

[Executive Summary: Embedded Software & AI Performance](./Open-Source Contributions Engineering Infographic.webp)

## Open-Source Contributions

### Espressif Systems — Independent Open-Source Contributor

Contributions to ESP-NN, ESP-DL, and embedded inference runtime development for ESP32-S3 and ESP32-P4.

#### Merged Contributions

- **[ESP-NN — PR #46](https://github.com/espressif/esp-nn/pull/46)** — Accelerated batched INT8 fully connected operations through optimized 1×1 convolution and multicore execution. Measured kernel-level speedups of up to **4.0× on ESP32-S3 and 40.7× on ESP32-P4** for representative workloads versus the prior implementations. Released in [ESP-NN v1.5.0](https://github.com/espressif/esp-nn/releases/tag/v1.5.0).
- **[ESP-NN — PR #63](https://github.com/espressif/esp-nn/pull/63)** — Implemented scratch-free, weight-stationary batched INT8 fully connected execution using RISC-V PIE acceleration, with benchmark-driven dispatch and fallback selection.
- **[ESP-NN — PR #60](https://github.com/espressif/esp-nn/pull/60)** — Extended existing INT8 fully connected APIs to support dual-core execution through output-channel partitioning without additional scratch memory or API changes. Demonstrated **14.1% lower end-to-end model latency** on ESP32-S3 using a compact pretrained Transformer.

#### Submitted Contributions & Engineering Research

- **[ESP-NN — PR #70](https://github.com/espressif/esp-nn/pull/70)** — Extended scratch-free dual-core fully connected execution to batched workloads on ESP32-S3 and ESP32-P4, using output-channel partitioning and weight-stationary execution where applicable.
- **[ESP-DL — PR #346](https://github.com/espressif/esp-dl/pull/346)** — Developed an ESP32-S3 hardware-accelerated INT8 Attention query–key path using Xtensa assembly and QACC accumulation. Measured **1.74× faster Attention operator execution** with identical tested outputs.
- **[ESP-DL — PR #347](https://github.com/espressif/esp-dl/pull/347)** — Developed benchmark-driven dual-core GEMM scheduling for INT8, INT16, and W8A16 workloads, achieving operator-level speedups of up to **1.36× for INT8 and 1.91× for W8A16**.
- **[ESP-NN — Issue #54](https://github.com/espressif/esp-nn/issues/54)** — Prototyped accelerated INT8 `BATCH_MATMUL` and experimental TensorFlow Lite Micro operator integration, enabling compact Transformer inference with up to **3.8× faster end-to-end execution** on embedded hardware.

## Selected Engineering Projects

### Embedded Software & Firmware

- **[MemKit](https://github.com/NetKit-Labs/memkit)** — Modern C++26/C23 container library featuring memory-efficient containers, lock-free queues, ring buffers, memory pools, and static, arena, heap, and virtual-memory backing for microcontrollers and embedded Linux.
- **[KWSKit](https://github.com/NetKit-Labs/kwskit)** — Multithreaded Zephyr RTOS firmware on Arm Cortex-M4F, integrating streaming audio, DSP, neural-network inference, and hardware performance measurement.
- **[adxl345](https://github.com/NetKit-Labs/adxl345)** — Linux kernel I²C accelerometer driver with interrupt-driven acquisition, C++ userspace library, automated tests, and hardware validation on Arm Cortex-A53.
- **[uartcom](https://github.com/NetKit-Labs/uartcom)** — Register-level STM32F446RE USART driver and bare-metal C++ firmware with interrupt-driven I/O, custom startup and clock configuration, and automated tests.

### Embedded AI Inference & Hardware Acceleration

- **[NetKit](https://github.com/NetKit-Labs/netkit)** — Portable C++ FP32/INT8 neural-network inference runtime for microcontrollers and embedded Linux, integrating CMSIS-NN, ESP-NN, and XNNPACK. Selected INT8 kernels achieve up to **10× faster execution** than TensorFlow Lite Micro reference implementations.
- **[NPUKit](https://github.com/NetKit-Labs/npukit)** — FPGA-based INT8 neural-network accelerator on Zynq-7020, featuring an 8×8 SystemVerilog systolic GEMM array, AXI DMA tiling, and hardware/software integration validated on physical hardware.

---

[NetKit Labs](https://github.com/NetKit-Labs) · [Personal Repositories](https://github.com/jameslavrenz?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/jameslavrenz/)
