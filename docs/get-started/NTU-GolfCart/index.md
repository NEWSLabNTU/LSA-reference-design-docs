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

<div style="display: flex; gap: 0.8em; align-items: flex-start;">
  <figure style="flex: 1424 1 0; min-width: 0; margin: 0;">
    <img src="images/ntu-golfcart.webp" alt="The NTU golf cart, June 2026: VLP-32C LiDAR on the roof rack, Seyond Falcon LiDAR and ZED X stereo camera on the front mount, equipment boxes behind the seat" style="width: 100%;">
    <figcaption>Parked, June 2026: VLP-32C on the roof rack; Seyond Falcon and ZED X on the front mount</figcaption>
  </figure>
  <figure style="flex: 1880 1 0; min-width: 0; margin: 0;">
    <img src="images/ntu-golfcart-campus.webp" alt="The cart on an NTU campus road, August 2026, with its safety driver" style="width: 100%;">
    <figcaption>On an NTU campus road, August 2026, with its safety driver</figcaption>
  </figure>
</div>

# Who should read

Anyone building a full-size, low-speed autonomous vehicle for a campus, a park or a
private site who wants to see one whole build: what was chosen, how the parts fit
together, and what was measured.

# References and Resources

- Project repository, with the setup, operating and recording guides:
  [NEWSLabNTU/2026-ntu-lsa](https://github.com/NEWSLabNTU/2026-ntu-lsa)
- Hardware, both computers and every link:
  [docs/hardware.md](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/hardware.md)
- Autoware as Debian packages for x86_64, arm64 and Jetson:
  [autoware-localrepo](https://github.com/NEWSLabNTU/autoware-localrepo)
- CUDA NDT scan matcher:
  [cuda_ndt_matcher](https://github.com/NEWSLabNTU/cuda_ndt_matcher)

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

Two computers on one LAN. The master runs Autoware and most sensors; the orin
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
stack, they filled the link with the orin subscribed to none of it. After the split,
measured on the vehicle on 2026-09-22 with both machines up, only the bridged topics
crossed: the ZED IMU and its transform, and the camera information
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
starts the stack on both. With perception off, the whole Autoware stack, including CUDA
point cloud preprocessing and the CUDA NDT scan matcher, runs on the Advantech's Orin.

# Software Configuration

- **Autoware 1.5.0 from Debian packages.** Autoware is installed with apt from
  [autoware-localrepo](https://github.com/NEWSLabNTU/autoware-localrepo), a local APT
  repository of Autoware (1.5.0 to 2.1.0) for Ubuntu 22.04 on x86_64, arm64 servers and
  JetPack 6.2, with GPU-free builds. It is maintained by NEWSLab, not released by the
  Autoware Foundation. Each version installs under `/opt/autoware/<version>`, so versions
  can sit side by side. Only the vehicle's own packages are built from source: the launch
  files, the sensor kit, the vehicle description and interface, and a few drivers.
- **Launch.** One launch package wraps Autoware's own launch files and selects sensors,
  maps and presets through launch arguments. A drive is started from a per-site argument
  file (the indoor loop, the outdoor route), so nobody types a long command at the cart.
- **Localization.** NDT on the combined LiDAR cloud (the VLP-32C preprocessed, the Falcon
  raw) with a CUDA implementation of the scan matcher
  ([cuda_ndt_matcher](https://github.com/NEWSLabNTU/cuda_ndt_matcher)); its timing is under
  [Results](#results).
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
- **Record every drive.** Each session records the raw sensor data, the vehicle's reports
  and commands, the CAN bus and the network on both computers under one ID. A recording is
  replayed through the current software to test a change against a real drive
  ([recording guide](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/recording.md)).
- **A written procedure for each supervised run**: roles, checks before the drive, the
  order of engaging, how to stop
  ([control testing guide](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/guides/control_testing.md)).

## Results

- **Localization speed.** On a Jetson AGX Orin, on Autoware's sample map and bag, the CUDA
  NDT scan matcher took 30.7 ms per scan against 47.0 ms for Autoware's NDT, with the two
  trajectories 3.1 cm RMSE apart (2026-08-30,
  [measurement](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/handover/2026-08-30-cuda-ndt-on-orin.md)).
- **Preprocessing on the GPU** did not cost accuracy: replaying a campus drive of about
  600 m on an x86_64 desktop, the NDT pose scattered 0.035 m (95th percentile) with CUDA
  preprocessing against 0.038 m on the CPU (2026-08-30,
  [measurement](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/handover/2026-08-30-cuda-pipeline-to-orin.md)).
- **Driving.** The first complete supervised autonomous lap of the indoor loop was driven on
  2026-11-10, holding the lane speed limits (5 km/h, 3 km/h in a narrow lane), with a safety
  driver aboard and perception off.
