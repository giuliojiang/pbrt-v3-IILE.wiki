Welcome to the pbrt-v3-IISPT wiki!

# Quickstart

There are different ways to obtain PBRTv3-IILE:

## 1 - Blender plugin with PBRTv3-IILE included

A blender installable package with all PBRT binaries included.

Tested on Ubuntu linux 64bit

https://github.com/giuliojiang/pbrt-v3-IILE/wiki/Install-Blender-Plugin-with-PBRT-included

## 2 - PBRTv3-IILE only

https://github.com/giuliojiang/pbrt-v3-IILE/wiki/Install-PBRTv3-IILE-only

## 3 - PBRTv3 Blender Exporter Plugin only

Blender exporter only. Compatible with vanilla PBRT.

https://github.com/giuliojiang/pbrt-v3-IILE/wiki/Install-Blender-Exporter-Only

## 4 - From source

https://github.com/giuliojiang/pbrt-v3-IILE/wiki/Compile-From-Source

# Info

## Compatibility

Tested on Ubuntu Linux 18.04 and Blender 2.79.

## Known issues

* You __must__ save your blend project before rendering. This is due to a bug in the Blender OBJ exporter attempting to update the mouse cursor during rendering.
* Camera FOV calculations are not precise in the exporter scene. You'll need some experimentation.

## Notes

In Blender, you can set the `PBRT binaries directory`, which should point point to the directory that contains the `pbrt` and `obj2pbrt` executables. The user-set directory overrides any internal variables and included PBRT distributions.

The exporter is also able to use `pbrt` if it is present in the `PATH`.

## Exporter supported features

### General features

* Film resolution and resolution scale
* Perspective camera
* UV-mapped image textures
* Standard 3D mesh

### Materials

* Matte
* Emission

### Integrators

* Path
* IILE