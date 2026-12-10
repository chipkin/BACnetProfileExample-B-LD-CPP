# AGENTS.md

Guidance for AI coding agents working in this repository. See
<https://agents.md/> for the format. Human contributors should read
[README.md](README.md) first, then [TUTORIAL.md](TUTORIAL.md).

## What this project is

A **tutorial** C++ example that implements the BACnet **B-LD (Lighting Device)**
device profile using the CAS BACnet Stack. It is one of a series - one git repo
per BACnet profile. The top priority is that the code reads like a tutorial a
customer can learn from and copy-paste. Favour clarity over cleverness.

## Layout

This repository is self-contained:

- `main.cpp` - the example device.
- `common/` - the shared helper (vendored).
- `README.md` - what this example is. Keep it short and about THIS example only.
- `TUTORIAL.md` - how to extend and review the example. Long-form material that
  would bloat the README belongs here.
- `docs/PICS.md` - the Protocol Implementation Conformance Statement. Its
  objects-and-properties section is GENERATED from `docs/objects.json`; do not
  hand-edit between the `OBJECTS-PROPERTIES` markers.
- `TODO.md` - open items and known limits.
- `docs/objects.json` - the input to that generator. Update it in the same change
  as any `main.cpp` change that adds an object or a `GetProperty*` branch.
- `submodules/cas-bacnet-stack/` - the **CAS BACnet Stack** as a git submodule
  (private; compiled from source). After cloning, run
  `git submodule update --init --recursive`.

The `PROFILE-TABLE` block in README.md is also generated, from the example-series
repository's `docs/profile-table.md`. Edit it there, not here.

## Build

Plain CMake, identical on every platform, in the adapter's default SOURCE mode
(the stack's sources are compiled into the executable - no prebuilt library, no
DLL, no per-platform pre-step):

```bash
git submodule update --init --recursive   # once, if not cloned with --recursive
cmake -B build -S .
cmake --build build --config Release
```

The first build compiles the whole stack (~600 files) and takes a few minutes;
rebuilds after that are incremental and fast. Use `-D CAS_STACK_DIR=...` only if
your stack lives outside the bundled submodule. Do not reintroduce a link-mode
flag or a series-root build script into the documented build: a customer
downloads this repository on its own and must be able to build it with the two
commands above.

This example **requires** a stack containing the `Lighting_Command` typed
adapters (`BACnetStack_RegisterCallbackGetPropertyLightingCommand` /
`...SetPropertyLightingCommand`), present in the stack submodule this repository
builds with (`submodules/cas-bacnet-stack`, `6.x`). Without them,
`Lighting_Command` - a **required** property of the object that *defines* this
profile - cannot be served at all: the read hits `Unsupported datatype for
callbacks`. Do not "fix" a build failure against an older stack by removing
`Lighting_Command`; that would make the example non-conformant. Update the
stack instead.

## Run

```bash
./build/BACnetExampleBLD [--port 47808] [--deviceID 389016] [--deviceName "Chipkin Example B-LD"] [--dcc-password <string>] [--xml]   # Linux/macOS
.\build\Release\BACnetExampleBLD.exe [--port 47808] [--deviceID 389016] [--deviceName "Chipkin Example B-LD"] [--dcc-password <string>] [--xml]   # Windows
```

Interactive keys while running: `h` help, `q` quit.
The light is commanded over BACnet, not from the keyboard.

## Conventions

- Device is named "Chipkin Example B-LD"; objects use the series' colour names (the Lighting
  Output is "Jade"); vendor id 389; device instance **389016**.
- Implement **only** what B-LD requires - DS-RP-B, DS-WP-B, DS-LO-B, DM-DDB-B,
  DM-DOB-B, DM-DCC-B - plus the one addition, DM-TS-B (local TimeSynchronization;
  the corrected Annex L.11 table gives B-LD no clock BIBB, and the README marks it
  as an addition). Expose **every required property** of each object for
  Protocol_Revision 30.
- The profile allows "DS-BLO-B **or** DS-LO-B". Only one is required; this
  example implements the Lighting Output. **Do not add the Binary Lighting
  Output**, or DM-UTC-B - that is not what a profile example is for.
- Do **not** add COV, alarms, scheduling, or trending. A device that *supervises*
  other lights is a B-LS - a different profile with its own example.
