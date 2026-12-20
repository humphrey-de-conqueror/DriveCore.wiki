# DriveCore Final Project Video

* **Project:** DriveCore (CAN-Bus Vehicle Telemetry & Diagnostics Simulator)
* **Presenter:** Humphrey (`@humphrey-de-conqueror`) — Solo Developer
* **Video Link (Public / Unlisted):** `<[Link to Video](https://drive.google.com/file/d/1fIVXqRp42o_yesDg7awP0r-OJFcvR1N6/view?usp=sharing)>`
* **Duration:** ~4:30 (under 5:00 limit)
* **Repository:** https://github.com/humphrey-de-conqueror/DriveCore

## Video Outline
1. **0:00–0:45 — Project Overview & Architecture**
   * Problem statement: simulating an automotive CAN bus and diagnostics gateway in embedded Linux on QEMU (`aarch64`).
   * Architecture: `vcan0` virtual CAN interface (`S45vcan`), `ecu-sim` (`S90ecu-sim`), `diag-gateway` (`S91diag-gateway`), persistent DTC log (`/var/log/drivecore-dtc.log`), and TCP port `9000` diagnostics server.
2. **0:45–1:45 — Buildroot `BR2_EXTERNAL` & SocketCAN Setup (Sprint 1)**
   * Keeping custom packages, `linux-can.fragment`, `qemu_aarch64_can_defconfig`, and rootfs overlays isolated from the upstream `build/buildroot` submodule.
   * Enabling `CONFIG_CAN`, `CONFIG_CAN_RAW`, `CONFIG_CAN_DEV`, and `CONFIG_CAN_VCAN`, plus `can-utils` and `iproute2`.
3. **1:45–2:45 — `ecu-sim` & `diag-gateway` Daemons (Sprint 2)**
   * `ecu-sim`: multi-threaded `pthreads` daemon sending `0x100` telemetry frames (500ms) and `0x200` DTC fault frames (~3s) over `PF_CAN`.
   * `diag-gateway`: filtered SocketCAN listener (`CAN_RAW_FILTER`) decoding big-endian payloads into mutex-protected state and persisting timestamped DTCs.
4. **2:45–4:00 — Live Demo & Automated Verification (Sprint 3)**
   * Booting QEMU with `./run-qemu.sh` (port forwarding `9000 -> 9000`).
   * Running `python3 tests/test_drivecore.py` from the host against live `ecu-sim` traffic to verify `STATUS`, `DTCS`, `CLEAR_DTCS`, and post-clear `NO_DTCS`.
5. **4:00–4:30 — Challenges Faced & Lessons Learned**
   * Summary of key technical hurdles and takeaways (listed below).

## Challenges Faced
* **Feature-test macro header visibility (`_POSIX_C_SOURCE` vs `_DEFAULT_SOURCE`):** Compiling `ecu-sim` and `diag-gateway` against the Buildroot cross-toolchain failed because `_POSIX_C_SOURCE 200809L` hid `struct ifreq` and `IFNAMSIZ` in `<net/if.h>`. Switching to `_DEFAULT_SOURCE` resolved the build cleanly.
* **Clean shutdown with blocking sockets:** Raw SocketCAN `read()` and TCP `accept()` block indefinitely by default, preventing `SIGTERM`/`SIGINT` handlers from exiting cleanly. Adding a 500ms `SO_RCVTIMEO` timeout on both sockets allowed the worker threads to check `g_running` and shut down gracefully without leaking descriptors.
* **Thread-safe shared state & DTC log access:** Because `diag-gateway` updates vehicle state and appends DTCs from the CAN receive loop while servicing `STATUS`, `DTCS`, and `CLEAR_DTCS` from the TCP thread, all reads, writes, and file operations had to be synchronized with a `pthread_mutex_t`.

## Lessons Learned
* **Isolate customizations with `BR2_EXTERNAL`:** Keeping the upstream Buildroot tree as a submodule and placing configs, kernel fragments, overlays, and packages in `build/external/` keeps Git history clean and makes incremental rebuilds fast (`diag-gateway-rebuild all`).
* **Design the wire protocol before coding:** Writing `docs/can-protocol.md` up front prevented endianness and byte-offset mismatches between `ecu-sim`, `diag-gateway`, and the host test script.
* **Test end-to-end against real traffic:** Driving the TCP port `9000` interface with `tests/test_drivecore.py` against live QEMU frames caught integration edge cases far more reliably than manual spot-checks alone.
