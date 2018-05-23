Download the latest `pbrtExporter.zip` from https://github.com/giuliojiang/pbrt-v3-IISPT/releases

In Blender, File -> User Preferences -> Add-ons select `Install Add-on from File...` and choose the file you downloaded. Tick the box to enable the exporter.

If `pbrt` and `obj2pbrt` are in your `PATH`, you are good to go.

Otherwise, after selecting the PBRT IILE Renderer from the available rendering engines, you need to set in Render Options panel the path that contains the `pbrt` and `obj2pbrt` executables.

![](https://farm1.staticflickr.com/963/41583140604_c69664a82d_o.png)

![](https://farm1.staticflickr.com/960/27435630947_0b6f7ebdbe_o.png)

The exporter should work with a standard PBRTv3 distribution with its supported integrators. `IILE` integrator and the IILE GUI will only work when used with PBRTv3-IILE.