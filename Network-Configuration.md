The RF link carries two fundamentally different traffic classes over a single IP tunnel:

| Traffic Class | Source | Size | Latency Requirements |
| ------------- | ------ | ---- | -------------------- |
| Control Commands | Base Station | ~200 bytes/msg, ~100 Hz | <50 ms |
| Video Streams | Rover | ~1-10 Mbps per stream | 200-500ms |
| ROS telemetry / diagnostics | Bidirectional | <1 Mbps total | Low Priority |

> Note: Numbers listed above are assumptions due to no testing at the moment.

The most important constraint: **a saturated video stream must never starve a joystick command**. These need to be treated as separate traffic class at the IP layer.

# 1. IP Network Setup
The RF link must present as a standard routed IP network where both the Jetson and the laptop need to be reachable by IP from each other. 

**Static IP Assignment**

Assign static IPs to both endpoints. DHCP introduces re-connection delay and complicates ROS configuration.
```
Jetson (rover):        192.168.1.10 / 24
Laptop (base station): 192.168.1.20 / 24
```

Verify the link is working before any ROS configuration:
```
# From the laptop
ping 192.168.1.10

# From the Jetson
ping 192.168.1.20
```

# 2. ROS Multi-Machine Network Configuration
ROS uses two environment variables to span multiple machines. These must be set on **every machine** before launching any ROS node.

**On the Jetson (runs roscore)**
```
export ROS_MASTER_URI=http://192.168.1.10:11311
export ROS_IP=192.168.1.10
```

**One the laptop (connects to Jetson's roscore)**
```
export ROS_MASTER_URI=http://192.168.1.10:11311   # same — points at Jetson
export ROS_IP=192.168.1.20                         # different — its own IP
```

Add both blocks to a `docker-compose.yml` so that on deployment, ROS_MASTER_URI and ROS_IP is already set.

**How ROS networking actually works**

`roscore` is a name server, not a data relay. When the laptop's subscriber node wants to receive `/rover/camera`, it asks `roscore` for the publisher's address, then opens a direct UDP connection to the Jetson. All data flows peer-to-peer -- `roscore` is not in the data path after initial handshake.

This means:
- Both machines must be able to reach each other's ROS_IP directly (not just the roscore host).
- Firewall rules or NAT on the radio bridge will break this. The link must be fully transparent IP.

Startup order
1. Boot Jetson, confirm IP is reachable
2. Launch `roscore` and rover nodes in Jetson
3. Set env vars on laptop, then launch base station nodes.

The laptop's nodes will connect to `roscore` and begin discovering rover topics automatically.

**Verify Connection**

From the laptop, after both sides are running:
```
rostopic list          # should show all rover topics
rostopic echo /rover/status   # should print live data from Jetson
rosnode list           # should show nodes from both machines
```

# 3. Traffic Prioritization (QoS / DSCP Marking)
This is the most important configuration for reliable teleopration. Video streams will consume the majority of link bandwidth. Without prioritization, a video burst can delay or drop joystick commands.

**DSCP marking strategy**

Mark packets at the IP layer using DSCP values. Most RF radios with QoS support will schedule higher-DSCP packets first.

> Note: DSCP (Differentiated Services Code Point) is the specific mechanism for prioritizing packets. It's a 6-bit field in every IP packet header. Ensure the RF link should support it. Value 46 gets put in high priority in the queue.

| Traffic | DSCP value | Hex | Priority |
| ------- | ---------- | --- | -------- |
| Control Commands | EF (46) | 0x2E | Highest |
| ROS telemetry / diagnostics | AF21 (18) | 0x12 | Medium |
| Video Streams | AF11 (10) or BE (0) | 0x0A / 0x00 | Lowest |

**Applying DSCP with tc / iptables on Linux**

On the Jetson, mark outgoing video traffic:
```
# Mark all traffic on video stream ports (example: GStreamer UDP port range 5000-5010)
iptables -t mangle -A OUTPUT -p udp --dport 5000:5010 -j DSCP --set-dscp 10

# Mark ROS topic traffic (ROS uses TCP; roscore runs on port 11311)
# Control topics are harder to mark at IP level — see note below
```
> Note: ROS topics all share TCP connections through the same port range, making per-topic DSCP marking difficult. The practical solution is to run video streams outside of ROS transport using GStreamer over UDP directly, and keep ROS for control and telemetry only. This also reduces video latency. See the Camera Configuration document for the GStreamer pipeline details.

**Bandwidth caps on video streams**

Cap each camera's output bitrate in GStreamer before it hits the RF link. This prevents a single camera from consuming the entire link. See the Camera Configuration document for specific GStreamer pipeline parameters.

**Recommended approach:** total video bitrate ≤ 70% of the RF link's rated throughput, leaving headroom for control traffic and link overhead.

# 4. Bandwidth Budget
Reference numbers for planning. Adjust based on your RF radio's rated throughput at competition range.


| Stream | Resolution | Encoding | Estimated bitrate | 
| -- | -- | -- | -- |
| ZED2i stereo | 1280×720 @ 30fps | H.264 | 4–8 Mbps |
| USB camera × 3 | 640×480 @ 30fps | MJPEG | 1–2 Mbps each |
| ROS control + telemetry | — | TCP | <1 Mbps |
| Total estimated | | | ~10-15 Mbps |

**Load testing the link**
```
# Install iperf3 on both machines
sudo apt install iperf3

# On Jetson (server)
iperf3 -s

# On laptop (client) — test sustained throughput
iperf3 -c 192.168.1.10 -t 30 -b 20M

# Check for packet loss and jitter
iperf3 -c 192.168.1.10 -t 30 -b 20M -u   # UDP mode shows jitter + loss %
```

Run the test at maximum expected competition distance and in both directions.

# 5. Link Drop Recovery
ROS handles RF link drops gracefully in most cases. When the link drops and restores:
- `roscore` continues running on the Jetson - it is not affected by the link state.
- Subscriber nodes on the laptop will detect the TCP disconnect and attempt to reconnect automatically.
- Re-connection typically completes within 2-5 seconds after the link restores.
- Control nodes (joystick) will stop publishing during the outage - the rover should have a watchdog timeout that stops motors if no `/cmd_vel` is received for >N milliseconds.

**TCP keepalive tuning**

ROS uses standard TCP. The default Linux TCP keepalive timeout (7200s) is far too long. A dropped link would appear to ROS as a live-but-stalled connection for up to two hours.

Tune keepalive on both machines:
```
# Detect dead connections within ~30 seconds
sudo sysctl -w net.ipv4.tcp_keepalive_time=10
sudo sysctl -w net.ipv4.tcp_keepalive_intvl=5
sudo sysctl -w net.ipv4.tcp_keepalive_probes=3

# Make permanent across reboots
echo "net.ipv4.tcp_keepalive_time=10" | sudo tee -a /etc/sysctl.conf
echo "net.ipv4.tcp_keepalive_intvl=5" | sudo tee -a /etc/sysctl.conf
echo "net.ipv4.tcp_keepalive_probes=3" | sudo tee -a /etc/sysctl.conf
```

> Note: The above tuning would need to be done directly onto the machine (AKA the Jetson) or in the `docker-compose.yml` file with `--privileged` or `--sysctl`.

# 6. Controller Traffic (Xbox 360)
The two XBox 360 controllers are read by the joy_node ROS package on the base station laptop and published to /joy. This traffic is:
- Tiny
- TCP-based
- Bidirectional only in the sense that the subscriber on the Jetson pulls the topic

No special network configuration is needed for controller traffic beyond the DSCP prioritization described in section 3.

