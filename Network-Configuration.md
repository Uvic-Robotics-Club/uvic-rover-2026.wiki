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