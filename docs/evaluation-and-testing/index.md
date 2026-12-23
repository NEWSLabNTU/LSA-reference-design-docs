# Evaluation and Testing

(To be completed)

!!! example "Field example: NTU golf cart"

    From the [NTU golf cart](../get-started/NTU-GolfCart/index.md):

    - **Localization.** On a Jetson AGX Orin, on Autoware's sample map and bag, the CUDA NDT scan matcher took 30.7 ms
      per scan against 47.0 ms for Autoware's NDT, with the two trajectories 3.1 cm RMSE apart
      (2026-08-30,
      [measurement](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/handover/2026-08-30-cuda-ndt-on-orin.md)).
    - **Preprocessing on the GPU** did not cost accuracy: replaying a campus drive of about
      600 m on an x86_64 desktop, the NDT pose scattered 0.035 m (95th percentile) with CUDA
      preprocessing against 0.038 m on the CPU (2026-08-30,
      [measurement](https://github.com/NEWSLabNTU/2026-ntu-lsa/blob/4d453de/docs/handover/2026-08-30-cuda-pipeline-to-orin.md)).
    - **Driving.** The first complete supervised autonomous lap of the indoor loop was driven on
      2026-11-10, holding the lane speed limits (5 km/h, 3 km/h in a narrow lane), with a safety
      driver aboard and perception off.

    Before the vehicle, the routes run in simulation: see [Testing in a digital twin](simulation/index.md).


## Expected Performance Metrics for ARM-based ECUs

| Component | AGX Orin | Xavier | Orin Nano |
|-----------|----------|---------|-----------|
| LiDAR Detection | 10 Hz | 8 Hz | 5 Hz |
| Camera Detection | 20 Hz | 15 Hz | 10 Hz |
| Planning | 10 Hz | 10 Hz | 8 Hz |
| Control | 50 Hz | 50 Hz | 50 Hz |
| Power Usage | 40W | 25W | 12W |

## Expected Performance Metrics for X86-based ECUs

| Component | Target FPS | CPU Usage | GPU Usage | Latency |
|-----------|------------|-----------|-----------|---------|
| LiDAR Detection | 10 Hz | 20-30% | 40-60% | <100ms |
| Camera Detection | 15 Hz | 15-25% | 50-70% | <80ms |
| Planning | 10 Hz | 30-40% | N/A | <50ms |
| Control | 50 Hz | 10-15% | N/A | <20ms |

### AdvanTech X86-based ECU

| Component | Target FPS | CPU Usage | GPU Usage | Latency |
|-----------|------------|-----------|-----------|---------|
| LiDAR Detection | 10 Hz | 15-25% | N/A | <150ms |
| Camera Detection | 10 Hz | 5-10% | N/A | <80ms |
| Planning | 10 Hz | 30-45% | N/A | <75ms |
| Control | 20 Hz | 10-25% | N/A | <40ms |

*LiDAR:Use 3D LiDAR Sensor.
*Camera:Use USB camera, resolution is 1280x720.
### vecow X86-based ECU

