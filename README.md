### 01 &nbsp; / &nbsp; Overview

Computer Science student interested in firmware, computer architecture
and register-level programming.

| | |
| :--- | :--- |
| `RESEARCH` | Binary-level hardware behavior recovery and regression testing |
| `EXPLORING` | FreeRTOS, embedded Linux, OS internals |
| `LANGUAGES` | C, C++, Python |

<br>

### 02 &nbsp; / &nbsp; Engineering Projects

---

#### `01` &nbsp; [Delta_OTA](https://github.com/DaivyaPatel/Delta_OTA)

<sub>ESP32 / ESP32-S3 &nbsp; · &nbsp; BOOTLOADERS &nbsp; · &nbsp; FAULT TOLERANCE</sub>

Streaming differential firmware update and recovery architecture that
reconstructs compact `SDELTA` patches within a ≤16 KB RAM budget.
Combines a dual-sector ping-pong flash journal for power-loss-safe
resumption, a custom second-stage bootloader with three-strike automatic
rollback, and post-rollback coredump extraction with `addr2line`
symbolication.

---

#### `02` &nbsp; [ELF Binary Analyzer](https://github.com/DaivyaPatel/ELF-Binary-Analyzer)

<sub>ELF32 / ELF64 &nbsp; · &nbsp; STATIC ANALYSIS &nbsp; · &nbsp; BINARY INTERNALS</sub>

Analysis toolkit for 32-bit and 64-bit ELF executables, covering header
and section parsing, symbol and relocation inspection, binary hardening
checks (`checksec`), entropy profiling, and IOC extraction.

---

#### `03` &nbsp; [STM32F407 Timer](https://github.com/DaivyaPatel/STM32F407_Timer)

<sub>ARM CORTEX-M4 &nbsp; · &nbsp; TIM3 &nbsp; · &nbsp; PWM CAPTURE</sub>

Register-level Embedded C firmware for STM32F407 TIM3 input capture
to measure PWM frequency and duty cycle, paired with a Windows-native
timer simulation model and unit test suite.

---

#### `04` &nbsp; [STM32F407 USART2](https://github.com/DaivyaPatel/-USART2-buffered-transmit-driver)

<sub>ARM CORTEX-M4 &nbsp; · &nbsp; INTERRUPTS &nbsp; · &nbsp; SERIAL COMMUNICATION</sub>

Embedded C serial driver for STM32F407 USART2 featuring ring-buffered,
interrupt-driven transmission and a host-native CMake test harness.

---

#### `05` &nbsp; [AXIOM](https://github.com/DaivyaPatel/Axiom)

<sub>C++20 &nbsp; · &nbsp; LOCK-FREE CONCURRENCY &nbsp; · &nbsp; LOW LATENCY</sub>

Low-latency Central Limit Order Book built around a custom cache-line-aligned,
lock-free SPSC ring buffer (`std::atomic`, zero mutexes) and price-time
priority matching, benchmarked at 8.2M+ orders/sec (~122 ns/order).
Includes a Lorenz/RK4 chaos-driven market simulator, a FIX 4.2
protocol gateway, and a live WebSocket trade feed.
