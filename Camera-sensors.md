There are a lot of different sensor used on these cameras, all of them seem to follow the same pinout. Sensors from X16 based cameras work on BK7252 based PCBs, only TXW sensors failed to be identified by the original BK7252 firmware (maybe they are still electrically compatible, to be tested...). 

Beken SDK have some sensors implemented, but the code for the camera interface is a mess (the whole SDK is a mess, but this part even more). A new camera interface with clear separation of code for managing each sensor is in progress.

All the modules work using DVP interface, that mixes I2C for initialization and control and a parallel interface for sending the pixel data. Each different sensor needs some initialization, mostly consisting on setting register values. 


# GalaxyCore

## VGA (640x480)

### GC0308(C)

### GC0309

### GC0311

### GC0312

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