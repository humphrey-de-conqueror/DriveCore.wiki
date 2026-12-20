# Project Schedule & Sprint Plan

* **GitHub Project Board:** [Embedded CAN-Bus Final Project Board](https://github.com/humphrey-de-conqueror/DriveCore/)
* **Estimated Total Effort:** ~39 hours (~13 hours per sprint across 3 sprints)

## Top-Level Sprint Schedule
| Sprint | Issue / Deliverable | Description | Assignee | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | [#1 Buildroot & QEMU Base](https://github.com/humphrey-de-conqueror/DriveCore/issues/1) | Setup `BR2_EXTERNAL` tree, custom defconfig, Buildroot submodule, and `run-qemu.sh` with port forwarding | @humphrey-de-conqueror | **Closed / Done** (`602b2b2`) |
| **Sprint 1** | [#2 Kernel SocketCAN & vcan0](https://github.com/humphrey-de-conqueror/DriveCore/issues/2) | Enable `CONFIG_CAN_VCAN`, package `can-utils` & `iproute2`, auto-configure `vcan0` via `S45vcan` | @humphrey-de-conqueror | **Closed / Done** (`602b2b2`) |
| **Sprint 1** | [#3 CAN Protocol & Skeleton Packages](https://github.com/humphrey-de-conqueror/DriveCore/issues/3) | Finalize `docs/can-protocol.md` and cross-compile skeleton `ecu-sim` & `diag-gateway` packages | @humphrey-de-conqueror | **Closed / Done** (`602b2b2`) |
| **Sprint 2** | [#4 `ecu-sim` Daemon Implementation](https://github.com/humphrey-de-conqueror/DriveCore/issues/4) | Multi-threaded virtual ECU broadcasting `0x100` telemetry and `0x200` DTC frames on `vcan0` | @humphrey-de-conqueror | **Closed / Done** (`764c865`) |
| **Sprint 2** | [#5 `diag-gateway` CAN Listener & Logger](https://github.com/humphrey-de-conqueror/DriveCore/issues/5) | SocketCAN receiver decoding frames, filtering IDs, and persisting DTC logs to `/var/log/drivecore-dtc.log` | @humphrey-de-conqueror | **Closed / Done** (`764c865`) |
| **Sprint 3** | [#6 `diag-gateway` TCP Server & Host CLI](https://github.com/humphrey-de-conqueror/DriveCore/issues/6) | Expose TCP port `9000` diagnostic query/reset interface (`STATUS`, `DTCS`, `CLEAR_DTCS`) to host | @humphrey-de-conqueror | **Closed / Done** (`<COMMIT_HASH>`) |
| **Sprint 3** | [#7 End-to-End Test Suite & Final Docs](https://github.com/humphrey-de-conqueror/DriveCore/issues/7) | Automated host-to-QEMU integration tests verifying telemetry, fault injection, and recovery | @humphrey-de-conqueror | **Closed / Done** (`<COMMIT_HASH>`) |


