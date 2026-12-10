# TODO

Open items and known limits at 1.4.0. Nothing here stops the example from
building, running or answering a client as [README.md](README.md) describes. Where
a line has a `ref:` tag, quote it when you contact Chipkin support.

## Known gaps

- **`common/` sends a frame the stack marks as a broadcast to the one address the stack
  gave, as a unicast.** The shared `common/`
  helper (the same copy is in every example of the series) does this, so a router or
  gateway's reply that cl. 6.4.2 requires to be a broadcast goes only to the
  requester. No effect on this lighting device has been observed. Fix: change
  `common/`, then copy it into every example.
- **The device hears its own broadcasts.** The operating system delivers a datagram
  sent to the subnet broadcast address back to the sending socket, so the start-up
  I-Am (and any Who-Is answer) is received by the device itself. The stack logs this
  as `Error:` lines at start-up (see the README); it is harmless on a lighting
  device. A device with no router port, like this one, still receives its own.
  (ref: stack #4604)

## Not implemented, on purpose

- **No ReadPropertyMultiple, no COV, no alarming, no scheduling, no trending.** A
  B-LD does not require them (ANSI/ASHRAE 135-2024 Annex L.11), and the device
  rejects those requests.
- **No Binary Lighting Output and no UTCTimeSynchronization.** The profile needs
  DS-LO-B *or* DS-BLO-B, and this example implements the Lighting Output. It adds
  local TimeSynchronization (DM-TS-B), which B-LD does not require, and not the UTC
  variant.
- **The DeviceCommunicationControl password is a command-line option**
  (`--dcc-password`, default none: any request is accepted). It shows in process
  listings and shell history; a shipped device would keep it in protected storage.
- **The Device's `Object_Name` and instance are set at start-up** (`--deviceName`,
  `--deviceID`), not over the network, and are not kept across a restart. Start the
  example with the same options each time. The same holds for the lighting state,
  the writable defaults and the time a TimeSynchronization set: a restart starts
  the light off and the clock from the host's.
- **The lamp and its dimming driver are simulated.** Replace section 4 of
  `main.cpp` with your own driver to use real hardware (TUTORIAL.md explains how).
