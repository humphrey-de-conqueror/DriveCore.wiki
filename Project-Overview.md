# Project Overview: CAN-Bus Vehicle Telemetry & Diagnostics Simulator (DriveCore)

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
|  |  - S90ecu-sim         |            |  - S91diag-gateway     |  |
|  |  - 0x100 Telemetry    |            |  - CAN_RAW_FILTER      |  |
|  |  - 0x200 Fault Inject |            |  - DTC Persistent Log  |  |
|  +-----------+-----------+            |    (/var/log/          |  |
|              |                        |     drivecore-dtc.log) |  |
|              | PF_CAN (SOCK_RAW)      +----+--------------+----+  |
|              v                             ^              |       |
|  +-----------------------------------------+----+         |       |
|  |         Linux Kernel SocketCAN Subsystem     |         |       |
|  |         Virtual CAN (vcan0 via S45vcan)      |         |       |
|  +----------------------------------------------+         |       |
|                                                           |       |
|                                     TCP Port 9000 (Active)|       |
+-----------------------------------------------------------|-------+
| (Port Forward)
v
+-------+-------------+
|   Host Linux PC     |
|  - CLI Query Client |
|  - Automated Tests  |
+---------------------+
```


## 2. Target Build System
* **Buildroot** (using a custom `BR2_EXTERNAL` tree at `build/external/` with `qemu_aarch64_can_defconfig` to keep custom packages, kernel configuration fragments, and rootfs overlays separate from the upstream `build/buildroot` submodule).

## 3. Hardware Platform Selected
* **QEMU (`qemu-system-aarch64` / `qemu_aarch64_virt_defconfig`)** — Officially supported by Buildroot and launched via `run-qemu.sh` (with TCP port forwarding `9000->9000` and `10022->22`). Virtual CAN hardware is provided by the Linux kernel's `vcan` network driver.

## 4. Open Source Projects & External Packages
* **can-utils** ([https://github.com/linux-can/can-utils](https://github.com/linux-can/can-utils)): Standard Linux SocketCAN command-line utilities (`candump`, `cansend`, `cangen`) packaged via Buildroot for bus inspection and testing.
* **iproute2**: Packaged via Buildroot to create and bring up the `vcan0` virtual CAN interface at boot via `/etc/init.d/S45vcan`.

## 5. Previous Assignment Content Reused
* **None.** All application source code, Buildroot configurations, init scripts, and test suites are implemented from scratch for this project.

## 6. Previously Discussed Course Content Applied
* **Buildroot Customization:** Creating a `BR2_EXTERNAL` layer, custom Buildroot packages (`Config.in` and `.mk` files for `ecu-sim` and `diag-gateway`), and root filesystem overlays.
* **Linux Kernel Configuration:** Enabling required kernel options (`CONFIG_CAN`, `CONFIG_CAN_RAW`, `CONFIG_CAN_DEV`, `CONFIG_CAN_VCAN`) via Buildroot kernel configuration fragment (`linux-can.fragment`).
* **POSIX Systems Programming:** Multi-threaded C daemons using `pthreads`, mutexes for shared telemetry state, signal handling (`SIGTERM`/`SIGINT`) for graceful daemon shutdown, and `syslog` logging.
* **Linux Networking & IPC:** SysV init scripts (`S45vcan`, `S90ecu-sim`, `S91diag-gateway`) to launch services at boot, and BSD TCP sockets for the host-to-guest diagnostic interface.

## 7. New Content (Not Covered in Course)
* **Linux SocketCAN Subsystem (`PF_CAN`):** Using the Linux kernel's network-layer CAN protocol family (`<linux/can.h>`, `<linux/can/raw.h>`) to bind raw CAN sockets, construct `can_frame` structs, and apply kernel CAN ID acceptance filters (`CAN_RAW_FILTER`).
* **Virtual CAN Networking (`vcan`):** Configuring virtual CAN network interfaces via `iproute2` (`ip link add dev vcan0 type vcan`) during system initialization.
* **Automotive Telemetry Framing & DTC Encoding:** Designing a binary CAN frame protocol (`docs/can-protocol.md`: `0x100` telemetry and `0x200` DTC frames) and logging Diagnostic Trouble Codes to `/var/log/drivecore-dtc.log`.

## 8. Cross-Course Overlap
* **N/A** — This project is built exclusively for this course.

## 9. Source Code Organization
All project components are organized cleanly within this single repository:
* `build/buildroot/` — Upstream Buildroot submodule.
* `build/external/` — Custom `BR2_EXTERNAL` tree (`configs/qemu_aarch64_can_defconfig`, `board/drivecore/linux-can.fragment`, `board/drivecore/rootfs_overlay/`, `package/ecu-sim/`, `package/diag-gateway/`).
* `docs/can-protocol.md` — CAN frame layout (`0x100` telemetry, `0x200` DTC) and TCP port `9000` command specification.
* `run-qemu.sh` — QEMU `aarch64` boot script with host TCP port forwarding (`9000` and `10022`).
* `src/ecu-sim/` — Multi-threaded virtual ECU telemetry & fault-injection daemon (`S90ecu-sim`).
* `src/diag-gateway/` — Filtered SocketCAN listener & persistent DTC logger daemon (`S91diag-gateway`).
* `tests/test_drivecore.py` — Host-side automated integration test verifying TCP port 9000 diagnostics against QEMU.
* **Repository URL:** `https://github.com/humphrey-de-conqueror/DriveCore`

## 10. Team Members & Roles
* Solo project by **Humphrey** (`@humphrey-de-conqueror`) — Responsible for Buildroot system configuration, kernel SocketCAN setup, `ecu-sim` daemon, `diag-gateway` daemon, and automated testing.

## 11. Project Schedule
* [Schedule & Sprint Breakdown](https://github.com/humphrey-de-conqueror/DriveCore/wiki/Schedule)

## 12. Student Video Demos
* [Humphrey Final Project Video](https://github.com/humphrey-de-conqueror/DriveCore/wiki/DriveCore-Final-Project-Video)