- The objects are **exactly the profile's set**: the Device, Lighting Output 1
  and Network Port 1. Do not add other objects. The DM-DCC-B and
  TimeSynchronization code is shared with other examples on purpose (see "Where
  the code came from"); if you change it here, it must change in every example
  that shares it - prefer not to.
- The Lighting Output's `Present_Value` is **commandable**: never serve it
  yourself. Serve the `Priority_Array` slots + `Relinquish_Default` and let the
  stack resolve it.
- **Section 3 of `main.cpp` (the lighting engine) is real BACnet behaviour;
  section 4 is the lamp simulation.** Keep them apart. The engine runs each
  operation of Table 12-67 in its own function, called from
  `ExecuteLightingOperation()`. Every write path that
  touches the Priority_Array calls `HaltIfWriteOverrides()` first (cl.
  12.54.6.1). The test-only hook `BLD_TEST_LAMP_BURNS_OUT=1` is an environment
  variable, never a command-line option.
- **Never edit `common/` in this repo alone** - it is a vendored copy shared by
  every example in the series, with its own version (`COMMON_VERSION`) and
  changelog (`common/CHANGELOG.md`). To change it: edit, bump the version, add
  a changelog entry, then re-copy `common/` into every example repository.

## Lighting_Command: the two things to get right

1. **Never touch BACnet encoding.** `Lighting_Command` is a constructed SEQUENCE,
   but the application only ever deals in plain numbers - the stack assembles and
   decodes it. If you find yourself packing bytes, you are doing it wrong.

2. **The `use*` flags are load-bearing, not decoration.** On the Set side,
   `useFadeTime == false` means *the writer omitted fade-time*, and the
   accompanying `fadeTime` value is **meaningless**. Per cl. 12.54.6 Table 12-66 you must then
   apply `Default_Fade_Time` - a `fadeTo` with no fade-time fades over the
   default, it does **not** snap instantly because the value arrived as 0. The
   same holds for ramp-rate, step-increment, and priority.

Watch the units - they are inconsistent by spec: `Default_Fade_Time` and
`fade-time` are **milliseconds**; `Egress_Time` is **seconds**.

## Local_Date / Local_Time

`GetPropertyDate`/`GetPropertyTime` serve both from the device clock: the host
clock plus the offset the last TimeSynchronization set (`SetSystemTime`, through
common/'s `SetClockOffsetSeconds`). You do not enable them with `BACnetStack_SetPropertyEnabled`: the stack enables both
when `main()` enables `SERVICE_TIME_SYNCHRONIZATION` (Table 12-13 footnotes 3
and 4). See
[TUTORIAL.md](TUTORIAL.md#local_date--local_time-follow-timesynchronization).

## How to verify a change

The Wire Tests in `tests/` automate most of this (README "Wire Tests",
[tests/README.md](tests/README.md)): `python3 tests/run_wire_tests.py --exe
build/BACnetExampleBLD`. Run them after any change, on Windows and Linux, three
times in a row; a behavioural change also needs its check shown to fail with the
change reverted. Beyond them, verification is behavioural:

1. Build, then run one instance on a clear UDP port. If any `AddObject` or the
   `SetPropertyWritable(Lighting_Command)` call failed, the process exits non-zero
   - that alone catches a stack without the adapters.
2. With a BACnet client, **Who-Is** -> confirm **I-Am** from device 389016.
3. **ReadProperty** every required property of every object; confirm
   `Protocol_Revision` is 30 and `Object_List` lists exactly the three objects. Pay
   attention to the Lighting Output's unusual ones: `Tracking_Value`,
   `In_Progress`, `Blink_Warn_Enable`, `Egress_Time`, `Egress_Active`,
   `Default_Fade_Time`, `Default_Ramp_Rate`, `Default_Step_Increment`,
   `Lighting_Command_Default_Priority`, `Last_On_Value`, `Default_On_Value`,
   `Reliability`.
4. **WriteProperty** `Lighting_Command` = `{fadeTo, target-level 75.0, fade-time
   3000}`, then read `Present_Value` (75.0 at once - the target) and
   `Lighting_Command` (reads back). Read `Tracking_Value` and `In_Progress`
   during the next 3 s: the level climbs with `fadeActive`, then `idle` at 75.
5. **The regression that matters:** write `{fadeTo, target-level 50.0}` with **no
   fade-time** and confirm the log shows **3000 ms** (`Default_Fade_Time`), not 0,
   and that the fade takes that long.
6. Write `target-level` = 150.0 -> confirm `value-out-of-range`.
7. Confirm services that are not enabled (e.g. ReadPropertyMultiple, SubscribeCOV,
   UTCTimeSynchronization) are rejected.
8. If you changed the objects or their properties, regenerate `docs/PICS.md`
   (`python tools/gen-objects-properties.py BACnetProfileExample-B-LD-CPP` from
   the series root) and confirm no row comes out flagged with ⚠, then
   `... --check` to confirm the committed file matches.

## Where the code came from

Copy-source bookkeeping, kept here rather than in the customer-facing files
(`main.cpp`, README, TUTORIAL, PICS):

- `main.cpp` started from the series template B-SS-CPP, then B-ASC-CPP. The
  B-ASC sensor and output objects were removed in v1.2.0.
- This repository is the series' reference for a commandable **Lighting
  Output**: `main.cpp` sections 3 (the engine), 5 (Out_Of_Service and
  Reliability) and 8 (the Lighting_Command callbacks), plus the
  Present_Value / Priority_Array wiring in `GetPropertyReal`, `GetPropertyBool`,
  `SetPropertyReal` and `SetPropertyNull`. B-LS-CPP carries a copy; when one
  changes, change the other.
- **DM-TS-B** (section 9) is the series' device clock, B-AAC-CPP's clock offset:
  Local_Date / Local_Time read the host clock plus the offset the last
  TimeSynchronization set (this repository first kept a synced date-time).
- DeviceCommunicationControl came from B-ASC-CPP. It checks the `--dcc-password`
  password with `CASExampleHelper::PasswordMatches`; `tests/dcc_test.py` covers it.
- `tests/discovery_test.py` is the series' discovery test from B-SS-CPP.

## Releasing

Bump `APP_VERSION` in `main.cpp` and add an entry to [CHANGELOG.md](CHANGELOG.md),
then tag `vX.Y.Z`. The GitHub Actions workflow builds and publishes the release.

## License

See [LICENSE](LICENSE). The CAS BACnet Stack is a separate, commercially
licensed product and is not covered by it.
