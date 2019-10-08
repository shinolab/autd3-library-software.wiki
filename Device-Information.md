# AUTD: Airborne Ultrasound Tactile Display

AUTD consists of 249 ultrasound transducers.
By individually controlling the phase and amplitude of each ultrasound transducer, AUTD can generate an arbitrary sound field.
You can control the phase and amplitude freely by software.

## Geometry

The following IDs are assigned to the transducers.
![](https://github.com/shinolab/autd3-library-software/wiki/images/autd_trans_idx.png)
```
87 88 89 90 91 92 93 94 95 96 97 98 99 .......
69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86
51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68
33 34 35 36 37 38 39 40 41 43 43 44 45 46 47 48 49 50
18  *  * 19 20 21 22 23 24 25 26 27 28 29 30 31  * 32
 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17
```

The origin of AUTD's coordinate is located at the center of the transducer (ID: 0).
The x and y axes are parallel to the long and the short sides of the AUTD, respectively.
The z-axis is perpendicular to the AUTD surface, forming the right-hand system.

Unless otherwise specified, the following units are used for physical quantities.
* Length - millimeter [mm]
* Angle  - radian [rad]
* Time   - millisecond [ms]

# Scalability

AUTD has high scalability; AUTD connects each other in a daisy chain topology with precise timing synchronization.
By using EtherCAT, AUTD can synchronize the time in all devices within sub-micro seconds.

![](https://github.com/shinolab/autd3-library-software/wiki/images/autd_back.png)

# Power

AUTD requires a 24V power supply. An AUTD device consumes up to 2A.
