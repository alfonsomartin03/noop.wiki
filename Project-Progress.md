# NOOP project progress

*Plain-language project snapshot, last updated November 18, 2026.*

NOOP is an independent macOS companion for WHOOP straps. It works locally on the Mac: there is no NOOP account or cloud service. This page summarizes what has been built and learned so far, and separates working software from findings that still need more evidence.

## What is working in the app

- **Connect and collect:** NOOP can pair with supported WHOOP 4.0 and 5.0 straps, receive live readings, and download stored history over Bluetooth.
- **Keep data on the Mac:** readings and computed results are stored in a local database. Users can import a WHOOP export and make or restore a database backup.
- **Review daily and historical information:** Overview and Trends show sleep, recovery, strain, heart rate, and other recorded measurements, with details about missing data and where values came from.
- **Get context from your own records:** Health views compare selected measurements with personal history; Highlights call out notable days and streaks. Optional morning and evening check-ins can be compared with later measurements. These features describe patterns in a person's data, not causes or diagnoses.
- **See device status:** the app presents live heart rate and battery information. Battery and charging details depend on what the strap reports and may be unavailable on some devices or firmware.
- **Use alarms:** NOOP includes alarm scheduling, smart-wake logic, delivery tracking, and alarm history. The logic has been tested in software; the complete alarm and vibration experience has not been confirmed across real strap and Mac sleep conditions.
- **Explore strap steps:** a Strain detail tile shows recorded step-counter increases and walking/running time from a WHOOP 5.0. It is marked experimental: a reliable accuracy figure and full visual/accessibility review are still outstanding. It does not affect NOOP scores.

NOOP computes its own estimates. Imported WHOOP scores are kept separate; agreement with an imported score does not prove either result is accurate. The app is not a medical device.

The age section does not currently produce an age estimate or pace number; a transparent model is still being researched.

## What has been learned about the strap

Most direct testing so far used one WHOOP 5.0 with firmware **50.43.1.0** and hardware **WG50_r52**. Findings should not be assumed to apply to every strap or firmware version.

- The Bluetooth framing and several live and historical message types are understood well enough to collect and decode heart rate, beat intervals, battery reports, temperature, step-counter changes, and strap-reported wrist-wear events.
- Stored 5.0 beat intervals were checked against local history and are interpreted as milliseconds for that tested device. The unit of live beat intervals is still unresolved.
- Historical skin-temperature readings are saved with their units, and NOOP can calculate a nightly change from a personal baseline. This has not been checked against a reference thermometer and should not be read as core body temperature.
- The 5.0 step counter tracks walking and running in the captures reviewed. There is not yet a dependable step-accuracy result, and the time of a reset has only been observed once.
- The app can preserve undecoded history records. An optional, time- and size-limited research capture is also implemented to retain complete history frames before the app acknowledges a download. Its acknowledgement path still needs a live-pull check.
- Offline analysis narrowed several sensor and event hypotheses. It has not established a reliable SpO₂ measurement or a useful new optical sensor feature.
- No verified way to read the strap's exact installed firmware image or run custom firmware has been found. Firmware modification is not part of the current app or research workflow.

The technical evidence, its limits, and the safety rules are documented in the [strap research index](https://github.com/alfonsomartin03/noop/blob/main/docs/reverse-engineering/README.md). Private health data and unredacted captures are not included in this repository.

## Recent completed work

- **PR #50:** added the experimental step tile and bounded research capture; later review fixes preserve distinct frames and mark incomplete step/activity coverage.
- **PR #51:** made trend-comparison tests independent of the current date and time zone. [Issue #48 is complete.](https://github.com/alfonsomartin03/noop/issues/48)
- **PR #52:** bounded live packet decoding to the message payload so checksum bytes cannot be mistaken for heart-rate data; malformed beat-interval counts are reported as incomplete.

These changes have automated test coverage, including synthetic packet and missing-data cases. That is software verification, not proof of sensor accuracy or complete hardware behavior. This repository has no continuous-integration checks configured; see the merged pull requests for the recorded local validation.

## What remains

The strap-research program is tracked under [issue #25](https://github.com/alfonsomartin03/noop/issues/25), with work grouped by milestone:

- **Evidence and decoder foundations:** verify a live research capture and its acknowledgement behavior ([#38](https://github.com/alfonsomartin03/noop/issues/38)); establish live beat-interval timing and quality ([#39](https://github.com/alfonsomartin03/noop/issues/39)); and, if approved, make bounded read-only configuration checks ([#40](https://github.com/alfonsomartin03/noop/issues/40)). Trend test date-dependence is fixed ([#48](https://github.com/alfonsomartin03/noop/issues/48)).
- **Hardware validation and useful data:** check charger behavior ([#41](https://github.com/alfonsomartin03/noop/issues/41)), step sources and accuracy ([#42](https://github.com/alfonsomartin03/noop/issues/42)), wrist-wear and temperature behavior ([#43](https://github.com/alfonsomartin03/noop/issues/43)), motion and signal-quality candidates ([#44](https://github.com/alfonsomartin03/noop/issues/44)), optical and event data ([#45](https://github.com/alfonsomartin03/noop/issues/45)), and real-world sync, clock, retention, alarm, and battery outcomes ([#46](https://github.com/alfonsomartin03/noop/issues/46)).
- **Firmware feasibility:** finish a desk-research decision about available firmware artifacts, security, and recovery requirements ([#47](https://github.com/alfonsomartin03/noop/issues/47)).
- **Healthspan:** select and implement a transparent functional-age and pace model before the currently unavailable section can show a number ([#49](https://github.com/alfonsomartin03/noop/issues/49)). This requires a defensible model and clear limits; it is separate from clinical biological age.

## How to read project claims

- **Implemented** means the behavior is present in the code.
- **Tested** means software checks exercised it; it does not mean the hardware or measurement is accurate.
- **Observed on strap** means a result was seen on the tested device, with the scope and repeat count recorded in the research documents.
- **Unknown or unverified** means more evidence is needed. Missing data is not treated as zero, and unsupported measurements are not presented as established facts.

For app setup, see [build instructions](https://github.com/alfonsomartin03/noop/blob/main/docs/BUILD.md). For detailed implementation and evidence, start at the [documentation index](https://github.com/alfonsomartin03/noop/blob/main/docs/README.md).
