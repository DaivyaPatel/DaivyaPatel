<div align="center">

$$
\Large \text{Daivya Patel}
$$

$\small \textit{Embedded Systems, Firmware \& Systems Programming}$

$\small \text{Mumbai, India}$

[daivyapatel220@gmail.com](mailto:daivyapatel220@gmail.com)

</div>

---

### I. Introduction

I'm Daivya, a Computer Science student focused on embedded systems,
firmware, and register-level programming.

I'm currently working on binary-level hardware behavior recovery and
regression testing, while exploring RTOS (FreeRTOS), embedded Linux,
and operating system internals.

**Languages:** C, C++, Python

---

### II. Selected Projects

**[1] [Delta_OTA](https://github.com/DaivyaPatel/Delta_OTA)**
— *Fault-Tolerant Delta OTA & Self-Healing Boot System*

Streaming differential firmware update and recovery architecture for
ESP32/ESP32-S3 that reconstructs compact `SDELTA` patches within a
≤16 KB RAM budget. Combines a dual-sector ping-pong flash journal for
power-loss-safe resumption, a custom 2nd-stage bootloader with 3-strike
automatic rollback, and post-rollback coredump extraction with
`addr2line` symbolication.

**[2] [ELF Binary Analyzer](https://github.com/DaivyaPatel/ELF-Binary-Analyzer)**

Analysis toolkit for 32-bit and 64-bit ELF executables, covering header
and section parsing, symbol and relocation inspection, binary hardening
checks (`checksec`), entropy profiling, and IOC extraction.

**[3] [STM32F407 Timer](https://github.com/DaivyaPatel/STM32F407_Timer)**
— *PWM Capture*

Register-level Embedded C firmware for STM32F407 TIM3 input capture to
measure PWM frequency and duty cycle, paired with a Windows-native timer
simulation model and unit test suite.

**[4] [STM32F407 USART2](https://github.com/DaivyaPatel/-USART2-buffered-transmit-driver)**
— *Buffered Interrupt-Driven TX Driver*

Embedded C serial driver for STM32F407 USART2 featuring ring-buffered,
interrupt-driven transmission and a host-native CMake test harness.

**[5] [AXIOM](https://github.com/DaivyaPatel/Axiom)**
— *Lock-Free Order Matching Engine*

Low-latency C++20 Central Limit Order Book built around a custom
cache-line-aligned, lock-free SPSC ring buffer (`std::atomic`, zero
mutexes) and price-time priority matching, benchmarked at 8.2M+
orders/sec (~122 ns/order). Includes a Lorenz/RK4 chaos-driven market
simulator, a FIX 4.2 protocol gateway, and a live WebSocket trade feed.
