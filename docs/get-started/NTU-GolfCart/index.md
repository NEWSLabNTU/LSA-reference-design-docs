# Overview

The NTU golf cart is a full-size electric utility cart, adapted at National Taiwan
University as a research prototype for supervised autonomous driving with Autoware. It has
driven supervised autonomous laps indoors, in a parking basement, and is starting
supervised runs on campus roads. It combines a production cart and its vendor's
drive-by-wire controller with two NVIDIA Jetson AGX Orin computers, two LiDARs, cameras, an
RTK GNSS receiver, and Autoware installed from Debian packages.

This page describes the hardware and software configuration as a reference for similar
builds. It is not a step-by-step guide; the [project repository](https://github.com/NEWSLabNTU/2026-ntu-lsa)
has the setup and operating guides. The drives and measurements below were made on
Autoware 1.5.0; the project moved to Autoware 2.1.0 in December 2026.

<div style="display: flex; flex-wrap: wrap; gap: 0.8em; align-items: flex-start;">
  <!-- flex-grow is each photo's width at a common height, so both show at the same height -->
  <figure style="flex: 1424 1 0; min-width: 260px; margin: 0;">
    <img src="images/ntu-golfcart.webp" alt="The NTU golf cart, June 2026: VLP-32C LiDAR on the roof rack, Seyond Falcon LiDAR and ZED X stereo camera on the front mount, equipment boxes behind the seat" style="width: 100%;">
    <figcaption>Parked, June 2026: VLP-32C on the roof rack; Seyond Falcon and ZED X on the front mount</figcaption>
  </figure>
  <figure style="flex: 1880 1 0; min-width: 260px; margin: 0;">
    <img src="images/ntu-golfcart-campus.webp" alt="The cart on an NTU campus road, August 2026, with its safety driver" style="width: 100%;">
    <figcaption>On an NTU campus road, August 2026, with its safety driver</figcaption>
  </figure>
</div>

# Design Overview

The other example designs show two radar charts scored against the
[Metrics Page](https://autowarefoundation.github.io/autoware-documentation/main/reference-design/metrics/).
The scores for this design are not yet reviewed, so the charts are left out for now.

# Who should read

Anyone building a full-size, low-speed autonomous vehicle for a campus, a park or a
private site who wants to see one whole build: what was chosen, how the parts fit
together, and what was measured.

# References and Resources

- Project repository, with the setup, operating and recording guides:
  [NEWSLabNTU/2026-ntu-lsa](https://github.com/NEWSLabNTU/2026-ntu-lsa)
- Hardware, both computers and every link:
  [docs/hardware.md](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4f031bf/docs/hardware.md)
- Procedure for a supervised run: roles, checks, engaging and stopping:
  [control testing guide](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4f031bf/docs/guides/control_testing.md)
- Autoware as Debian packages for x86_64, arm64 and Jetson (community packages, not
  released by the Autoware Foundation):
  [autoware-localrepo](https://github.com/NEWSLabNTU/autoware-localrepo)
- CUDA NDT scan matcher: [cuda_ndt_matcher](https://github.com/NEWSLabNTU/cuda_ndt_matcher)

Links into the project repository point to the revision current when this page was
written (December 2026), so each figure stays next to its source.

# Contributors

NEWSLab, National Taiwan University.

# Targeted Use Cases

- **Indoor loop in a parking basement.** A clockwise loop around the Ming-Da building's
  basement level, with no GNSS. The first complete supervised autonomous lap was driven on
  2026-11-10.
- **Campus roads.** A first route on NTU campus roads, mapped and prepared for supervised
  runs that start from an RTK GNSS position.

# ODD

| | Indoor | Outdoor |
|---|---|---|
| Environment | parking basement, lanes 1.5-2.5 m wide, low ceiling fixtures | campus roads shared with pedestrians, bicycles and cars |
| Speed | lane limits 1.39 m/s (5 km/h), 0.83 m/s (3 km/h) in a narrow lane | starts at 1.5 m/s (5.4 km/h); the operator can raise it up to the vehicle's 2.5 m/s (9 km/h) limit |
| Localization | NDT (Normal Distributions Transform) scan matching on a LiDAR map, seeded from a retroreflective board | NDT on a LiDAR map, seeded from RTK GNSS |
| Map | point cloud map and Lanelet2 lanes fitted to driven laps | point cloud map and Lanelet2 lanes in MGRS (military grid) coordinates |

The vehicle interface clamps every speed command between 0.8 m/s (2.9 km/h, so the cart
cannot crawl) and 2.5 m/s (9 km/h).

With perception off, the outdoor runs cover only a small supervised part of the
[campus ODD](../../odd-definition/outdoor/index.md): following a mapped lane. Its scenarios
that need the vehicle to detect other road users, pedestrians or stop lines are out of
scope.

# Automation Level

Supervised. Every autonomous run has two people:

- **A safety driver** in the driver's seat, hands near the wheel and foot near the brake.
  Only the driver can put the cart in autonomous mode: brake held, then the AUTO button on
  the dashboard. Nothing sent over CAN changes the mode, so Autoware cannot take control by
  itself, and its own disengage does not leave AUTO; the driver does that the same way.
- **An operator** at the main computer, who starts the software, engages Autoware and
  watches its state.

Perception is off: Autoware's planners get an empty occupancy grid and an empty obstacle
cloud, so the cart does not stop for people or objects by itself. The safety driver is the
obstacle detector, which is why no run is unsupervised.

## Stopping

| Situation | What stops the cart |
|---|---|
| Anything unexpected | The driver brakes or steers. Taking any control back ends the VCU's autonomous control, and the vehicle interface stops commanding. |
| The driver cannot reach the controls | The physical emergency stop, checked before every drive. |
| The operator sees a problem | A software emergency stop, which holds until released. |
| Commands stop arriving | The vehicle interface brakes after 500 ms without commands. |
| The main computer disappears | The vehicle computer stops its own software after about 42 s. |

**Known limit:** the VCU does not brake below a deceleration of 1.2 m/s², so Autoware's
gentle stops, including its comfortable-stop emergency maneuver, may coast. The braking
force of the 500 ms watchdog has not been measured.

# System Architecture

Two computers on one LAN. The main computer (the Advantech) runs Autoware and most sensors;
the vehicle computer (the developer kit) runs the ZED X camera and the CAN vehicle
interface. Each runs its ROS 2 software in its own DDS domain, kept on the computer itself,
and a bridge node on each side copies only a listed set of topics through a third domain on
the LAN: today the vehicle commands and reports, and the ZED's IMU
([how the two computers work together](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4f031bf/docs/multi-machine.md)).
The main computer serves the time to the vehicle computer over the LAN (chrony).

{% raw %}
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 50}}}%%
flowchart TB
  subgraph SENS["sensors"]
    CAM[/"3 GMSL cameras"/]
    VLP[/"Velodyne VLP-32C"/]
    FAL[/"Seyond Falcon"/]
    GNSS[/"u-blox ZED-F9P<br/>RTK over NTRIP"/]
    ZED[/"ZED X camera + IMU"/]
  end
  subgraph MAIN["main computer: Advantech AFE-R750 (Jetson AGX Orin)"]
    REC("recorder")
    PS("perception stand-ins<br/>empty grid + cloud")
    SEN("sensing<br/>preprocess + concatenate")
    LOC("localization<br/>NDT + EKF")
    PLN("planning")
    CTL("control")
    B1{{"link bridge"}}
  end
  subgraph VEH["vehicle computer: Jetson AGX Orin developer kit"]
    ZD("ZED X driver")
    B2{{"link bridge"}}
    VI("vehicle interface")
  end
  VCU[["Turing Drive VCU<br/>motor, steering, brake"]]

  CAM --> REC
  VLP --> SEN
  FAL --> SEN
  SEN --> LOC
  GNSS -->|initial pose| LOC
  LOC --> PLN --> CTL
  PS -.-> PLN
  CTL -->|commands| B1
  B1 -->|"velocity, IMU"| LOC
  B2 <==>|"LAN, link domain"| B1
  ZED --> ZD -->|IMU| B2
  B2 --> VI
  VI -->|status| B2
  VI <-->|"CAN 500 kbit/s"| VCU

  classDef sensor fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  classDef node fill:#f1f8e9,stroke:#558b2f,color:#1b5e20
  classDef stub fill:#fafafa,stroke:#9e9e9e,stroke-dasharray:4 3,color:#616161
  classDef bridge fill:#fff3e0,stroke:#ef6c00,color:#e65100
  classDef hw fill:#eceff1,stroke:#455a64,color:#263238
  classDef box fill:none,stroke:#90a4ae
  classDef group fill:none,stroke:#90caf9,stroke-dasharray:6 4
  class VLP,FAL,GNSS,CAM,ZED sensor
  class SEN,LOC,PLN,CTL,REC,ZD,VI node
  class PS stub
  class B1,B2 bridge
  class VCU hw
  class MAIN,VEH box
  class SENS group
```
{% endraw %}

Slanted boxes are sensors, grouped in the dashed outline; rounded boxes are software, hexagons are the link bridges, and the
double-edged box is the vehicle's own controller. The dashed box feeds the planners empty
perception output. Cameras are recorded but not used while perception is off.

The domain split came from a measurement. With both computers in one DDS domain on the LAN,
the main computer's LiDAR clouds went onto the network whether or not the other side
subscribed: CycloneDDS sends a topic as multicast once it has two readers, and each cloud
had two on the main computer (the preprocessor and the recorder). In a simulation with the
real software, they filled the link. After the split, measured on the vehicle on 2026-09-22,
only the bridged topics crossed
([measurements](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4f031bf/docs/research/system/domain-split-link-pressure.md)).
That measurement predates the move of the vehicle interface to the vehicle computer; the
command and status traffic it added has not been measured.

# Hardware Configuration

## Chassis

- A production electric cart with a vendor drive-by-wire controller, the Turing Drive VCU
  (vehicle control unit). It takes speed, steering and brake commands over CAN
  (500 kbit/s) and reports speed, steering and its driving state.
- Known VCU limits: the steering report reads zero for every left angle, so Autoware's
  steering controller has no feedback on that side; the speed report carries no sign; and
  whether the VCU acts on turn-signal commands is not yet verified. After a vendor update
  the speed signals changed units without notice
  ([notes](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4f031bf/docs/research/system/vcu-speed-report.md)),
  so check each signal against an independent measurement.
- Wheelbase 2.061 m. The steering reaches 30 degrees to the left but stops mechanically at
  about 22 degrees to the right, so right turns are wider; the indoor loop, all right
  turns, was laid out for it.

## Sensors

| Sensor | Role on the cart |
|---|---|
| Velodyne VLP-32C, roof | the main localization LiDAR: cropped, corrected for the cart's motion and filtered, then joined with the Falcon's points into the combined cloud that NDT matches against the map |
| Seyond Falcon, front | forward LiDAR; its points join the combined cloud without motion correction, so they enter NDT's input as they are |
| 3 TIER IV GMSL cameras (left, right, rear) | recorded; for perception later |
| Stereolabs ZED X, front | stereo video recorded; its built-in IMU is the IMU Autoware uses |
| u-blox ZED-F9P | GNSS with RTK corrections over NTRIP; seeds localization outdoors |

An EKF (extended Kalman filter) combines NDT's pose with the cart's wheel speed, reported
by the VCU, and the IMU's yaw rate.

## Computing Platforms

| Computer | Role |
|---|---|
| Advantech AFE-R750 (Jetson AGX Orin, JetPack 6.2) | main computer: Autoware, the LiDARs, the GMSL cameras, GNSS |
| Jetson AGX Orin developer kit (JetPack 6.2) | vehicle computer: the ZED X and the CAN vehicle interface |

Both run Ubuntu 22.04 and ROS 2 Humble and hold the same repository; one command starts
the software on both. With perception off, all of Autoware, including GPU point cloud
preprocessing and the CUDA NDT scan matcher, runs on the main computer's Orin.

# Software Configuration

- **Autoware from Debian packages.** Autoware is installed with apt from
  [autoware-localrepo](https://github.com/NEWSLabNTU/autoware-localrepo), a local APT
  repository of Autoware (1.5.0 to 2.1.0) for Ubuntu 22.04 on x86_64, arm64 servers and
  JetPack 6.2, with GPU-free builds. It is maintained by NEWSLab, not released by the
  Autoware Foundation. Each version installs under `/opt/autoware/<version>`, so versions
  can sit side by side. Only the vehicle's own packages are built from source: the launch
  files, the sensor kit, the vehicle description and interface, and a few drivers.
- **Launch.** One launch package wraps Autoware's own launch files and selects sensors,
  maps and presets through launch arguments. A drive starts from a per-site argument file
  (the indoor loop, the campus route).
- **Localization.** NDT on the combined LiDAR cloud with a CUDA implementation of the scan
  matcher ([cuda_ndt_matcher](https://github.com/NEWSLabNTU/cuda_ndt_matcher)); point cloud
  preprocessing runs on the GPU too. Timing is under [Results](#results).
- **Initialization.** Outdoors from RTK GNSS. Indoors, where there is no GNSS, from a
  retroreflective board on a wall: a detector finds it in the LiDAR's intensity channel and
  gives NDT its first pose
  ([design](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/roadmaps/7-reflective-board-cold-start.md)).
- **Planning for a slow cart.** One planning preset, used indoors and outdoors, turns off
  the avoidance, lane change, crosswalk, traffic light and intersection modules and all
  reversing maneuvers, caps the planned speed at 2.5 m/s, and keeps 3.5 m stop margins.
- **Perception stand-ins.** With perception off, a small node publishes the empty grid and
  cloud the planners wait for; without them no trajectory is planned.
- **Vehicle interface.** Written for this VCU in Rust, with CAN bindings generated from the
  vendor's CAN database. It enforces the speed limits above and brakes when commands stop.

# Testing

- **Simulation first.** Each route has a setup in Autoware's planning simulator, used to
  rehearse it before the cart drives it.
- **Record every drive.** Each session records the raw sensor data, the vehicle's reports
  and commands, the CAN bus and the network traffic on both computers under one ID. A
  recording is replayed through the current software to test a change against a real drive
  ([recording guide](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4f031bf/docs/recording.md)).
- **A written procedure for each supervised run**: roles, checks before the drive, the
  order of engaging, how to stop
  ([control testing guide](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4f031bf/docs/guides/control_testing.md)).

## Results

The first two results come from replays, not from the cart driving.

- **Localization speed.** On a Jetson AGX Orin, replaying Autoware's sample map and bag at
  normal speed, the CUDA NDT scan matcher took 30.7 ms per scan against 47.0 ms for
  Autoware's NDT, and the two trajectories were 3.1 cm RMSE (root mean square error) apart
  (2026-08-30,
  [measurement](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/handover/2026-08-30-cuda-ndt-on-orin.md)).
- **Preprocessing on the GPU** did not increase the scatter of NDT's pose: replaying a
  campus drive of about 600 m on an x86_64 desktop, the 95th percentile was 0.035 m with
  GPU preprocessing and 0.038 m on the CPU (2026-08-30,
  [measurement](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/handover/2026-08-30-cuda-pipeline-to-orin.md)).
- **Driving.** The first complete supervised autonomous lap of the indoor loop, on
  2026-11-10, with a safety driver aboard and perception off. The driver reported that the
  lane speed limits held
  ([record](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/handover/2026-11-10-mingda-loop-and-stereo.md)).

# Reusing this design

What carries over to another vehicle: installing Autoware from Debian packages, the launch
wrapper and per-site argument files, the two-computer split with a topic bridge, the
board-based start without GNSS, and the recording and replay workflow. What does not: the
vehicle interface, which is written for this VCU and generated from the vendor's
proprietary CAN database, and the vehicle's calibration. The project repository's setup
guide ([docs/setup.md](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4f031bf/docs/setup.md))
is the place to start.
