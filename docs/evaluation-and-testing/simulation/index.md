# Testing in a Digital Twin

A low-speed vehicle usually serves one site: a campus, a park, a basement. Testing it in a
simulated copy of that site, a digital twin, lets you drive its real routes with its real
maps and its own Autoware configuration before anyone sits in the vehicle, and replay the
awkward situations (a pedestrian stepping out, a car blocking the lane) as often as you
like without staging them.

This page explains what a twin gives you, how one was built for the
[NTU golf cart](../../get-started/NTU-GolfCart/index.md), and the open-source tools you can
use to build your own.

## What a twin is for

- **Routes and maps.** The vehicle drives the same Lanelet2 routes and point cloud map it
  uses on site, so map errors (a lane too narrow, a goal the planner cannot reach, a
  lanelet that ends in the wrong place) show up at a desk.
- **The whole stack, on simulated sensors.** The simulator renders the vehicle's LiDARs,
  cameras, IMU and GNSS, and Autoware runs its own localization, planning and control on
  them, as on the vehicle. This tests more than Autoware's planning simulator, which skips
  sensing and localization.
- **Scenarios with a verdict.** A scenario places other road users, triggers their
  actions, and ends with pass or fail, so a change can be checked against the same set of
  situations every time.

It does not replace driving: simulated sensors are cleaner than real ones, the
simulator's vehicle is not your vehicle's drivetrain, and the vehicle's controller and
actuators are not in the loop.

## The NTU twin

One source, two simulators. The twin starts from a mobile mapping scan of the campus and
the Autoware maps of its routes. One set of processing stages turns these into the
twin's artifacts, and each simulator gets its own export of that set: a
map for [CARLA](https://carla.org/) 0.9.16 and a world for
[NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim). Neither world is converted from
the other, so a route that passes in one simulator and fails in the other points at the
simulator, not at two different maps.

The twin was proven over 116 legs of two campus routes driven by Autoware on a simulated
passenger car. Then the golf cart itself took the car's place in Isaac Sim:

- **Its body**, a low-poly model from photos of the cart, sized to its vehicle description.
- **Its sensor rig**, at the poses in the cart's calibration: the VLP-32C as an RTX LiDAR
  with the VLP-32C's channel elevations, the Seyond Falcon as a solid-state pattern, an
  IMU in the simulated body, and the u-blox receiver as a fixed RTK solution. Topic names are
  those of the real drivers. The ZED X camera is left out for now: at its full resolution it
  slowed the simulation to a tenth of real time.
- **Its own Autoware launch**, the one the vehicle runs, with the drivers off and the
  simulator's clock.

On the first route, with Autoware initializing itself from the simulated GNSS and no one at
the keyboard, the cart drove to its goal in 65.8 s and stopped 0.76 m from it (November 2026,
[record](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/roadmaps/10-isaac-twin-demo.md)).
One script brings up Isaac Sim, the bridge, the cart's Autoware and RViz, and runs a free
drive, a route or a scenario
([guide](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/main/docs/guides/isaac_twin_demo.md)).

The NTU twin itself is not released. The tools below are.

## Tools

| Tool | What it does |
|---|---|
| [scensim](https://github.com/NEWSLabNTU/scensim) | Runs [OpenSCENARIO](https://www.asam.net/standards/detail/openscenario/) scenarios with Autoware (or another autopilot) on CARLA or Isaac Sim; [scenario_simulator_v2](https://github.com/tier4/scenario_simulator_v2) executes the scenario and returns the verdict |
| [autoware_carla_bridge](https://github.com/NEWSLabNTU/autoware_carla_bridge) | An Autoware vehicle in CARLA: its sensors, its status and Autoware's control |
| [autoware_isaac_bridge](https://github.com/NEWSLabNTU/autoware_isaac_bridge) | The same for Isaac Sim: a PhysX vehicle and its sensors, generated from one vehicle specification |

## Building a twin of your own site

1. **Scan the site** with a mobile mapping system, or start from the point cloud map you
   localize against.
2. **Build the Autoware maps** of the routes you will drive: the point cloud map and the
   Lanelet2 map, in the same frame as the scan.
3. **Describe your vehicle once**: dimensions, mass, wheels, steering limits, and each
   sensor's pose and model, taken from your calibration files. The bridges generate the
   simulator's vehicle from this description.
4. **Drive your routes**, first free, then as scenarios with the situations your ODD
   names. The [campus ODD](../../odd-definition/outdoor/index.md) of these guidelines lists
   scenarios such as an NPC approaching in the ego's lane.
5. **Keep it current.** When the site changes (new parking, a construction fence), rebuild
   the world from the same source for every simulator you use.

Plan for the hardware: Isaac Sim needs an RTX GPU, and both simulators slow down with the
host. On a shared server, another job's load once dropped the NTU twin to 0.2 times real
time, so check the load before trusting a timing.
