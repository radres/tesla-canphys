# Roadwatch — a deterministic CAN capture and replay appliance

**Status:** architecture proposal, revision 0.2

Roadwatch is an open PCIe device for timestamped CAN/CAN-FD capture and
deterministic replay. It has two interchangeable implementations:

1. a QEMU device for virtual vehicle networks and automated testing;
2. an FPGA PCIe card using exactly the same register and DMA ABI.

One possible application is long-term vehicle measurement for maintenance
research. The hardware and Linux driver are deliberately generic:
they are useful for vehicles, industrial CAN systems, robots and ECU test rigs.

## Why this device should exist

Linux already has excellent CAN controllers and SocketCAN. Roadwatch does not
try to replace them. It handles a narrower problem that ordinary controllers do
poorly: repeatable experiments across physical and virtual CAN networks.

- Timestamp received frames against a device clock, without scheduler jitter.
- Capture sustained bursts into a DMA ring without losing ordering.
- Replay a recorded trace at its original timing, including long gaps.
- Mark an external event (brake thermocouple trigger, power measurement, camera
  sync) in the same clock domain as the CAN frames.
- Run the same unmodified Linux driver in QEMU and on a physical FPGA card.

That gives kernel and QEMU maintainers a concrete use case: hardware-in-the-loop
and VM-based CI can use the same capture files, timing semantics and userspace.

## Non-goals

- It is not a Tesla-specific kernel driver.
- It does not decode proprietary CAN signals in the kernel.
- It is not an OBD scanner and does not bypass vehicle security.
- It is not another general-purpose CAN controller. Normal traffic continues to
  use SocketCAN; Roadwatch is a measurement/replay instrument.

## System

```text
             physical implementation                 virtual implementation

 CAN/CAN-FD ─ transceiver ─ FPGA ─ PCIe          QEMU CAN backend ─ device model
                              │                              │
                              └────── stable PCI ABI ────────┘
                                             │
                                      Linux roadwatch driver
                                      ├─ capture character dev
                                      ├─ replay character dev
                                      └─ PTP hardware clock
                                             │
                                      libroadwatch / canphys
```

The physical card starts with two isolated CAN-FD channels. A permanent
hardware strap places each transceiver in silent/listen-only mode for safe car
data collection. A separately keyed lab mode permits replay on an isolated test
bus; software alone cannot enable transmission on a vehicle-connected board.

## PCI identity

Identity is intentionally split:

- **QEMU model:** request an unused `1b36:00xx` ID from the QEMU PCI-ID
  maintainer when the QEMU patch is ready for review. `0e51` is only a local
  experimental value and must not be shipped or submitted.
- **Physical FPGA card:** use a legitimate ID belonging to the chosen FPGA/PCIe
  board vendor, with their permission, or obtain an allocated vendor identity.
  A QEMU/Red Hat ID must never be programmed into physical hardware.

The Linux driver matches both IDs but verifies the same ABI magic, major version
and capability table before enabling DMA.

## PCI ABI version 1

BAR0 is a 64 KiB little-endian control region. BAR2 is an optional 64-bit
prefetchable aperture for implementation-specific debug memory. All reserved
bits must read as zero and be ignored on write.

### Identification and capabilities

| Offset | Register | Meaning |
|---:|---|---|
| `0x0000` | `MAGIC` | `0x52574430` (`RWD0`) |
| `0x0004` | `ABI_VERSION` | major in bits 31:16, minor in 15:0 |
| `0x0008` | `CAPS` | channel count, CAN-FD, replay, PHC, trigger inputs |
| `0x000c` | `STATUS` | ready, fatal error, capture/replay active |
| `0x0010` | `CONTROL` | reset, capture enable, replay enable |
| `0x0014` | `ERROR_CODE` | first fatal device error |

### Device clock

The device exposes a monotonic 64-bit nanosecond counter and PTP adjustment
registers. Reads use a latch register so 32-bit guests get an atomic value.
Every captured frame and external trigger receives a timestamp from this clock.

### DMA queues

There are separate capture and replay descriptor rings. Each ring is a
power-of-two array in coherent guest memory, described by base address, size,
producer index and consumer index registers. Descriptors never contain linked
pointers; this makes validation and migration tractable.

A capture record is fixed-size and contains:

```c
struct roadwatch_record {
        __le64 timestamp_ns;
        __le32 can_id;       /* Linux CAN_EFF/RTR/ERR flag layout */
        __u8   channel;
        __u8   flags;        /* FD, BRS, ESI, external-trigger */
        __u8   len;          /* 0..64 */
        __u8   reserved;
        __u8   data[64];
};
```

Replay records use the same format. `timestamp_ns` is the requested transmit
time. Late records are reported rather than silently retimed.

### Interrupts

MSI-X has four vectors: capture completion, replay completion, trigger event and
error. MSI and INTx are fallbacks. Each source has status, mask and acknowledge
registers. Interrupt moderation is expressed as record count plus maximum
latency, never as an implementation-dependent timer tick.

### Safety and robustness

