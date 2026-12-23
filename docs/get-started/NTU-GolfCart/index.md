# Overview

The NTU golf cart is a full-size electric utility cart that drives supervised autonomous
routes with Autoware, indoors in a parking basement and outdoors on the National Taiwan
University campus. It is a campus-transport build: a production cart with a drive-by-wire
controller from its vendor, two NVIDIA Jetson AGX Orin computers, two LiDARs, cameras, an
RTK GNSS receiver, and Autoware installed from Debian packages.

This page describes the vehicle as it drives today, on Autoware 1.5.0 (a port to Autoware
2.1.0 is under way). Every figure on it comes from a dated measurement or drive in the
[project repository](https://github.com/NEWSLabNTU/2026-ntu-lsa), linked where it is used.

The other example designs open with two radar charts scored against the
[Metrics Page](https://autowarefoundation.github.io/autoware-documentation/main/reference-design/metrics/).
This page has none yet: the scores will be added once they have been reviewed.

![The NTU golf cart, June 2026: VLP-32C LiDAR on the roof rack, Seyond Falcon LiDAR and ZED X stereo camera on the front mount, equipment boxes behind the seat](images/ntu-golfcart.webp)

# Who should read

Anyone building a full-size, low-speed autonomous vehicle for a campus, a park or a
private site who wants to see one whole build: what was chosen, how the parts fit
together, what was measured, and what went wrong on the way.

# References and Resources

- Project repository, with the setup, operating and recording guides:
  [NEWSLabNTU/2026-ntu-lsa](https://github.com/NEWSLabNTU/2026-ntu-lsa)
- Hardware, both computers and every link:
  [docs/hardware.md](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/hardware.md)
- Autoware as Debian packages for x86_64, arm64 and Jetson:
  [autoware-localrepo](https://github.com/NEWSLabNTU/autoware-localrepo)
- CUDA NDT scan matcher:
  [cuda_ndt_matcher](https://github.com/NEWSLabNTU/cuda_ndt_matcher)
- Simulation on a twin of the campus: [Testing in a digital twin](../../evaluation-and-testing/simulation/index.md)

# Contributors

NEWSLab, National Taiwan University.

# Targeted Use Cases

- **Indoor loop in a parking basement.** A clockwise loop around the Ming-Da building's
  basement level, at 5 km/h and 3 km/h through a narrow lane, with no GNSS. The first
  complete supervised autonomous lap was driven on 2026-11-10.
- **Outdoor campus routes.** Routes on NTU campus roads, initialized from RTK GNSS.
  Supervised outdoor runs started in November 2026.

# ODD

| | Indoor | Outdoor |
|---|---|---|
| Environment | parking basement, lanes 1.5-2.5 m wide, low ceiling fixtures | campus roads shared with pedestrians, bicycles and cars |
| Speed | 5 km/h, 3 km/h in the narrow lane | planning speed 1.5 m/s (5.4 km/h) |
| Localization | NDT on a LiDAR map, seeded from a retroreflective board | NDT on a LiDAR map, seeded from RTK GNSS |
| Map | point cloud map and Lanelet2 lanes built from driven laps | point cloud map and Lanelet2 routes in MGRS |

The vehicle interface caps any speed command at 2.5 m/s (9 km/h). The outdoor scenarios
fall under the [campus ODD](../../odd-definition/outdoor/index.md) of these guidelines.

# Automation Level

Supervised. A safety driver sits in the driver's seat for every autonomous run and keeps
a foot over the brake. The driver puts the cart in AUTO on its dashboard (brake held, then
the AUTO button) before Autoware engages, and leaves AUTO the same way; nothing over CAN
changes the mode.

**Perception is off by default.** Autoware's planners are fed an empty occupancy grid and
an empty obstacle cloud, so the cart does not stop for people or objects by itself: the
driver is the obstacle detector. This keeps start-up fast and predictable while
localization, planning and control are brought up, and it is the first thing to change
before any unsupervised use.

# System Architecture

Two computers on one 100 Mbit/s LAN. The master runs Autoware and most sensors; the orin
runs the ZED X camera and the CAN vehicle interface. Each runs its ROS 2 stack in its own
DDS domain bound to the loopback interface, and a bridge node on each side copies only
the listed topics across a third domain on the LAN.

```mermaid
flowchart LR
  subgraph MASTER["master: Advantech AFE-R750 (Jetson AGX Orin)"]
    AW["Autoware: localization, planning, control"]
    B1["link bridge"]
  end
  subgraph ORIN["orin: Jetson AGX Orin developer kit"]
    VI["vehicle interface (CAN)"]
    ZD["ZED X driver"]
    B2["link bridge"]
  end
  VLP["Velodyne VLP-32C"] --> AW
  FAL["Seyond Falcon"] --> AW
  CAM["3 GMSL cameras"] --> AW
  GNSS["u-blox ZED-F9P + NTRIP"] --> AW
  AW <--> B1
  B1 <-->|"LAN, link domain: commands, vehicle status, ZED IMU"| B2
  B2 <--> VI
  B2 <--> ZD
  ZED["ZED X camera + IMU"] --> ZD
  VI <-->|"CAN 500 kbit/s"| VCU["Turing Drive VCU: motor, steering, brake"]
```

The split was a measured fix, not a style choice. With both machines in one DDS domain on
the LAN, the master's LiDAR clouds were multicast onto the wire because each had two
readers on the master (the preprocessor and the recorder): in a simulation with the real
stack, the master-to-orin direction ran at 12.1 MB/s, the 100 Mbit/s ceiling, with the orin
subscribed to none of it. After the split, measured on the vehicle on 2026-09-22 with both
machines up, the link carried 1.2 Mbit/s in the worst second, about 1 % of its capacity
([measurements](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/research/system/domain-split-link-pressure.md)).
If the link drops, commands stop and the vehicle interface brakes after 500 ms.

# Hardware Configuration

## Chassis

- A production electric cart with a vendor drive-by-wire controller, the Turing Drive VCU.
  It takes speed, steering, brake and turn-signal commands over CAN (500 kbit/s) and reports
  speed, steering and its driving state.
- Wheelbase 2.061 m; steering limit 0.52 rad (30 degrees) to the left. To the right the
  steering stops mechanically at about 22 degrees.

## Sensors

| Sensor | Role on the cart |
|---|---|
| Velodyne VLP-32C, roof | the main localization LiDAR: preprocessed (cropped, motion-corrected, filtered), then joined with the Falcon's points into the combined cloud NDT matches against the map |
| Seyond Falcon, front | forward LiDAR, recorded and joined into the combined cloud raw, without motion correction; its driver gives each point a time since 2026-09-11, so adding it to preprocessing is a launch change |
| 3 TIER IV GMSL cameras (left, right, rear) | recorded as JPEG; for perception later |
| Stereolabs ZED X, front | stereo video recorded as H.264; its built-in IMU is the IMU Autoware uses |
| u-blox ZED-F9P | GNSS, with RTK corrections over NTRIP; seeds localization outdoors |

The vehicle's own wheel speed, from the VCU, feeds the EKF with the IMU's yaw rate.

## Computing Platforms

| Computer | Role |
|---|---|
| Advantech AFE-R750 (Jetson AGX Orin, JetPack 6.2) | master: Autoware, the LiDARs, the GMSL cameras, GNSS |
| Jetson AGX Orin developer kit (JetPack 6.2) | orin: the ZED X and the CAN vehicle interface |

Both run Ubuntu 22.04 and ROS 2 Humble, and hold the same repository: one command
starts the stack on both.

# Software Configuration

- **Autoware 1.5.0 from Debian packages.** Autoware is installed with apt from
  [autoware-localrepo](https://github.com/NEWSLabNTU/autoware-localrepo), a local APT
  repository of Autoware built for Ubuntu 22.04 on x86_64, arm64 servers and JetPack 6.2.
  Only the vehicle's own packages are built from source: the launch files, the sensor kit,
  the vehicle description and interface, and a few drivers.
- **Launch.** One launch package wraps Autoware's own launch files and selects sensors,
  maps and presets through launch arguments. A drive is started from a per-site argument
  file (the indoor loop, the outdoor route), so nobody types a long command at the cart.
- **Localization.** NDT on the combined LiDAR cloud (the VLP-32C preprocessed, the Falcon
  raw) with a CUDA implementation of the scan matcher
  ([cuda_ndt_matcher](https://github.com/NEWSLabNTU/cuda_ndt_matcher)). On a Jetson AGX Orin,
  on Autoware's sample map and bag, it took 30.7 ms per scan against 47.0 ms for Autoware's
  own NDT, and its trajectory stayed within 3.1 cm RMSE of Autoware's (2026-08-30,
  [measurement](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/handover/2026-08-30-cuda-ndt-on-orin.md)).
  Point cloud preprocessing runs on the GPU too.
- **Initialization.** Outdoors from RTK GNSS. Indoors, where there is no GNSS, from a
  retroreflective board on a wall: a detector finds it in the LiDAR's intensity channel and
  gives NDT its first pose
  ([design](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/roadmaps/7-reflective-board-cold-start.md)).
- **Planning for a slow cart.** A planning preset turns off the modules a 5 km/h cart on
  private lanes does not need (avoidance, lane change, crosswalk, traffic lights,
  reversing maneuvers) and widens the stop margins.
- **Vehicle interface.** Written for this VCU in Rust, generated from the vendor's CAN
  database. It brakes when commands stop for 500 ms.

# Testing

- **Simulation first.** Each route has a planning-simulator setup, used to rehearse it
  before the cart drives it, and the cart's own Autoware drives a twin of the NTU campus in
  Isaac Sim.
  See [Testing in a digital twin](../../evaluation-and-testing/simulation/index.md).
- **Record every drive.** Each session records the raw sensor data, the vehicle's reports
  and commands, the CAN bus and the network on both computers under one ID. A recording is
  replayed through the current software to test a change against a real drive
  ([recording guide](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/recording.md)).
- **A written procedure for each supervised run**: roles, checks before the drive, the
  order of engaging, how to stop
  ([control testing guide](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/guides/control_testing.md)).

# Lessons Learned

The things that cost the most time, and what to do instead.

- **Check what the VCU really sends.** After a vendor firmware update the speed report
  changed from km/h to m/s, and our reading came out 3.5-3.8 times too low against NDT
  (2026-11-09). Compare every vehicle signal against an independent measurement on the
  bus, and again after every vendor update
  ([notes](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/research/system/vcu-speed-report.md)).
- **Know your steering limits on both sides.** The cart steers 30 degrees left but stops
  at about 22 degrees right, and the indoor loop is all right turns. Measure both sides and
  plan with the smaller one.
- **Do not trust steering feedback you have not seen move.** The VCU's steering report
  reads zero for every left angle, so Autoware's lateral controller has no feedback on that
  side. Check each vehicle report through its whole range before tuning control on it.
- **Keep the speed floor below every lane limit.** A minimum speed above a lane's limit
  made the cart speed up to the floor, get a braking command, coast, and repeat: stop-and-go
  surging. Lowering the floor below the slowest lane removed it (2026-11-10).
- **NDT needs wheel speed.** Without the vehicle's velocity the EKF has no motion
  estimate and NDT drifts, so the vehicle interface must run, and the VCU be powered,
  whenever localization is being judged, also when only recording.
- **Give each computer its own DDS domain and bridge only what must cross.** See System
  Architecture: one shared domain on a 100 Mbit/s link filled it with data nobody on the
  far side had asked for.
- **Check ceiling clearance indoors.** A board hanging from the ceiling at 2.15 m in the
  basement was missed by an obstacle band that stopped at 2.0 m; the lanes were refitted
  around it.
