**Hardware:** ZED2i Camera + 3-4 USB Camera's

**Compute:** Jetson Orin Nano

**Pipeline:** GStreamer -> ROS Noetic

# Overview
The camera stack has two layers of constraints that interact with each other:
1. **On-board(Jetson):** Getting raw frames off the cameras and onto the Jetson without saturating the USB bus.
2. **Over-the-link:** Compressing those frames enough to fit through the RF link without unacceptable latency.

These two layers have different failure modes. USB bandwidth problems are silent (a camera stops delivering frames with no error). RF bandwidth problems are visible (video becomes choppy or freezes). Both need to be designed for explicitly.

# 1. Camera Hardware Overview
**ZED2i**
- **Interface:** USB 3.0 - requires a USB 3.0 port and controller, not a USB 2.0 hub.
- **Output:** Left + Right RGB frames, depth map, IMU data.
- **Driver:** ZED SDK. The SDK exposes frames via its own API; integrate into ROS using the zed-ros-wrapper package.
- **Bandwidth:** At 1080p/30fps stereo - high raw output. ZED SDK compresses frames internally. Actual USB bandwidth used is typically 200-300 Mbps, which requires USB 3.0's full throughput.
- **Key constraint:** Give the ZED2i its own dedicated USB 3.0 controller.

**USB Cameras**
- **Interface:** USB 2.0 (most common)
- **Output Format Options:** YUYV (raw) or MJPEG (compressed on-chip). ALWAYS PREFER MJPEG.
- **Driver:** Linux `uvcvideo` kernel driver, exposed as `/dev/video*`.
- **ROS Integration:** usb_cam or libuvc_camera packages.

# 2. Jetson Model - Hardware Encoder Availability

**What is a Hardware Encoder?** This is a specialized chip that compresses video and audio in real-time for streaming (like a GPU) rather than the computer's CPU.

We are using the Jetson Orin Nano, which **DOES NOT** expose a hardware encoder. Which means all encoding is done in software on the CPU.

Things to consider in this situation:
- Use MJPEG from webcams
- Use software h.264 at low latency

It is important to double check if the camera's already output compressed H.264 streams internally.

# 3. USB Bandwidth - Silent Failure
This is a common problem when running camera streams on one USB hub.

**Why it matters?** A single 640x480 camera at 30fps in YUYV (raw) format requires ~147 Mbit/s on the USB bus. USB 2.0 has a usable throughput of ~53 MB/s after overhead. That means its enough for two cameras, but not 3 or 4 on the same controller. When the bus is staturated, a camera stops delivering frames with no error message and no obvious indication of what went wrong.

### Inspect USB Controller Topology
```
lsusb -t
```

This shows which physical ports share a USB controller. Cameras on the same controller share bandwidth. Example output where Zed2i is on its own controller:

```
/:  Bus 02.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/4p, 5000M
    |__ Port 1: Dev 2, If 0, Class=Video, Driver=uvcvideo, 480M   ← USB 2.0 cam
    |__ Port 2: Dev 3, If 0, Class=Video, Driver=uvcvideo, 480M   ← USB 2.0 cam
/:  Bus 01.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/2p, 480M
    |__ Port 1: Dev 4, If 0, Class=Video, Driver=uvcvideo, 5000M  ← ZED2i on USB3
```

### Solution: MJPEG
Cameras that support MGPEG compress frames on-chip before sending over USB. A 640x480 MJPEG stream at 30fps uses roughly 5-15 Mbps on the USB bus instead of 147 Mbps - an order of magnitude difference.

To check formats the camera supports:
```
v4l2-ctl --device=/dev/video0 --list-formats-ext
```

# 4. GStreamer Pipeline Architecture
Run video outside of ROS transport for streaming over the RF link. ROS is not designed for high-bandwidth video - it will introduce buffering and latency. Use GStreamer directly over UDP between Jetson and the laptop, then republish into ROS on the laptop side if needed for display.

The `gscam` ROS package is specifically designed for this: it wraps a GStreamer pipeline and publishes the output as a standard `sensor_msgs/Image` topic (for ROS). So ROS nodes essentially never know that GStreamer is being used.

GStreamer is a libray that would need to be added into the package.xml file and installed in the Dockerfile.

**AVOID OpenGL/Vulkan IN THE PIPELINE.**
- This adds unpredictable frame latency due to GPU scheduling overhead. Keep the pipeline CPU-only.

## 4.1 GStreamer Pipeline Example

**USB Camera - MJPEG Capture, stream over UDP (CPU only)**

- **On the Jetson (sender):**
```
gst-launch-1.0 \
  v4l2src device=/dev/video0 \
  ! image/jpeg,width=640,height=480,framerate=30/1 \
  ! rtpjpegpay \
  ! udpsink host=192.168.1.20 port=5000
```
- **On the laptop (receiver):**
```
gst-launch-1.0 \
  udpsrc port=5000 \
  ! application/x-rtp,encoding-name=JPEG,payload=26 \
  ! rtpjpegdepay \
  ! jpegdec \
  ! videoconvert \
  ! autovideosink
```

# 6. Per-Stream Bitrate Caps

Ideal Bitrate caps
| Stream | Resolution | Target bitrate cap |
| ZED2i | 1280x720 | 4 Mbps |
| USB Camera 1 | 640-480 | 1.5 Mbps |
| USB Camera 2 | 640-480 | 1.5 Mbps |
| USB Camera 3 | 640-480 | 1.5 Mbps |
| USB Camera 4 | 640-480 | 1.5 Mbps |
| Total Video |  | ~11 Mbps |

# 7. ROS Integration for Camera Streams

By default, USB cameras appear as `/dev/video0`, `/dev/video1`, etc. but these numbers can change between reboots or if cameras are replugged. Use `udev` rules to create stable symlinks based on hardware serial number.

```
# Get the attributes of a connected camera
udevadm info --name=/dev/video0 --attribute-walk | grep -E "serial|idVendor|idProduct|devpath"
```

Create `/etc/udev/rules.d/99-rover-cameras.rules`:
```
# Front camera — matched by USB port path
SUBSYSTEM=="video4linux", ATTR{idVendor}=="XXXX", ATTR{idProduct}=="YYYY", KERNELS=="1-1.2", SYMLINK+="video_front"

# Left camera
SUBSYSTEM=="video4linux", ATTR{idVendor}=="XXXX", ATTR{idProduct}=="YYYY", KERNELS=="1-1.3", SYMLINK+="video_left"
```

Then reference `/dev/video_front` in your launch files instead of `/dev/video0`. This survives reboots and re-plug events.
```
# Apply rules without rebooting
sudo udevadm control --reload-rules && sudo udevadm trigger
```

# 8. Latency Targets and Tuning

Latency should never be too high. If latency is higher than expected, check:
1. GStreamer queue depth - add `queue max-size-buffers=1 leaky=downstream` between pipeline elements to drop stale frames instead of buffering them.
2. Encoder keyframe interval - `iframeinterval=15` (every 0.5s at 30fps) vs the default of 30 or 60.
3. Remove OpenGL/Vulkan in pipelines (if they exist).
4. USB capture latency - use `io_method=mmap` in `usb_cam` and avoid `io_method=read`. Manipulate this in the actual Linux Kernel (Dockerfile).