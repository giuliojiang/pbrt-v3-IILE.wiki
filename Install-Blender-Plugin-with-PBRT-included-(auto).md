# Prerequisites

Use the script to install libraries, miniconda, and pytorch

```
wget -O pbrtinstall.py https://github.com/giuliojiang/pbrt-v3-IISPT/raw/master/tools/autoinstallrequirements.py
sudo python3 pbrtinstall.py
```

# Install Blender plugin

Download the latest `pbrtExporterWithIile.zip` from [Releases](https://github.com/giuliojiang/pbrt-v3-IISPT/releases).

In Blender, File -> User Preferences -> Add-ons select `Install Add-on from File...` and choose the file you downloaded. Tick the box to enable the exporter.