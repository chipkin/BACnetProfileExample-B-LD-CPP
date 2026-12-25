# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated to CAS BACnet Stack 6.x `1cafa459` (6.4.0, 2026-12-25); no example code
  changed. The PICS Firmware Revision is now 6.4.0.0.
- **VeriBACnet project** refreshed on stack 6.4.0: 83 tests selected, was 82. The run on 2026-12-25 (VeriBACnet 0.22.0, unattended): 53 PASS, 30 SKIP, 0 FAIL.
  `tests/veribacnet/RESULTS.md` still describes an earlier run.

## [1.4.0] - 2026-12-09

### Added

- **`--dcc-password`** sets the DeviceCommunicationControl password (default
  none: any request is accepted); `--help` lists it, and the console says at
  start-up when one is set (never what it is).
- **`tests/dcc_test.py`** (in the runner) covers `--dcc-password` end to end: a
  wrong or missing password is refused with PASSWORD_FAILURE, the deprecated
  DISABLE with SERVICE_REQUEST_DENIED; disable-initiation keeps the light
  answering, enable restores it.

### Changed

- Updated to CAS BACnet Stack 6.x `343774c8` (6.3.0, 2026-12-09). The PICS
  Firmware Revision is now 6.3.0.0, and the VeriBACnet project (device snapshot,
  EPICS and IUT description) is re-captured from the 6.3.0 build.
- `common/` updated to 3.7.0 (shared password check, `--help` hook).
- **The DeviceCommunicationControl password is checked with
  `CASExampleHelper::PasswordMatches`** against `--dcc-password`; the
  `DCC_PASSWORD` constant and the local `PasswordAccepted()` are gone.
- **DM-TS-B uses the series' device clock** (B-AAC-CPP's clock offset):
  TimeSynchronization sets an offset from the host clock, and `Local_Date` /
  `Local_Time` read the host clock plus that offset. It replaces the synced
  date-time (`g_syncedDateTime`). A TimeSynchronization with an unspecified
  (255) field is now ignored.
- `tests/discovery_test.py` and `tests/README.md` describe the Network Port
  checks instead of citing tracker issue numbers; `configuration_test.py`
  expects `--dcc-password` in `--help`.
- **The lighting engine runs each operation of Table 12-67 in its own function**
  (`LightingFadeOrRampTo()`, `LightingStepUp()`, `LightingWarnRelinquish()`, ...);
  `ExecuteLightingOperation()` checks the operation, halts what it overrides and
  calls one of them. The behaviour is unchanged.
