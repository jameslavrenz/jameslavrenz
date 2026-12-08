# Embedded Systems & AI Inference

Senior embedded software engineer specializing in C/C++, DSP/AI acceleration, and performance optimization across microcontrollers, CPUs, GPUs, and FPGAs.

My open-source work focuses on computational kernels, architecture-specific optimization, multicore execution, and hardware-validated performance improvements.

## Open-Source Contributions

### NVIDIA — TensorRT-LLM

- [PR #23433](https://github.com/NVIDIA/TensorRT-LLM/pull/23433) — **10.43% lower aggregate NVFP4 GEMM kernel time** across 1,343 matrix shapes on Blackwell SM120. Expanded CUTLASS-based autotuning from three to seven tile configurations, preserving tactic compatibility with bit-exact validation on tested BF16, FP16, and FP32 configurations. *(Submitted)*

### Arm — CMSIS-NN

- [PR #280](https://github.com/ARM-software/CMSIS-NN/pull/280) — **Up to 3.0× faster batched INT8 fully connected operations** using Helium tiled GEMM on Cortex-M85. Eliminated weight-buffer overreads while preserving the public API and scratch-memory requirements. *(Submitted)*

### Espressif — ESP-NN, ESP-DL & ESP-DSP

- [ESP-NN #46](https://github.com/espressif/esp-nn/pull/46) — **Up to 40.7× faster on ESP32-P4 and 4.0× on ESP32-S3** for selected batched INT8 fully connected workloads. *(Merged; [v1.5.0](https://github.com/espressif/esp-nn/releases/tag/v1.5.0))*
- [ESP-NN #63](https://github.com/espressif/esp-nn/pull/63) and [#60](https://github.com/espressif/esp-nn/pull/60) — Weight-stationary SIMD kernels and scratch-free dual-core execution. *(Merged)*
- Additional submitted work: [batched dual-core FC](https://github.com/espressif/esp-nn/pull/70), [Attention acceleration](https://github.com/espressif/esp-dl/pull/346), [dual-core GEMM](https://github.com/espressif/esp-dl/pull/347), and DSP correctness and memory-safety fixes ([#127](https://github.com/espressif/esp-dsp/pull/127), [#128](https://github.com/espressif/esp-dsp/pull/128)).

### Zephyr RTOS

- [Issue #127882](https://github.com/zephyrproject-rtos/zephyr/issues/127882) — Proposed and prototyped an ESP-DSP backend for Zephyr's zDSP subsystem. *(RFC)*

## Selected Engineering Projects

| Project | Focus |
| --- | --- |
| [MemKit](https://github.com/NetKit-Labs/memkit) | Memory-efficient C/C++ containers and lock-free data structures |
| [NetKit](https://github.com/NetKit-Labs/netkit) | Portable embedded neural-network inference |
| [NPUKit](https://github.com/NetKit-Labs/npukit) | FPGA-based INT8 systolic-array accelerator |
| [KWSKit](https://github.com/NetKit-Labs/kwskit) | Zephyr RTOS, streaming audio, DSP and AI inference |
| [adxl345](https://github.com/NetKit-Labs/adxl345) / [uartcom](https://github.com/NetKit-Labs/uartcom) | Linux kernel drivers and bare-metal firmware |

## Technical Skills

C/C++ · Embedded Linux · RTOS · Zephyr · FreeRTOS/ESP-IDF · Bare-metal firmware · Device drivers · Multithreading & multicore programming · DSP · SIMD/Helium · Assembly · Quantized AI inference · GEMM · CUDA/CUTLASS · FPGA acceleration

---

[LinkedIn](https://www.linkedin.com/in/jameslavrenz/) · [NetKit Labs](https://github.com/NetKit-Labs)

