# Project Overview: CAN-Bus Vehicle Telemetry & Diagnostics Simulator

## 1. Project Goals and Motivation
Modern vehicles rely on distributed Electronic Control Units (ECUs) communicating over a Controller Area Network (CAN) bus to monitor engine health, speed, and safety faults. The goal of this project is to build a self-contained embedded Linux system running on QEMU that simulates an automotive ECU network, captures and decodes real-time CAN bus telemetry, logs Diagnostic Trouble Codes (DTCs), and exposes a remote TCP diagnostics interface to a host client.

### System Architecture Diagram
```
+-------------------------------------------------------------------+
|                     QEMU Virtual Machine (aarch64)                |
|                        (Custom Buildroot Linux)                   |
|                                                                   |
|  +-----------------------+            +------------------------+  |
|  |   ECU Simulator       |            |  Diagnostics Gateway   |  |
|  |   Daemon (ecu-sim)    |            |  Daemon (diag-gateway) |  |
|  |  - Engine RPM/Temp    |            |  - Frame Decoder       |  |
|  |  - Fault Injector     |            |  - DTC Persistent Log  |  |
|  +-----------+-----------+            +----+--------------+----+  |
|              |                             ^              |       |
|              | PF_CAN (SOCK_RAW)           |              |       |
|              v                             |              |       |
|  +-----------------------------------------+----+         |       |
|  |         Linux Kernel SocketCAN Subsystem     |         |       |
|  |              Virtual CAN (vcan0)             |         |       |
|  +----------------------------------------------+         |       |
|                                                           |       |
|                                               TCP Port 9000       |
+-----------------------------------------------------------|-------+
| (Port Forward)
v
+-------------+-------+
|   Host Linux PC     |
|  - CLI Query Client |
|  - Automated Tests  |
+---------------------+
```

## 2. Target Build System
* **Buildroot** (using a custom `BR2_EXTERNAL` tree structure to keep custom packages, kernel configuration fragments, and rootfs overlays separate from upstream Buildroot).

## 3. Hardware Platform Selected
* **QEMU (`qemu-system-aarch64` / `qemu_aarch64_virt_defconfig`)** — Officially supported by Buildroot. Virtual CAN hardware is provided by the Linux kernel's `vcan` network driver.

## 4. Open Source Projects & External Packages
* **can-utils** ([https://github.com/linux-can/can-utils](https://github.com/linux-can/can-utils)): Standard Linux SocketCAN command-line utilities (`candump`, `cansend`, `cangen`) packaged via Buildroot for bus inspection and automated integration testing.

## 5. Previous Assignment Content Reused
* **None.** All application source code, Buildroot configurations, init scripts, and test suites will be implemented from scratch for this project.

## 6. Previously Discussed Course Content Applied
* **Buildroot Customization:** Creating a `BR2_EXTERNAL` layer, custom Buildroot packages (`Config.in` and `.mk` files), and root filesystem overlays.
* **Linux Kernel Configuration:** Enabling required kernel modules (`CONFIG_CAN`, `CONFIG_CAN_RAW`, `CONFIG_CAN_VCAN`) via Buildroot kernel configuration fragments.
* **POSIX Systems Programming:** Multi-threaded C/C++ daemons using `pthreads`, mutexes for shared telemetry state, signal handling (`SIGTERM`/`SIGINT`) for graceful daemon shutdown, and `syslog` logging.
* **Linux Networking & IPC:** BSD TCP sockets for the host-to-guest diagnostic interface and SysV/systemd init scripts to launch services at boot.

## 7. New Content (Not Covered in Course)
* **Linux SocketCAN Subsystem (`PF_CAN`):** Using the Linux kernel's network-layer CAN protocol family (`<linux/can.h>`, `<linux/can/raw.h>`) to bind raw CAN sockets, construct `can_frame` structs, and apply hardware/kernel CAN ID acceptance filters.
* **Virtual CAN Networking (`vcan`):** Configuring virtual CAN network interfaces via `iproute2` (`ip link add dev vcan0 type vcan`) during system initialization.
* **Automotive Telemetry Framing & DTC Encoding:** Designing a binary CAN frame protocol (arbitration IDs, scaled physical sensor payloads, and fault bitmasks) and implementing an OBD-style Diagnostic Trouble Code (DTC) state machine.

## 8. Cross-Course Overlap
* **N/A** — This project is built exclusively for this course.

## 9. Source Code Organization
All project components will be organized cleanly within this single repository:
* `build/` — Buildroot submodule/scripts and `BR2_EXTERNAL` tree (`configs/`, `board/`, `package/`).
* `src/ecu-sim/` — Source code and Makefile for the virtual ECU telemetry & fault-injection daemon.
* `src/diag-gateway/` — Source code and Makefile for the CAN-to-TCP diagnostics gateway daemon.
* `tests/` — Host-side automated verification scripts testing CAN frame generation, fault logging, and TCP queries against QEMU.
* **Repository URL:** `https://github.com/<YOUR-USERNAME>/<YOUR-REPO-NAME>`

## 10. Team Members & Roles
* Solo project by `<YOUR-NAME>` — Responsible for Buildroot system configuration, kernel SocketCAN setup, ECU simulator daemon, diagnostics gateway daemon, and automated testing.

## 11. Project Schedule
* [Schedule & Sprint Breakdown](https://github.com/humphrey-de-conqueror/DriveCore/wiki/Schedule)