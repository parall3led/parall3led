## robotics and embedded software, with a focus on connecting sensors, estimation software and reliable testing.

[Try the MAVLink demo](https://parall3led.github.io/mavlink-wasm-demo/) · [Explore Trajectory Lab](https://github.com/parall3led/mavlink-wasm-demo/tree/fix/wasm-replay-ci/trajectory-lab)

### Current projects

#### [Primordia Ecosystem](https://github.com/parall3led/primordia-ecosystem)
A 2D and 3D simulation comparing how agents survive on limited food through evolution or reinforcement learning.

#### [Trajectory Lab](https://github.com/parall3led/mavlink-wasm-demo/tree/fix/wasm-replay-ci/trajectory-lab)
A browser based workbench for exploring position error in visual inertial odometry and related robotics applications. It demonstrates how clock offsets, measurement noise, dropped samples, drift and alignment affect trajectory comparisons. It accepts CSV and TUM recordings and includes a small C++ and ROS 2 export adapter.

#### [MAVLink in the browser](https://github.com/parall3led/mavlink-wasm-demo)
A C++ MAVLink parser compiled to WebAssembly. The browser demo decodes recorded packets and plots the resulting path. The same parser is used on an [Arduino UNO Q](https://github.com/parall3led/mavlink-arduino-unoq). This project also documents a checksum mismatch found while comparing host and board behavior.

#### [OpenVINS and the RealSense D455](https://github.com/parall3led/openvins-d455-macos/tree/fix/ovss-viewer-ci)
Integration work connecting RealSense camera and IMU data to OpenVINS on Apple Silicon. Native macOS testing currently detects the camera but does not expose its motion sensor through the SDK build I tested. Linux camera bring-up and synchronized capture are in progress.