- **`main.cpp` sections are numbered 1 to 11** in file order and named by what
  they do; the internal copy notes moved to AGENTS.md ("Where the code came
  from").
- **README in the series order:** a new "What is the B-LD (Lighting Device)
  profile?", the scenario with the lamp simulation and "Two ways to drive a
  light", the BIBB, service and object tables, the Wire Tests listed by script.
- **Links to the stack documentation on bacnetstack.com:** the profile and BIBB
  pages, the object types, building the examples and presets (with the B-LD
  preset note), troubleshooting and debug logging, the new-device checklist,
  serving property values, the property callbacks, DeviceCommunicationControl,
  the device clock, the Network Port and the `BACnetStack_Tick()` lifecycle. The
  README's "What is BACnet?" now points to the BACnet primer.
- **The profile example table** links each profile to its bacnetstack.com page,
  and names the stack issues blocked examples wait on without linking them.
- **Plain words instead of undefined terms** ("Simulation", "BACnet Surface",
  "Failure Mode", "Peer", "Profile Function"); the README defines the Wire Tests.
  History notes and references to internal stack files are gone.
- **New TODO.md** with the known gaps and what is not implemented on purpose.
- CI: the checkout no longer leaves the access token in `.git/config`
  (`persist-credentials: false`). The Wire Tests step is named "Wire Tests": it
  runs every script in `tests/`, not only discovery.
- docs/PICS.md gives Firmware Revision 6.1.2.0, the stack this example is built
  on.

### Fixed

- The DeviceCommunicationControl comment said an unset `errorCode` answers
  SERVICES / success(84); at 6.1.2 it answers SECURITY / password-failure. It
  also said "rev 24" for Protocol_Revision 30.
- The `GetProperty*` comments, TUTORIAL.md and the PICS no longer say a declined
  `Object_Name` reads back as "undefined" (it reads "Object <type>,<instance>"),
  or that a Network Port's `APDU_Length` is asked for; the dead `APDU_Length`
  branch is gone (the stack answers it for a BACnet/IP port).
- The README, PICS and `main.cpp` no longer list DM-TS-B as required: B-LD
  requires no clock BIBB (the corrected Annex L.11 table), so it is marked as an
  addition. The README names the `STACK_OPTION_TIME_SYNCHRONIZATION` option the
  B-LD preset leaves out.
- The stack's Lighting Output timing is no longer described as part of a
  test-tool interface: the stack decodes `Lighting_Command` and hands the numbers
  to the application, and the timing is the application's job.
- `ReturnCharacterString`: cut a string to `maxElementCount - 1` octets; the
  stack refuses one that fills the whole buffer.
- **A time sync now moves the clock the stack reads.** `SetSystemTime` sets
  common/'s device clock (`CASExampleHelper::SetClockOffsetSeconds`), which
  common/ hands the stack as its system time, and Local_Date / Local_Time are
  served from it (`GetDeviceTime()`). The example kept an offset of its own that
  only Local_Date / Local_Time used, so after a sync the stack's own time stamps
  and COV subscription lifetimes stayed on the host clock. (Schedules and
  Calendars already followed the sync: they read Local_Date / Local_Time.)
- **The VeriBACnet project matches this build again**, so its 7.1.1 and 7.1.3
  pass (they failed). The device snapshot is re-captured; the EPICS and IUT
  description give Firmware_Revision 6.1.2.0 (they had 6.0.23.0), and the EPICS
  lists the Network Port's BBMD_Accept_FD_Registrations,
  BBMD_Broadcast_Distribution_Table and BBMD_Foreign_Device_Table, which stack
  6.1.2 lists on every BACnet/IP port it can make a BBMD (Table 12-71.3,
  footnote 4).

## [1.3.1] - 2026-11-02

Built on CAS BACnet Stack 6.x (`1e7dffe2b`).

### Changed

- **CAS BACnet Stack updated** to 6.x `1e7dffe2b` (still version 6.0.23).
- **An I-Am also reaches a client on another UDP port.** At this stack
  version, a broadcast the stack sends without a destination address, such as
  the I-Am that answers a Who-Is, or an I-Have, is addressed by the example. It
  still goes to the local subnet broadcast address, and is now also sent
  unicast to the last client heard from a UDP port other than the example's own,
  so a tool on the same computer on another port hears the answer. Only the
  messages the stack addresses itself (network layer messages, I-Am, I-Have)
  are copied. Vendored `common/` updated to 3.6.1; see `common/CHANGELOG.md`.
- **README**: the profile example table is the same in every example; the
  blocked examples are marked with their open stack issue.

### Fixed

- **VeriBACnet project** (`tests/veribacnet/`): the description, EPICS and
  device snapshot declare the example's own Application_Software_Version (at
  1.3.0 they still gave the earlier one), so test 7.1.1 compares against the
  version the example reports.

## [1.3.0] - 2026-10-27

Built on CAS BACnet Stack 6.x (69b6249f).

### Added

- **`--deviceName <text>`**: sets the Device's Object_Name at start-up, like
  `--deviceID` sets its instance. Object_Name must be unique on a BACnet
  internetwork, so two units no longer have to share the built-in name. The
  default is unchanged (`Chipkin Example B-LD`). A name must be 1 to 255 bytes
  with no control characters, otherwise the example warns and keeps the default.
  The name cannot be changed over the network.
- **Automated self-test** `tests/configuration_test.py` checks `--deviceID` and `--deviceName`.

### Changed

- **`--help` lists only the options the example reads.** It no longer lists
  `--dcc-password` (the password is `DCC_PASSWORD` in `main.cpp`). `--xml`, which
  was listed but did nothing, now prints each received and sent frame as XML.
- **`Local_Date` and `Local_Time` are documented as served** (the stack enables
  them together with TimeSynchronization).
- **Self-tests** default to UDP port 47830 (was 48020).
- **Documentation**: PICS lists Database_Revision as 3 (one per object added at
  start-up). The Lighting Output table gains `Property_List`,
  `Current_Command_Priority`, `Last_On_Value` and `Default_On_Value`, which the
  device already served. The Network Port no longer serves the optional
  `Reference_Port`, and `Number_Of_APDU_Retries` reads 3 (stack defaults).
- Vendored `common/` updated to 3.5.0 (see `common/CHANGELOG.md`).

### Fixed

- **Requests no longer go unanswered on Windows.** A request that arrived just as
  the socket's short receive timeout expired could be silently dropped. The
  receive loop now waits with `select()` (vendored `common/` 3.4.1).

## [1.2.0] - 2026-10-16

