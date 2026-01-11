# 10. Appendix A — Controller Mappings (Logitech Extreme 3D Pro)

## Global (applies in both modes)
- **Btn 1 (Trigger):** Deadman / Enable — hold to send commands; release ⇒ neutral/zero.
- **Btn 2:** Mode Toggle (latched) — single press switches Joint ↔ EE (debounce ~200 ms); UI shows current mode.
- **Btn 3:** Momentary Mode (hold-to-switch) — temporarily uses the other mode; returns on release.
- **Throttle Slider:** Speed scale 0–100% (configurable invert).
- **Btn 4:** Gripper close/open (hold to move; neutral on release).
- **Btn 5 / Btn 6:** Precision clutch — hold to halve current speed scale (fine moves).

## End-Effector Mode (IK Control)
- **Stick X/Y:** Translate EE X/Y (default frame `arm_base_link`).
- **POV Up/Down:** Translate EE Z up/down.
- **Stick Twist:** Rotate EE yaw (vertical axis).
- **Btn 7 / 8:** Wrist pitch +/−.
- **Btn 9 / 10:** Wrist roll +/−.
- **Btn 11 (Hold 1 s):** Save “stow” pose (writes to params).
- **Btn 12 (Hold 1 s + Deadman):** Go to “stow” (safe, planned motion).

## Joint Mode (Per-Joint Jog Control)
- **Stick X:** J1 (base yaw) ±
- **Stick Y:** J2 (shoulder) ±
- **Stick Twist:** J3 (elbow) ±
- **POV Up/Down:** J4 (wrist pitch) ±
- **POV Left/Right:** J5 (wrist roll) ±
- **Btn 5 / 6:** Gripper close/open