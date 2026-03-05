# FUTURE.md — nmea_msgs

> ROS2 message-only package providing standard message types for NMEA 0183 GPS/GNSS sentences used by GPS drivers and navigation packages.
> Last updated: 2026-03-05

## Purpose
Defines ROS2 message types that represent parsed NMEA 0183 GPS sentences. Used by GPS driver packages (e.g., `ntrip_client`, `gps_bringup`) and navigation packages that consume GPS data. Upstream community package (ros-drivers/nmea_msgs). No nodes — messages only.

## Nodes
None. Message-only package.

## ROS Interfaces

### Message Types

| Message | NMEA Sentence | Key Fields |
|---------|--------------|------------|
| `Sentence` | Raw NMEA string | `header`, `sentence` (full ASCII NMEA sentence) |
| `Gpgga` | GPGGA — Fix data | `utc_seconds`, `lat`, `lon`, `gps_qual`, `num_sats`, `hdop`, `alt` |
| `Gprmc` | GPRMC — Recommended minimum | `utc_seconds`, `lat`, `lon`, `speed`, `track`, `date`, `position_status` |
| `Gpgsa` | GPGSA — DOP and active satellites | satellite selection, DOP values |
| `Gpgsv` | GPGSV — Satellites in view | Satellite count, elevation, azimuth, SNR |
| `GpgsvSatellite` | — | Per-satellite data used in Gpgsv |
| `Gpgst` | GPGST — Pseudorange noise statistics | RMS/standard deviation of position error |
| `Gpvtg` | GPVTG — Track and ground speed | Course over ground, speed |
| `Gpzda` | GPZDA — Time and date | UTC time, day/month/year, timezone offset |

**Key usage:** `Sentence` is the raw pass-through; `Gpgga` and `Gprmc` are the most commonly used parsed types for latitude/longitude/altitude.

**Note on `Gpgga.gps_qual`:**
- `0` = No fix
- `1` = GPS fix
- `2` = DGPS fix
- `4` = RTK fixed
- `5` = RTK float

## Design Pattern
Message-only package. Generates C++ and Python bindings via `rosidl_default_generators`.

## Launch Files
N/A

## Config Files
N/A

## Key Dependencies

| Dependency | Usage |
|------------|-------|
| `std_msgs` | `Header` field in all messages |
| `rosidl_default_generators` | Code generation (C++/Python) |

## Build Notes
```bash
colcon build --packages-select nmea_msgs
```
Standard `ament_cmake` + `rosidl_default_generators`. No special flags.

## Known Issues

| Severity | Description |
|----------|-------------|
| Info | Upstream community package (ros-drivers/nmea_msgs). Do not fork — use as-is and pin to a release tag. |
| Info | Latitude/longitude are in **decimal degrees** (not DMS). The raw NMEA lat/lon from the sentence (ddmm.mmmm format) must be converted before placing in these fields. GPS driver packages handle this conversion. |
