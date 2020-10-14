## CPU



## Primary Memory (RAM)



## Secondary Memory (Disks)



## How to verify graphics card models on Linux

Run the following command to verify the graphics card models:

```bash
$ lspci -k | grep -A 2 -E "(VGA|3D)"
00:02.0 VGA compatible controller: Intel Corporation HD Graphics P630 (rev 04)
        Subsystem: Lenovo HD Graphics P630
        Kernel driver in use: i915
--
01:00.0 3D controller: NVIDIA Corporation GM206GLM [Quadro M2200 Mobile] (rev a1)
        Subsystem: Lenovo GM206GLM [Quadro M2200 Mobile]
        Kernel driver in use: nvidia
```

> Note: this will also tell you the Kernel driver currently being used.
