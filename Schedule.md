# Project Schedule & Sprint Plan

* **GitHub Project Board:** [Embedded CAN-Bus Final Project Board](https://github.com/humphrey-de-conqueror/DriveCore/)
* **Estimated Total Effort:** ~39 hours (~13 hours per sprint across 3 sprints)

## Top-Level Sprint Schedule

| Sprint | Issue / Deliverable | Description | Assignee | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | [#1 Buildroot & QEMU Base](https://github.com/humphrey-de-conqueror/DriveCore/issues/1) | Setup `BR2_EXTERNAL` tree, custom defconfig, and QEMU boot script with port forwarding | @humphrey-de-conqueror | In Progress |
| **Sprint 1** | [#2 Kernel SocketCAN & vcan0](https://github.com/humphrey-de-conqueror/DriveCore/issues/2) | Enable `CONFIG_CAN_VCAN`, package `can-utils`, and auto-configure `vcan0` at boot (Blocked by #1) | @humphrey-de-conqueror | Not Started |
| **Sprint 1** | [#3 CAN Protocol & Skeleton Packages](https://github.com/humphrey-de-conqueror/DriveCore/issues/3) | Finalize CAN frame spec (`docs/can-protocol.md`) and cross-compile skeleton daemons (Blocked by #1) | @humphrey-de-conqueror | Not Started |
| **Sprint 2** | `ecu-sim` Daemon Implementation | Multi-threaded C/C++ virtual ECU broadcasting RPM/temp/speed frames and fault injection on `vcan0` | @humphrey-de-conqueror | Planned |
| **Sprint 2** | `diag-gateway` CAN Listener | SocketCAN receiver decoding frames, detecting DTC faults, and persisting fault logs to disk | @humphrey-de-conqueror | Planned |
| **Sprint 3** | `diag-gateway` TCP Server & Host CLI | Expose TCP diagnostic query/reset interface to host and build host-side CLI inspector | @humphrey-de-conqueror | Planned |
| **Sprint 3** | End-to-End Automated Test Suite | Automated host-to-QEMU integration tests verifying telemetry, fault injection, and recovery | @humphrey-de-conqueror | Planned |