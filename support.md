# GNSS Tracker — Support

GNSS Tracker turns an iPhone or iPad and a u-blox F9P GNSS receiver into a
centimeter-level positioning and navigation system.

## Try it first

No hardware yet? Open the app and tap **Try Demo Drive**. A real RTK drive replays
through the map, speedometer, Sky, Spectrum and Bars views.

## What you need for live use

- A u-blox **NEO-F9P** (L1/L5) or **ZED-F9P** (L1/L2) receiver and a multi-band antenna
- The GNSS Tracker Bluetooth bridge: an ESP32 running the bridge firmware, wired to the
  receiver
- For centimeter accuracy, an RTK correction source (NTRIP caster) within about 30–50 km
  that broadcasts the same bands as your receiver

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

[gnsstracker.support@icloud.com](mailto:gnsstracker.support@icloud.com). Please include your device, iOS version, receiver model and what
the **RTK Corrections** and **Link Health** lines show.
