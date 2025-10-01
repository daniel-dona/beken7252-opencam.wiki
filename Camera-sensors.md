There are a lot of different sensor used on these cameras, all of them seem to follow the same pinout. Sensors from X16 based cameras work on BK7252 based PCBs, only TXW sensors failed to be identified by the original BK7252 firmware (maybe they are still electrically compatible, to be tested...). 

Beken SDK have some sensors implemented, but the code for the camera interface is a mess (the whole SDK is a mess, but this part even more). A new camera interface with clear separation of code for managing each sensor is in progress.

All the modules work using DVP interface, that mixes I2C for initialization and control and a parallel interface for sending the pixel data. Each different sensor needs some initialization, mostly consisting on setting register values. 

***
# I2C settings summary

Note: I2C addresses provided are not shifted.

| Sensor name | I2C address | Identification method |
| :---------: |:--------:| :-----:|
| GC0307   | `0x21` | `0x00` register must read `0x99` |
| GC0308   | `0x21` | `0x00` register must read `0x9B` |
| GC0310   | `0x21` | `0xF0` register must read `0xA3` and `0xF1` register must read `0x10` |
| GC0311   | `0x33` | `0xF0` register must read `0xBB` |
| GC0312   | `0x21` | `0xF0` register must read `0xB3` and `0xF1` register must read `0x10` |
| GC0328C  | `0x21` | `0xF0` register must read `0x9D` |
| GC0329   | `0x31` | First we need to write `0x16` to register `0xFC`, then `0x00` register must read `0xC0` [1]|
| GC032A   | `0x21` | `0xF0` register must read `0x23` and `0xF1` register must read `0x2A` |
| GC2015   | `0x30` | `0x00` register must read `0x20`, `0x01` register must read `0x05` |
| HI704    | `0x30` | `0x04` register must read `0x96` |
| OV7670   | `0x21` | `0x1C` register must read `0x7F`, `0x1D` register must read `0xA2` |

References:
1. https://github.com/hardkernel/linux/blob/0e658067af67835a625e41e289effc4ee390d62f/drivers/amlogic/media/camera/common/cam_prober.c#L238
2. https://github.com/TinkerBoard/debian_kernel/blob/8bb796b3eff3bc0fcc89406f9f83fd9a224b7526/drivers/soc/rockchip/rk_camera_sensor_info.h#L193 (addr are shifted)


***


# GalaxyCore

## VGA (640x480)

### GC0308(C)

### GC0309

### GC0311
Seems to be common on some A9 cameras based on Beken chip.
Implementation references:
* https://github.com/andr3jx/MTK6577/blob/095200ac563060d63991b084474fcda4808ab5d6/mediatek/custom/common/hal/imgsensor/gc0311_yuv/camera_sensor_para_gc0311_yuv.h
* https://github.com/goldfish07/android_hardware_sprd/blob/0f09e5f536e562dcfdbc05a357510d4fbc141f3d/libcamera/scx15/sensor/sensor_gc0311.c
* https://github.com/FOSSEE/FOSSEE-netbook-kernel-source/blob/4d0f5f9be09dcaa5d67640fbd92b9b02041a3ad5/drivers/media/video/wmt_v4l2/sensors/gc0311/gc0311.c
* https://github.com/cherryding1/RDA8955_W17.44_IDH/blob/b2b6287e8fa9a9f49b679a357b49beb1c31d821c/soft/platform/edrv/camd/gc0311/src/drv_camera_gc0311.c


### GC0312

https://max.book118.com/html/2023/1108/5120201032011004.shtm

### GC0328(C)

### GC0329

## UXGA (2MP)

### GC2145

# OmniVision

## VGA

### OV7675

# SuperPix

## VGA

### SP0718

### SP0A19

### SP0A28

### SP0A38

# Hynix

## VGA

### HI-704