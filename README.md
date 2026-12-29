<p align="center">
  <img src="./assets/workstation.gif" width="100%" />
</p>

<br>

<samp>
Computer Science student interested in firmware, computer architecture
and register-level programming.
<br><br>
Currently working on binary-level hardware behavior recovery and
regression testing. Exploring FreeRTOS, embedded Linux and OS internals.
</samp>

<br><br>

### <samp>selected works</samp>

---

**[Delta_OTA](https://github.com/DaivyaPatel/Delta_OTA)**

<samp>Fault-tolerant delta updates and self-healing boot system.</samp>

Streaming differential firmware updates for ESP32/ESP32-S3, reconstructing
compact `SDELTA` patches within a ≤16 KB RAM budget. Dual-sector flash
journaling, power-loss-safe resumption, automatic rollback and post-rollback
coredump symbolication.

<br>

**[ELF Binary Analyzer](https://github.com/DaivyaPatel/ELF-Binary-Analyzer)**

<samp>Static analysis of ELF32 and ELF64 executables.</samp>

Header and section parsing, symbol and relocation inspection, binary
hardening checks, entropy profiling and IOC extraction.

<br>

**[STM32F407 Timer](https://github.com/DaivyaPatel/STM32F407_Timer)**

<samp>Register-level PWM input capture.</samp>

TIM3 input capture for frequency and duty cycle measurement, accompanied
by a Windows-native timer simulation model and unit test suite.

<br>

**[STM32F407 USART2](https://github.com/DaivyaPatel/-USART2-buffered-transmit-driver)**

<samp>Buffered interrupt-driven serial transmission.</samp>

Ring-buffered USART2 transmission with a host-native CMake test harness.

<br>

**[AXIOM](https://github.com/DaivyaPatel/Axiom)**

<samp>Lock-free order matching engine.</samp>

Cache-line-aligned SPSC ring buffer, price-time priority matching and
8.2M+ orders/sec throughput. Includes a Lorenz/RK4 market simulator,
FIX 4.2 gateway and live WebSocket trade feed.
