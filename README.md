Content created by Yaoyu's AI assistant. Use with care.

# NMEA Messages

`nmea_msgs` is a standard ROS 2 package containing message definitions for NMEA (National Marine Electronics Association) 0183 sentences. This package provides a standardized way to represent raw and parsed GPS/GNSS data across the ROS ecosystem.

## Overview

In the STRAPS/DTC projects, `nmea_msgs` is used to facilitate communication between GPS drivers and navigation/localization nodes. It ensures that raw NMEA data from various sensors can be parsed and utilized by high-level autonomy modules.

## Message Definitions

- `Sentence.msg`: Represents a raw NMEA 0183 sentence with its source and timestamp.
- `Gpgga.msg`: Global Positioning System Fix Data.
- `Gpgsa.msg`: GNSS DOP and Active Satellites.
- `Gpgsv.msg`: GNSS Satellites in View.
- `Gprmc.msg`: Recommended Minimum Specific GNSS Data.

## Repository Structure

- `msg/`: ROS 2 message definition files (.msg).
- `CMakeLists.txt` & `package.xml`: ROS 2 build and dependency configuration.

## Prerequisites

- **ROS 2 Humble / Rolling**
- **Dependencies**:
  - `builtin_interfaces`
  - `std_msgs`

## Installation

1. Clone the repository into your ROS 2 workspace:
   ```bash
   cd ~/ros2_ws/src
   git clone https://github.com/strapsai/nmea_msgs.git
   ```

2. Build the package:
   ```bash
   cd ~/ros2_ws
   colcon build --packages-select nmea_msgs
   ```

## Usage

In your GPS driver or parsing node:

### Python Example
```python
from nmea_msgs.msg import Sentence
# ... process raw NMEA data ...
```

### C++ Example
```cpp
#include <nmea_msgs/msg/sentence.hpp>
// ... process raw NMEA data ...
```

## License

This project is licensed under the BSD License - see the [package.xml](package.xml) file for details.
