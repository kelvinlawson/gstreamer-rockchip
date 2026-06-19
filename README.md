# gstreamer-rockchip

Hardware-accelerated GStreamer plugins for Rockchip SoCs (RK3588 and friends):
the MPP video decode/encode and RGA convert elements - `mppvideodec`,
`mpph264enc`, `mpph265enc`, `mppjpegdec`, and so on.

This is a downstream fork of JeffyCN's `gstreamer-rockchip`
(https://github.com/JeffyCN/mirrors, `gstreamer-rockchip` branch).

Removes commit `ec14edc` ("mppdec: Refactor a bit") that introduced regressions
(memory leak and JPEG stall), and adds other improvements.

## Building

```
meson setup builddir --prefix=/opt/gst -Dbuildtype=release
ninja -C builddir
sudo ninja -C builddir install
```

Requires the Rockchip MPP and RGA dev headers (`librockchip-mpp-dev`,
`librga-dev`).