The Lighting Output now behaves as ANSI/ASHRAE 135-2024 cl. 12.54 describes, over
time, instead of completing every command at once. Built on CAS BACnet Stack 6.x
(64b2cfac5, reports 6.0.23).

### Added

- **Lighting Output engine.** A `fadeTo` sets `Present_Value` to the target at
  once while `Tracking_Value` moves to it over the fade time, with `In_Progress`
  = `fadeActive`; `rampTo` moves at the ramp rate (`rampActive`). All operations
  of Table 12-67 are carried out: `stepUp`, `stepDown`, `stepOn`, `stepOff`,
  `warn`, `warnRelinquish`, `warnOff` (blink, then hold for `Egress_Time` with
  `Egress_Active` TRUE), `stop`, `restoreOn`, `defaultOn`, `toggleRestore` and
  `toggleDefault`. A higher- or same-priority write halts a command in progress
  (cl. 12.54.6.1), and the `Present_Value` special values -1.0 to -7.0 are handled.
- **Simulated lamp.** A simulated dimming driver follows `Tracking_Value` and
  prints a blink for a blink-warn. Setting the environment variable
  `BLD_TEST_LAMP_BURNS_OUT=1` makes the lamp fail on first switch-on, so the
  example reports `Reliability` = `lampFailure`.
- **`Reliability`** (optional) on the Lighting Output; `lampFailure` sets the
  FAULT flag of `Status_Flags`. `Out_Of_Service` is writable, and while it is TRUE
  `Reliability` is writable too (cl. 12.54.12).
- **Writable, range-checked** `Default_Fade_Time` (100-86400000 ms),
  `Default_Ramp_Rate` (0.1-100 %/s), `Default_Step_Increment` (0.1-100 %) and
  `Egress_Time`.
- **Automated self-tests** under `tests/` for discovery, fade, ramp and step,
  stop and priority, warn, and lamp failure, using UDP ports 48020-48029.

### Changed

- **The device now serves only the profile's objects**: Device, Lighting Output 1
  "Jade" and Network Port 1. The Analog, Binary and Multi-state objects inherited
  from B-ASC are removed, with the arrow keys that changed Analog Input 1.
- **`Lighting_Command` is recorded only when accepted.** Operation `none` and
  proprietary operations are refused with VALUE_OUT_OF_RANGE (Table 12-67), and
  `Present_Value` writes between 0.0 and 1.0 % are raised to 1.0 % (cl. 12.54.4).
- **Protocol_Revision is 30** (docs said 24). Segmentation is supported in both
  directions, and the PICS says so.
- **Device renamed** from the placeholder "Rainbow" to "Chipkin Example B-LD", so
  examples in this series can be told apart on one network.
- **Documentation**: README is now this example only; configuration guidance and
  troubleshooting moved to a new `TUTORIAL.md`; a new `docs/PICS.md` lists the
  objects and properties.
- **Build**: the documented and released build compiles the stack from source
  with two commands (`cmake -B build -S .`, `cmake --build build --config Release`)
  on every platform. The prebuilt static library step is gone.
- Vendored `common/` updated to 3.4.0 (see `common/CHANGELOG.md`).
- `APP_VERSION` is 1.2.0.

### Fixed

- **`Last_On_Value` and `Default_On_Value` are now served.** They were listed in
  `Property_List` but read 0.0. They now read the last `Present_Value` of 1.0 %
  or more (100.0 until the light has been on) and 100.0.
- **`Application_Software_Version` and `Firmware_Revision`** now report the
  running build and linked stack version instead of a fixed "1.0.0".

## [1.1.0] - 2026-09-15

First tagged release: a B-LD (Lighting Device) example. It is the B-ASC example
plus a Lighting Output ("Jade") with a commandable `Present_Value`, a
`Lighting_Command` that is served and accepted, and all required Lighting Output
properties, plus TimeSynchronization. Built on CAS BACnet Stack 6.x (abd4cee1,
reports 6.0.21).

### Added

- **Lighting_Command** is accepted with range checks: a `target-level` outside
  0-100 % or a `priority` outside 1-16 is refused with VALUE_OUT_OF_RANGE.
- **TimeSynchronization** (DM-TS-B) is supported. `Local_Date` and `Local_Time`
  are served and reflect the last synchronized time. UTCTimeSynchronization is
  not accepted, because the profile allows one or the other.

### Changed

- The released build links a prebuilt static stack library
  (`tools/build-stack-static.sh`, `-DCAS_BACNET_STACK_LINK=STATIC`); see the
  README's "Link mode" section.
- Updated for the 6.0.21 stack API (callback signatures and the Network Port
  function name).
- Vendored `common/` updated to 2.1.0.
