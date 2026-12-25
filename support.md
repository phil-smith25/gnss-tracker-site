# GNSS Tracker — Support

GNSS Tracker turns an iPhone or iPad and a u-blox F9P or X20 GNSS receiver into a
centimeter-level positioning and navigation system.

## Try it first

No hardware yet? Open the app and tap **Try Demo Drive**. A real RTK drive replays
through the map, speedometer, Sky, Spectrum and Bars views.

## What you need for live use

- One of the u-blox receivers listed below, and a multi-band antenna that covers its bands
- The GNSS Tracker Bluetooth bridge: an ESP32-C6 board running the bridge firmware, wired
  to the receiver (tested on the **SparkFun Qwiic Dev ESP32-C6**)
- For centimeter accuracy, an RTK correction source (NTRIP caster) within about 30–50 km
  that broadcasts the same bands as your receiver

## Receivers

### Tested by us

These are the exact receivers GNSS Tracker has been tested with:

| Receiver board | Module | Bands | Firmware tested | Result |
|---|---|---|---|---|
| u-blox **EVK-F9P-16** | NEO-F9P | L1 / L5 | HPG L1L5 1.40 | Works fully, including RTK FIXED |
| u-blox **EVK-F9P-00** | ZED-F9P | L1 / L2 | HPG 1.32 | Works. For RTK it needs an L1/L2 or all-band correction source (it can't use an L1/L5 base) |
| u-blox **EVK-X20P-00** | ZED-X20P | L1 / L2 / L5 (and E6) | HPG 2.02 | Works fully, including RTK FIXED at 20 fixes a second |

### Tried a different receiver?

Other boards built on these u-blox modules (from SparkFun, ArduSimple and others) use the
same messages and should work, but we haven't tested them. If you try one, please e-mail
[gnsstracker.support@icloud.com](mailto:gnsstracker.support@icloud.com) and tell us how well
it worked. Please include:

- the board and module (for example "SparkFun GPS-RTK2, ZED-F9P")
- its firmware version (in the app: Settings → Receiver → **Query Receiver**)
- what worked: position, RTK FLOAT / FIXED, Sky, Spectrum and Bars

### Reported by users

Receivers that users report working well are added here.

*None yet. Yours could be the first.*

## Manual

The **User Manual** covers wiring, firmware, receiver setup, choosing a correction
source, every screen and setting, and troubleshooting. [Download the User Manual (ePub, opens in Apple Books)](GNSS-Tracker-User-Manual.epub)

## Common questions

**The map says "Acquiring position…"**
The app isn't receiving data from a receiver. Check that the bridge is powered and that
Bluetooth is on and allowed for GNSS Tracker (Settings → Privacy & Security →
Bluetooth). The antenna also needs a clear view of the sky.

**I never get RTK FIXED.**
Make sure the base station is close (ideally under 30 km) and broadcasts your receiver's
bands. A ZED-F9P (L2) can't use an L1/L5 base. The **RTK Corrections** line on the main
screen shows where in the chain corrections stop.

**Where are my recordings?**
In **Recordings** in the app, and in the Files app under *On My iPhone/iPad → GNSS
Tracker*.

**Does the app collect my data?**
No. See the [Privacy Policy](privacy-policy.md).

## Contact

[gnsstracker.support@icloud.com](mailto:gnsstracker.support@icloud.com). Please include your device, iOS version, receiver board, module and firmware, and what
the **RTK Corrections** and **Link Health** lines show.
