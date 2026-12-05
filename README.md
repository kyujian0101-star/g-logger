# Gロガー (GLogger)

An acceleration (G-force) logger for iOS using CoreMotion.

## Features
- Live 2D G plot with peak-hold values (X / Y / total)
- Recording at 50 Hz using deviceMotion userAcceleration (gravity removed by the OS)
- Session detail: |G| graph over time (SwiftUI Path), peak values
- CSV export (timestamp, ax, ay, az) via the share sheet
- Sessions stored on-device as JSON; up to 10 minutes per session

## Tech
- SwiftUI (iOS 17+), CoreMotion, Codable JSON persistence
- Requires a real device (no motion data in the simulator)

## Status
Personal project. Not distributed — this repository is a showcase only.