- DMA addresses and lengths are checked before use in QEMU and FPGA firmware.
- Replay starts disabled after every reset and migration.
- A physical listen-only strap is exposed read-only in `STATUS`.
- ABI major versions are incompatible; minor versions only add capabilities.
- QEMU migration state includes the clock offset, queue indices and pending
  records. The QEMU patch must include migration and fuzz/qtest coverage.

## Linux interface

The first driver lives under `drivers/misc/roadwatch/`, not `drivers/net/can/`,
because Roadwatch is a trace appliance rather than a CAN network controller.
It provides:

- `/dev/roadwatchN-capture`: `read`, `poll` and `mmap` access to capture rings;
- `/dev/roadwatchN-replay`: timed trace submission, privileged and disabled when
  the hardware listen-only strap is asserted;
- `/dev/ptpN`: standard PTP hardware-clock operations;
- sysfs counters for dropped frames, late replay, DMA and bus errors.

UAPI is kept small: fixed records plus ioctls for capabilities, start/stop and
ring sizing. Tesla DBC decoding and maintenance physics stay in userspace.

Before writing the driver, this interface will be discussed with Linux CAN,
PTP and misc maintainers. If review concludes that an existing subsystem fits
better, the ABI remains stable while the kernel-facing API changes.

## QEMU implementation

`-device roadwatch-pci,canbus0=canbus0,canbus1=canbus1` connects the appliance to
QEMU CAN backends. QMP commands inject external trigger edges and report queue
statistics. Trace replay is driven through the guest driver, not a QEMU-only
shortcut, so CI exercises the complete ABI.

The QEMU submission is useful independently of the Tesla work:

- deterministic virtual ECU integration tests;
- reproducing timing-sensitive CAN failures;
- CI for the Linux driver without physical hardware;
- migration tests while capture is active.

An ID request is part of review, not a prerequisite. QEMU documents that Red
Hat donates `1b36` IDs for QEMU-specific devices and directs contributors to
the PCI-ID maintainer for assignment.

## Physical implementation

Revision A is an FPGA development-card proof, followed by an open board:

- PCIe Gen2 x1 endpoint;
- two CAN-FD controllers and isolated automotive transceivers;
- oscillator suitable for hardware timestamps;
- two isolated trigger inputs;
- signed gateware image and read-only build identifier;
- schematic, gateware and manufacturing files published in this repository.

The FPGA implements the exact QEMU ABI. Conformance tests run against both and
compare capture ordering, timestamps, interrupt behavior, resets and malformed
descriptors.

## Tesla maintenance application

`canphys` is a separate userspace consumer. In passive mode it records the
owner's own vehicle traffic and estimates trends such as:

- temperature/SOC-normalized pack resistance from load transients;
- energy delivered between stable state-of-charge endpoints;
- temperature-corrected tire-pressure leakage;
- friction-brake use relative to regenerative braking;
- cooling-system thermal response under comparable loads.

Signal mappings are versioned data files, not kernel code. Raw captures are
private by default because vehicle traces can contain identifying information.
No active diagnostic requests are part of version 1.

## Upstream plan and gates

This is the order; skipping gates would weaken all later submissions.

1. **RFC specification:** post the problem and proposed ABI to QEMU, Linux CAN,
   PTP and relevant kernel-driver lists. Ask whether the device and interfaces
   solve a real enough problem before producing a large patch.
2. **QEMU prototype:** implement with an experimental local ID, qtests, fuzzing,
   migration tests and documentation. Do not claim an official ID yet.
3. **FPGA proof:** demonstrate capture from a real CAN-FD bus using identical
   conformance tests. Publish reproducible gateware and hardware evidence.
4. **QEMU submission:** request the official `1b36:00xx` allocation during
   review. Acceptance—not payment—is the hard part.
5. **Linux RFC driver:** submit only once hardware exists and at least one other
   person can reproduce it. Include userspace tests and QEMU CI instructions.
6. **Production board:** resolve the physical PCI identity before distributing
   hardware.

Success is not “getting an ID.” Success is maintainers agreeing the ABI is worth
supporting and one driver operating both a reviewed emulator and real hardware.

## Immediate deliverables

- `docs/roadwatch-pci-v1.md`: normative register and descriptor specification;
- `qemu/`: device model, qtests and installation patch during prototyping;
- `gateware/`: synthesizable endpoint and simulation tests;
- `driver/`: out-of-tree Linux driver until maintainers accept its interface;
- `tools/`: capture/replay utility and cross-implementation conformance suite;
- `canphys/`: optional Tesla maintenance analysis.

## Authoritative references

- [QEMU PCI IDs](https://www.qemu.org/docs/master/specs/pci-ids.html)
- [QEMU CAN bus emulation](https://www.qemu.org/docs/master/system/devices/can.html)
- [Linux SocketCAN](https://www.kernel.org/doc/html/latest/networking/can.html)
- [Linux CAN device drivers](https://www.kernel.org/doc/html/latest/networking/device_drivers/can/index.html)
- [Linux PTP hardware clock infrastructure](https://www.kernel.org/doc/html/latest/driver-api/ptp.html)
