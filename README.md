# Daivya Patel

`C` &nbsp; `C++` &nbsp; `Python` &nbsp; `Linux` &nbsp; `ARM` &nbsp; `Embedded Systems`

Computer Science student working on embedded systems, firmware, and
register-level programming.

Currently working on binary-level hardware behavior recovery and regression
testing. Exploring FreeRTOS, embedded Linux, and OS internals.

Mumbai, India &nbsp; / &nbsp; [Email](mailto:daivyapatel220@gmail.com) &nbsp; / &nbsp; [GitHub](https://github.com/DaivyaPatel)

<br>

### Selected projects

#### [Delta_OTA](https://github.com/DaivyaPatel/Delta_OTA) &nbsp; `C` `ESP32`

Fault-tolerant differential firmware updates for ESP32/ESP32-S3.
Reconstructs compact `SDELTA` patches within a ≤16 KB RAM budget.
Includes a dual-sector flash journal for power-loss recovery, a custom
second-stage bootloader with automatic rollback, and post-rollback
coredump symbolication using `addr2line`.

#### [ELF Binary Analyzer](https://github.com/DaivyaPatel/ELF-Binary-Analyzer) &nbsp; `ELF` `Linux`

Analysis toolkit for 32-bit and 64-bit ELF executables. Covers header
and section parsing, symbol and relocation inspection, binary hardening
checks, entropy profiling, and IOC extraction.

#### [STM32F407 Timer](https://github.com/DaivyaPatel/STM32F407_Timer) &nbsp; `C` `ARM`

Register-level TIM3 input capture for PWM frequency and duty cycle
measurement. Includes a Windows-native timer simulation model and
unit test suite.

#### [STM32F407 USART2](https://github.com/DaivyaPatel/-USART2-buffered-transmit-driver) &nbsp; `C` `ARM`

Interrupt-driven serial transmission using a ring buffer, with a
host-native CMake test harness.

#### [AXIOM](https://github.com/DaivyaPatel/Axiom) &nbsp; `C++20` `Concurrency`

Low-latency central limit order book built around a cache-line-aligned,
lock-free SPSC ring buffer. Price-time priority matching benchmarked
at 8.2M+ orders/sec (~122 ns/order). Includes a Lorenz/RK4 market
simulator, FIX 4.2 gateway, and live WebSocket trade feed.
