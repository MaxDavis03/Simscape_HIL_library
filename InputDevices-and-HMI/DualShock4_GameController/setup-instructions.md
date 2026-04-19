# DualShock 4 → Simulink Setup Guide

**File Version:** 1.0
**Date:** 2026-04-19

## Supported OS

These instructions are written for **Windows 10/11** and tested workflow assumptions use Windows + MATLAB/Simulink.
Sections for macOS and Linux are included as **untested guidance**.

---

# Overview

This guide shows how to connect a **Sony DualShock 4 (PS4 controller)** to **MATLAB / Simulink** so it can be used as a joystick or gamepad input for simulations and control projects.

Typical signal flow:

`DualShock 4 → Operating System Driver Layer → Simulink Joystick Input Block`

---

# Windows 10 / 11 (Recommended)

## 1. Connect the Controller

Choose one:

### Option A — USB (Recommended for reliability)

1. Connect the DualShock 4 with a USB data cable.
2. Wait for Windows to detect the device.

### Option B — Bluetooth

1. Hold **PS + Share** until the light bar flashes.
2. Open **Windows Settings → Bluetooth & devices**.
3. Select **Add device → Bluetooth**.
4. Choose **Wireless Controller**.

---

## 2. Verify Windows Detection

Press `Win + R`, then run:

```text
joy.cpl
```

You should see either:

* Wireless Controller
* Xbox 360 Controller (if using DS4Windows emulation)

Use **Properties** to test sticks, buttons, and triggers.

---

# DS4Windows Setup (Recommended)

Use this if you want better compatibility or if Simulink does not detect the controller properly.

## Why Use It?

DS4Windows maps the DualShock 4 to a virtual Xbox controller, which many Windows apps support more reliably.

## Setup Steps

1. Download and install **DS4Windows** (current maintained release).
2. Launch DS4Windows.
3. Install required drivers when prompted:

   * ViGEmBus
4. Connect the controller (USB or Bluetooth).
5. In Settings, enable:

   * **Hide DS4 Controller**
6. Confirm the controller appears in the Controllers tab.
7. Test inputs.

## Expected Result

Windows may now show an Xbox-compatible controller instead of a native DS4.

---

# Simulink Setup

## Option A — Simulation 3D Joystick Block

Use the joystick/gamepad input block available in supported Simulink toolboxes.

Typical outputs:

* Axes (sticks / triggers)
* Buttons
* Hats / D-pad (if supported)

## Option B — MATLAB Scripting

Use joystick APIs such as `vrjoystick` if preferred.

---

# Example Signal Mapping

Suggested mapping for robotics/control projects:

* Left Stick Y → Forward / Reverse velocity
* Left Stick X → Steering / Yaw rate
* Right Stick → Camera / Secondary control
* Triggers → Fine speed control
* Buttons → Modes / Enable / Reset

---

# Recommended Simulink Conditioning Blocks

Add these after the joystick input:

1. **Deadzone** — remove stick drift near center.
2. **Gain** — scale stick range to desired units.
3. **Saturation** — limit commands.
4. **Rate Limiter** — smooth aggressive inputs.
5. **Low-pass Filter** — reduce noise.

---

# Troubleshooting

## Controller Connects Then Disconnects

Try:

* Re-pair Bluetooth device.
* Use USB instead.
* Use a better cable.
* Move Bluetooth dongle away from USB 3.0 interference.
* Use DS4Windows with Hide DS4 enabled.

## Inputs Detected but Wrong Direction

Add Gain blocks with `-1` where needed.

## Trigger or Axis Not Responding Correctly

Check in `joy.cpl` first, then inspect raw axis outputs in Simulink.

## Input Feels Laggy

* Prefer USB.
* Lower sample time (example: 0.01 s).
* Reduce filtering.

---

# macOS (Untested)

Use native Bluetooth pairing. MATLAB may detect supported HID gamepads depending on release/version. Third-party controller mapping tools may help if detection fails.

Suggested path:

1. Pair controller in Bluetooth settings.
2. Verify it works in another app/game.
3. Test MATLAB joystick APIs.

---

# Linux (Untested)

Most modern distributions support DualShock 4 via kernel HID drivers.

Suggested path:

1. Connect via USB or Bluetooth.
2. Verify device appears with tools such as:

```text
jstest
lsusb
bluetoothctl
```

3. Test MATLAB / Simulink joystick support.
4. Optional: use `ds4drv` or community tools if needed.

---

# Notes

* USB is the fastest path to a stable setup.
* Bluetooth is convenient but can require adapter tuning.
* DS4Windows is strongly recommended on Windows if native support is inconsistent.

---

# Quick Start Summary

1. Connect controller.
2. Run `joy.cpl` and verify inputs.
3. Install/configure DS4Windows if needed.
4. Open Simulink.
5. Add joystick input block.
6. Map axes/buttons.
7. Add deadzone and scaling.
8. Run simulation.
