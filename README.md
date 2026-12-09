A small-UAS GPS-denied navigation prototype, torn down and open-sourced in two
pillars: the autopilot-link firmware, and the visual-inertial estimator. Both
hand-written C++, both run on unusual hardware that nobody else bothers with.

## 🚀 [Live browser demo →](https://parall3led.github.io/mavlink-wasm-demo/)

The same MAVLink parser that runs on the STM32, compiled to WebAssembly from
`include/mavlink_v2.hpp` and streaming into a live visualizer in your browser.
Byte-for-byte identical logic: embedded firmware ↔ unit tests ↔ web demo.

## Pillars

- **[mavlink-arduino-unoq](https://github.com/parall3led/mavlink-arduino-unoq)** — MAVLink v2 ping-pong firmware on Arduino UNO Q (STM32U585 + Zephyr RTOS), with a TCP host and Python emulator. Hand-rolled protocol (no MAVLink C library), X.25 CRC, BMI088 IMU driver, LED-matrix UI, full unit tests on the shared header. **Running in your browser via the WASM demo above.**
- **[openvins-d455-macos](https://github.com/parall3led/openvins-d455-macos)** — [OpenVINS](https://github.com/rpng/open_vins) (MSCKF VIO) live on an Intel RealSense D455 from an Apple Silicon Mac. Custom C++ OVSS producer that opens the D455 per-sensor (keeps IMU at native 200 Hz while video streams independently), Dockerized ROS-free runtime, idempotent patch-apply script, and the config tweaks that made static initialization behave.
