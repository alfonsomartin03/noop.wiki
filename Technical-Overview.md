# Technical overview

This page is a map of the implementation and the current evidence boundaries. It is intended for readers who want to understand how data moves through NOOP without starting with every protocol document.

## System map

```text
WHOOP 4.0 / 5.0 strap
        ↕ Bluetooth Low Energy
CoreBluetooth transport and command handling (Strand/BLE)
        ↓
Per-characteristic frame reassembly and protocol decoding (WhoopProtocol)
        ├── live messages → frame router → live app state and presentation
        └── history chunks → durable collection → WhoopStore (SQLite)
                                                ↓
WHOOP export → import and source mapping → stored source rows
                                                ↓
                  incremental analytics and versioned derived rows
                                                ↓
                         Repository → SwiftUI screens and menu bar
```

The application target is macOS only. Some Swift packages retain broader platform declarations, but that does not mean NOOP ships an iOS or Android app.

## Bluetooth and protocol layers

- **Transport:** `Strand/BLE/BLEManager.swift` owns the CoreBluetooth connection, characteristics, subscriptions, command lifecycle, and routing. `Commands.swift` and device-family framing keep WHOOP 4.0 and 5.0 behavior distinct.
- **Reassembly and validation:** notifications are byte streams. `WhoopProtocol` reassembles partial or concatenated frames and checks declared lengths and checksums before decoding. Reassembly state is kept separate for each characteristic.
- **Interpretation:** packet decoders turn only recognized fields into typed values. Unsupported bytes are not assigned a measurement name just because their values look plausible.
- **Live versus stored data:** live readings update presentation state. Historical records go through a separate persistence path. A successful decode or a passing fixture does not establish that a sensor value is accurate.

### Recent live-packet safeguard

PR #52 bounded the WHOOP 5.0 live packet-40 parser to the declared payload, so the trailing checksum cannot be mistaken for heart-rate or beat-interval data. The decoder requires the expected message kind and marks an overdeclared beat-interval count as incomplete while retaining valid heart rate. Tests use synthetic packets. The unit and quality behavior of live beat intervals are still under investigation ([issue #39](https://github.com/alfonsomartin03/noop/issues/39)).

## History, persistence, and archives

Historical downloads arrive in chunks. NOOP stores decoded rows and advances its history cursor only as part of the controlled download flow; unknown 5.0 history records can be written to a separate archive instead of silently discarded. The normal collection path and the opt-in research capture serve different purposes.

The research capture is user-started and bounded by time and size. While active, it keeps complete history frames—including bytes not yet interpreted by NOOP—with capture and device provenance. Its code is designed to flush those records before acknowledging a chunk. A live full-history pull is still required to confirm that end-to-end acknowledgement behavior on the strap ([issue #38](https://github.com/alfonsomartin03/noop/issues/38)).

`WhoopStore` is an actor-backed SQLite/GRDB store. Raw/imported device rows and NOOP-derived rows have separate identities and provenance. Imported scores can be compared for display, but they are not folded into NOOP's causal baselines. Database backups do not include every separate preference or raw-archive file.

## Analytics and product data

`StrandAnalytics` computes sleep, recovery, strain, personal references, and other derived values. Inputs with missing coverage remain missing rather than being substituted with zero. Derived results carry algorithm/version information so recalculation and interpretation can be traced. These are software estimates; the project has not established clinical accuracy against reference measurements.

Examples of current scope:

- **Historical beat intervals:** offline checks on stored history from the tested 5.0 support interpreting those values as milliseconds. This conclusion is scoped to that firmware and data.
- **Live beat intervals:** unit and quality remain unresolved; packet bounds are safer, but that is not the same as validating the values.
- **Skin temperature:** historical readings are stored with units; NOOP's nightly change is a personal-baseline estimate, not core body temperature, and still needs reference checking.
- **Steps:** the experimental tile counts recorded counter increases and uses recorded activity codes for walking/running time. It does not feed scoring. Gaps and resets are surfaced as incomplete coverage; a dependable accuracy result and hardware/UI validation remain open ([issue #42](https://github.com/alfonsomartin03/noop/issues/42)).
- **Wrist wear and battery:** strap-reported events and reports inform device status and selected coverage/temperature handling. They do not prove all relevant transitions are captured on every firmware.
- **Healthspan:** the age display remains unavailable until a transparent, versioned model is selected and implemented ([issue #49](https://github.com/alfonsomartin03/noop/issues/49)).

## Evidence and verification

Use these terms precisely:

1. **Implemented:** code exists in the repository.
2. **Software-tested:** automated or synthetic tests exercised specified cases.
3. **Observed on hardware:** behavior was seen on a physical strap, with model, firmware, and repeat count stated.
4. **Validated:** compared against a suitable independent reference with an evaluation plan. Most new sensor estimates have not reached this level.

The repository has no CI checks configured. The merged PRs record local test and build results. Synthetic protocol tests can prove bounds and expected parser behavior, but cannot confirm the strap's undocumented semantics. Most direct evidence currently comes from one WHOOP 5.0 running firmware 50.43.1.0 / hardware WG50_r52.

## Safety and privacy boundaries

- The app processes data locally and has no account, telemetry, or cloud sync.
- Personal databases, biometric history, device identifiers, and unredacted captures do not belong in public commits. Use database copies for offline analysis.
- The research probe has a narrow read-only command allowlist. Findings do not authorize unknown commands, firmware updates, configuration writes, unlocking, or flashing.
- A firmware package, an exact installed-image dump, permission to install custom firmware, and a recovery method are separate questions. No supported path to custom firmware has been established.

## Where to go next

- [Project progress](Project-Progress) — user-facing summary and open work
- [Reverse-engineering index](https://github.com/alfonsomartin03/noop/blob/main/docs/reverse-engineering/README.md) — protocol files and evidence matrix
- [Safety matrix](https://github.com/alfonsomartin03/noop/blob/main/docs/reverse-engineering/SAFETY_MATRIX.md) — operation boundaries
- [Architecture guide](https://github.com/alfonsomartin03/noop/blob/main/docs/ARCHITECTURE.md) — source/package layout
- [Open strap research issues](https://github.com/alfonsomartin03/noop/issues/25) — milestones and acceptance criteria
