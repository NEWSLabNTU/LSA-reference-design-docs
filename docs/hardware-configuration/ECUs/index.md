# ECUs

The page lists the ECUs being tested for LSA, which can meet the computation capacity requirement of LSA but does not overprovision the resource requirements.

- [ARM-based ECUs](ARM/index.md): describes the hardware configuration for ARM-based ECUs.
- [x86_64-based ECUs](x86_64/index.md): describes the hardware configuration for x86_64-based ECUs

!!! example "Field example: NTU golf cart"

    The [NTU golf cart](../../get-started/NTU-GolfCart/index.md) runs on two NVIDIA Jetson AGX Orin
    computers (JetPack 6.2): an Advantech AFE-R750 runs Autoware, both LiDARs, three GMSL cameras
    and GNSS; an AGX Orin developer kit runs the ZED X camera and the CAN vehicle interface.
    Autoware 1.5.0 with CUDA point cloud preprocessing and a CUDA NDT scan matcher runs on the one
    Orin, with perception off.

    A second computer brings a network link into the system. Give each computer its own DDS
    domain and bridge only the topics that must cross: on the cart, one shared domain sent LiDAR
    data across the link that the other side never asked for, enough to fill a 100 Mbit/s link
    ([System Architecture](../../get-started/NTU-GolfCart/index.md#system-architecture)).

