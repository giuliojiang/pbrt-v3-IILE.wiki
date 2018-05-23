# Prerequisites

Install `libgconf-2-4`

```
sudo apt update
sudo apt-get install libgconf-2-4
```

Install Miniconda from https://conda.io/miniconda.html

Install PyTorch

```
conda install pytorch-cpu torchvision-cpu -c pytorch
```

Install scikit-image

```
conda install scikit-image
```

# Install Blender plugin

Download the latest `pbrtExporterWithIile.zip` from [Releases](https://github.com/giuliojiang/pbrt-v3-IISPT/releases).

In Blender, File -> User Preferences -> Add-ons select `Install Add-on from File...` and choose the file you downloaded. Tick the box to enable the exporter.