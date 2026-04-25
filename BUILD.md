# Building libcamera

## Prerequisites

Install required dependencies (Debian/Ubuntu):

```bash
# Build tools
sudo apt-get install -y meson ninja-build pkg-config

# Core (required)
sudo apt-get install -y libyaml-dev python3-yaml python3-ply python3-jinja2

# IPA module signing (recommended — avoids extra IPC overhead at runtime)
sudo apt-get install -y libgnutls28-dev openssl

# Debugging (optional)
sudo apt-get install -y libdw-dev libunwind-dev

# Hotplug support (optional)
sudo apt-get install -y libudev-dev

# GStreamer plugin (optional)
sudo apt-get install -y libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev

# cam test utility (optional)
sudo apt-get install -y libevent-dev libdrm-dev libjpeg-dev libsdl2-dev libtiff-dev

# Python bindings (optional)
sudo apt-get install -y libpython3-dev pybind11-dev
```

## Configure

From the repo root, run meson to configure the build. For Raspberry Pi targets:

```bash
meson setup build \
  -Dpipelines=rpi/vc4,rpi/pisp \
  -Dipas=rpi/vc4,rpi/pisp
```

For a default build (auto-detects pipelines for the current platform):

```bash
meson setup build
```

To see all available options:

```bash
meson configure build
# or, before configuring:
cat meson_options.txt
```

## Build

```bash
ninja -C build
```

## Install

```bash
sudo ninja -C build install
```

## Verify

List detected cameras:

```bash
build/src/apps/cam/cam -l
```

Capture 10 frames from the first camera:

```bash
build/src/apps/cam/cam -c 1 --capture=10 --file
```

Enable verbose debug logging:

```bash
LIBCAMERA_LOG_LEVELS=*:DEBUG build/src/apps/cam/cam -l
```

## GStreamer (if built)

Launch a devenv shell with `GST_PLUGIN_PATH` set:

```bash
meson devenv -C build
```
