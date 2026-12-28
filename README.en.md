<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-couleur.svg" alt="Institut du Numérique Responsable" width="300">
  </picture>
</p>

🇫🇷 [Lire en français](README.md)

# BW Camera

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#license)
[![Language: C](https://img.shields.io/badge/language-C-555555.svg)](bw_camera.c)
[![Platform: Linux](https://img.shields.io/badge/platform-Linux-yellow.svg)](#prerequisites)

**Reduce the environmental footprint of video conferencing without turning off the camera.**

Converts any Linux webcam into a black-and-white virtual camera via
**V4L2 loopback**, compatible with Teams, Chrome, Zoom, OBS and any
V4L2/WebRTC consumer.

Project page: [institut-du-numerique-responsable.github.io/bw_camera](https://institut-du-numerique-responsable.github.io/bw_camera/)

## Why this project

Video conferencing is one of the most bandwidth- and energy-hungry digital
uses on a workstation: the video stream accounts for by far the largest share
of the data exchanged, compared with audio or screen sharing.
A significant part of this cost comes from **colour** information, which the
video encoder must constantly recompute and transmit for each frame, even
though it often adds nothing to the intelligibility of a work conversation
(a face, a gesture or a whiteboard remain understandable in
greyscale).

`bw_camera` acts at the source: by removing the actual chrominance from the
captured stream (U/V planes set to a neutral value) before it even reaches
the video conferencing application, it allows the application's video encoder
to compress this now constant information to
almost zero. The result, at equivalent perceived quality for typical
professional use, is a lower encoding/decoding load and network
bitrate, and therefore lower energy consumption on the client workstation,
the network and the video conferencing infrastructure, as well as continued
usability on bandwidth-constrained channels (congested Wi-Fi, 4G,
international connections).

This project is part of a **digital sobriety** approach: reducing
the environmental impact of everyday digital uses through simple, portable
technical choices with no dependency on a third-party application,
rather than through awareness-raising alone. It contributes to the work of the
[Institut du Numérique Responsable](https://institutnr.org/).

### One lever among others

Switching to black and white is only one of the ways to reduce the cost of a
video stream: it is a lever that acts on **colour**, independent of the
two other classic video encoding levers, **resolution** and
**frame rate (FPS)**. The three are complementary and can be
combined:

- reducing the resolution (for example 480x360 instead of 640x480) lowers the
  number of pixels to encode and transmit for each frame;
- reducing the FPS (for example 15 instead of 30) lowers the number of frames to
  encode per second, and therefore the CPU load and bitrate, at the expense of smoothness;
- removing the chrominance (which is what `bw_camera` does) lowers the amount
  of information per frame without reducing either the perceived spatial
  resolution or the perceived smoothness.

`bw_camera.c` exposes `WIDTH`, `HEIGHT` and `FPS` as compile-time
constants (see [Configuration](#configuration)): these three levers can
therefore be set and combined directly in this project, to be adapted to
the use case (a low-resolution video call at 15 FPS will consume significantly
less than a full-resolution 30 FPS stream, even in black and white).

## How it works

`bw_camera` is a small C program that captures the stream from a physical camera
via the V4L2 API (mmap streaming), extracts the luminance of each frame and
feeds it back into a virtual camera created by the
[`v4l2loopback`](https://github.com/umlaeute/v4l2loopback) kernel module.

Video conferencing applications generally do not accept the `GREY` format
(8 bits, a single plane) as V4L2 input. The output stream is therefore
encoded in **I420 (YUV 4:2:0)**: the Y plane contains the actual luminance, and the
U and V planes are set to a neutral value (128), which produces a greyscale
image in a standard format accepted by Teams/Chrome/WebRTC.
As the chrominance planes are constant, the receiving application's video
encoder compresses them to almost zero: the bandwidth saving of a
monochrome stream is therefore preserved despite the use of a colour format.

### Processing pipeline

```
/dev/video0 (physical camera)          /dev/video20 (v4l2loopback)
     │  YUYV 640x480 @30 FPS                  │  I420 640x480
     │  streaming capture (mmap)              │  write()
     ▼                                        ▼
 ┌────────────────────────────────────────────────────┐
 │                     bw_camera                      │
 │  1. VIDIOC_S_FMT source  -> YUYV                   │
 │  2. VIDIOC_S_FMT dest    -> I420                   │
 │  3. VIDIOC_REQBUFS/QBUF/DQBUF (mmap, 4 buffers)    │
 │  4. Y plane extraction (even bytes of YUYV)        │
 │  5. U/V planes = 128 (computed only once)          │
 │  6. write() of the I420 frame to /dev/video20      │
 └────────────────────────────────────────────────────┘
```

YUYV (packed 4:2:2) stores each pair of pixels as
`Y0 U0 Y1 V0`. The luminance bytes are therefore at the even positions of
each line; copying them is enough to obtain the Y plane of the output
I420, with no colour conversion.

## Repository structure

| File                    | Role                                                                          |
|-------------------------|-------------------------------------------------------------------------------|
| `bw_camera.c`           | Main program: V4L2 capture, Y extraction, I420 writing                        |
| `Makefile`              | Compilation (`gcc -O2 -Wall`)                                                 |
| `start_bw_camera.sh`    | Starts/stops the binary, loads the module, pre-configures the format          |
| `install.sh`            | Full installation: dependencies, module, systemd service                      |

## Prerequisites

- Linux with kernel headers matching `uname -r`
- `v4l2loopback` module (precompiled or via DKMS)
- Source camera exposing the **YUYV** format in streaming mode (mmap), which is
  the case for almost all UVC webcams

```bash
sudo apt update
sudo apt install gcc libv4l-dev v4l-utils zstd
```

## Installation

```bash
chmod +x install.sh
sudo ./install.sh
```

The `install.sh` script:

1. installs the dependencies (`gcc`, `libv4l-dev`, `v4l-utils`, `zstd`);
2. loads `v4l2loopback`: it uses the precompiled module first
   (`v4l2loopback.ko.zst` under `/lib/modules/`), otherwise falls back to DKMS
   (`v4l2loopback-dkms`);
3. checks that `/dev/video20` appears;
4. pre-configures `/dev/video20` as `YU12` (I420) so that applications
   detect it immediately;
5. compiles `bw_camera` (`make`);
6. installs the automatic startup configuration:
   - `/etc/modules-load.d/v4l2loopback.conf` (loads the module at boot)
   - `/etc/modprobe.d/v4l2loopback.conf` (options: `devices=1 exclusive_caps=1 video_nr=20`)
   - `/etc/systemd/system/bw_camera.service` (`Restart=always` service)
7. starts the service and displays a summary.

## Manual installation

### 1. Load the v4l2loopback module

```bash
sudo modprobe v4l2loopback devices=1 exclusive_caps=1 video_nr=20
```

If the module is not available precompiled:

```bash
sudo apt install v4l2loopback-dkms
sudo modprobe v4l2loopback devices=1 exclusive_caps=1 video_nr=20
```

Check:

```bash
ls /dev/video*   # should list /dev/video20
```

### 2. (Optional) Pre-configure the virtual camera format

`bw_camera` itself configures the source (YUYV 640x480 @30 FPS) and the
destination (I420 640x480) via the `VIDIOC_S_FMT` ioctl. Pre-configuring
`/dev/video20` is only useful for applications to detect it before
`bw_camera` is even launched for the first time:

```bash
sudo v4l2-ctl -d /dev/video20 --set-fmt-video=width=640,height=480,pixelformat=YU12
```

Check that the source camera does support YUYV in streaming mode:

```bash
v4l2-ctl --list-formats-ext -d /dev/video0
```

### 3. Compile and run

```bash
make
sudo ./start_bw_camera.sh start
sudo ./start_bw_camera.sh stop
```

`start_bw_camera.sh` loads the module if necessary, pre-configures the output
format, compiles the binary if it is missing, then runs `bw_camera` in the
foreground (compatible with `systemd Type=simple`). It checks that no
instance is already active via `pgrep -x bw_camera` (exact match on the
binary name, to avoid any false positive with the script path).

## Configuration

### Resolution and frame rate

In `bw_camera.c`:

```c
#define WIDTH   640
#define HEIGHT  480
#define FPS     30
```

The camera must support the requested resolution in YUYV. The V4L2
driver does not fail silently when a resolution is not supported: it
adjusts the format on the fly. `bw_camera` compares the format actually negotiated
(`VIDIOC_S_FMT` output) with the one requested and displays an info message if an
adjustment took place, or an error if the format is not YUYV at all.

Recompile after making changes:

```bash
make clean && make
```

### Devices

In `start_bw_camera.sh`:

```bash
DEV_SRC="/dev/video1"    # physical camera
DEV_DST="/dev/video21"   # virtual camera
```

The device paths are hard-coded in `bw_camera.c`
(`/dev/video0` and `/dev/video20`): changing them requires editing the source
and recompiling.

## Permanent deployment (systemd)

Handled automatically by `install.sh`. To set it up manually:

```bash
# Load the module at startup
echo "v4l2loopback" | sudo tee /etc/modules-load.d/v4l2loopback.conf

# Module options
echo "options v4l2loopback devices=1 exclusive_caps=1 video_nr=20" | sudo tee /etc/modprobe.d/v4l2loopback.conf

# systemd service
sudo tee /etc/systemd/system/bw_camera.service > /dev/null << EOF
[Unit]
Description=BW Camera Driver (Black & White)
After=network.target syslog.target

[Service]
Type=simple
WorkingDirectory=$(pwd)
ExecStart=$(pwd)/start_bw_camera.sh start
Restart=always
RestartSec=5
User=root

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now bw_camera.service
```

## Problems encountered

A few concrete difficulties shaped the project's implementation
choices:

**Video conferencing applications reject the `GREY` format (native greyscale,
1 byte/pixel).** V4L2 offers a dedicated format for pure black and white,
lighter than I420, but Teams, Chrome and WebRTC in general only accept
standard colour formats as input. Chosen solution: output in I420
(YUV 4:2:0) with neutral chrominance planes (128): the perceived image is
identical, the application accepts the stream without modification, and the
bandwidth saving takes place in the application's encoder rather than in
the raw V4L2 stream.

**`VIDIOC_S_FMT` does not fail when a resolution is not supported.** The source
camera's V4L2 driver silently adjusts the requested format (resolution
or pixel format) without returning an error. `bw_camera` must therefore systematically
read back the format actually negotiated after the ioctl and compare it with the one
requested to detect an adjustment or an incompatibility (see
`bw_camera.c`, `pixelformat` check after `VIDIOC_S_FMT`).

**Partial writes and `EAGAIN` on `/dev/video20`.** The `write()` to the
v4l2loopback output device may write only part of the frame,
or fail temporarily with `EAGAIN`/`EWOULDBLOCK` if no consumer
is attached yet. `bw_camera` loops on `write()` (`write_full`) until
the write is complete, with a short pause if it is temporarily blocked.

**False positive when detecting an already running process.** A first attempt at
detection via `pgrep -f ./bw_camera` also matched the path of the
`start_bw_camera.sh` script itself (the binary name appears in its own
path), causing a restart loop under systemd. Fix:
`pgrep -x bw_camera` / `pkill -x bw_camera`, which only matches the exact name of the
process.

**Unreliable DKMS compilation depending on the kernel version.** The
`v4l2loopback-dkms` module may fail to compile on some recent or
patched kernels. `install.sh` therefore favours a precompiled module (`.ko.zst`) already
shipped with the distribution when there is one, and only resorts to DKMS when
no precompiled module is available.

## Troubleshooting

**`/dev/video20` does not exist**

```bash
lsmod | grep v4l2loopback
sudo modprobe v4l2loopback devices=1 exclusive_caps=1 video_nr=20
ls /dev/video*
```

**"la camera n'a pas accepte le format YUYV" (the camera did not accept the YUYV format)**

`bw_camera` requires YUYV as its source. List the supported formats/resolutions:

```bash
v4l2-ctl --list-formats-ext -d /dev/video0
```

Choose a resolution listed under `'YUYV'`, update `WIDTH`/`HEIGHT`
in `bw_camera.c`, then run `make clean && make`. If the camera exposes no
YUYV mode (only MJPG, for example), the Y plane extraction will have to be
adapted to the format actually available (prior MJPG decoding).

**Permission denied on `/dev/video0` or `/dev/video20`**

```bash
sudo usermod -aG video $USER
# then log out and back in
```

**DKMS compilation failure (kernel version incompatibility)**

Use the precompiled module shipped with the distribution:

```bash
find /lib/modules -name "v4l2loopback.ko.zst"
sudo zstd -d /path/to/v4l2loopback.ko.zst -o /path/to/v4l2loopback.ko --force
sudo insmod /path/to/v4l2loopback.ko devices=1 exclusive_caps=1 video_nr=20
```

## Known limitations

- Resolution and source/destination devices are set at compile time
  (`bw_camera.c`); only the copy of the devices in `start_bw_camera.sh`
  does not recompile the binary.
- Assumes a YUYV source: cameras that expose only MJPG or another
  packed format require the extraction code to be adapted.
- No handling of source camera hot reconnection during
  execution: a disconnection stops the capture loop.

## License

MIT.

## Resources

- [V4L2 documentation](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html)
- [v4l2loopback (GitHub)](https://github.com/umlaeute/v4l2loopback)
- [linuxtv.org](https://linuxtv.org/)
