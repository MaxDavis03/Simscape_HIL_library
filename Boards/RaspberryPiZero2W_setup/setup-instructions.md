# Raspberry Pi Zero 2 W — MATLAB Simulink R2025b Connected IO Setup Guide

**Version:** 1.0  
**Date:** 19 April 2026  
**Author:** recondrone  
**Target OS:** Raspberry Pi OS Bookworm Lite 32-bit  
**MATLAB Version:** R2025b  

---

## Overview

This guide walks through the complete setup of a Raspberry Pi Zero 2 W for use with MATLAB Simulink R2025b in **Connected IO mode** (Monitor & Tune / Run on Hardware). It covers flashing the OS, enabling required interfaces, installing all prerequisite libraries, and connecting the board in the Simulink hardware interface.

---

## Table of Contents

1. [Requirements](#1-requirements)
2. [Flash Raspberry Pi OS](#2-flash-raspberry-pi-os)
3. [First Boot Configuration](#3-first-boot-configuration)
4. [Enable Required Interfaces](#4-enable-required-interfaces)
5. [Install Prerequisite Libraries](#5-install-prerequisite-libraries)
6. [Fix Library Symlinks](#6-fix-library-symlinks)
7. [Network Configuration](#7-network-configuration)
8. [MATLAB Windows PC Setup](#8-matlab-windows-pc-setup)
9. [Connect the Board in Simulink](#9-connect-the-board-in-simulink)
10. [Verify Connection](#10-verify-connection)
11. [Troubleshooting](#12-troubleshooting)

---

## 1. Requirements

### Hardware
- Raspberry Pi Zero 2 W
- MicroSD card (16GB minimum, Class 10 or better)
- MicroSD card reader
- Power supply (5V, 2.5A minimum via micro USB)
- USB OTG adapter (if connecting USB peripherals)
- Windows PC with MATLAB R2025b installed

### Software
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (for flashing SD card)
- MATLAB R2025b with the following support packages installed:
  - Simulink Support Package for Raspberry Pi Hardware
  - MATLAB Support Package for Raspberry Pi Hardware

### MATLAB Support Package Installation
In MATLAB on your Windows PC:
1. Go to **Home** tab → **Add-Ons** → **Get Add-Ons**
2. Search for **"Raspberry Pi"**
3. Install both:
   - **MATLAB Support Package for Raspberry Pi Hardware**
   - **Simulink Support Package for Raspberry Pi Hardware**

---

## 2. Flash Raspberry Pi OS

### 2.1 Download and Open Raspberry Pi Imager
Download from [raspberrypi.com/software](https://www.raspberrypi.com/software/) and install on your Windows PC.

### 2.2 Select the Correct Image
- **Device:** Raspberry Pi Zero 2 W
- **OS:** Raspberry Pi OS (other) → **Raspberry Pi OS Lite (32-bit)**
  - This is the Bookworm (Debian 12) Lite build
  - Do NOT use the 64-bit build — MATLAB R2025b Raspberry Pi support is 32-bit (armhf)
  - Do NOT use Trixie (Debian 13) — libgpiod v2 incompatibility with MATLAB R2025b
- **Storage:** Select your MicroSD card

### 2.3 Configure OS Settings (Before Flashing)
Click the **Edit Settings** button (gear icon) in Raspberry Pi Imager and configure:

**General tab:**
- Set hostname: e.g., `recondrone`
- Set username: e.g., `operator`
- Set password: choose a strong password
- Configure wireless LAN:
  - SSID: your WiFi network name
  - Password: your WiFi password
  - Wireless LAN country: your country code (e.g., AU)
- Set locale settings: your timezone and keyboard layout

**Services tab:**
- Enable SSH: **Use password authentication**

Click **Save**, then **Yes** to apply, then **Yes** to confirm flashing.

### 2.4 Flash
Wait for the flash and verification to complete. Remove the SD card and insert into the Pi Zero 2 W.

---

## 3. First Boot Configuration

### 3.1 Power On
Connect power to the Pi. Wait approximately 90 seconds for first boot to complete.

### 3.2 Find the Pi's IP Address
On your Windows PC, open PowerShell and ping the hostname:
```powershell
ping recondrone.local
```
If that doesn't resolve, check your router's DHCP client list to find the IP address assigned to `recondrone`.

### 3.3 SSH Into the Pi
```powershell
ssh operator@recondrone.local
# or using IP address:
ssh operator@192.168.x.x
```
Accept the host key fingerprint when prompted, then enter your password.

### 3.4 Update the System
```bash
sudo apt-get update
sudo apt-get upgrade -y
```

---

## 4. Enable Required Interfaces

### 4.1 Enable I2C
```bash
sudo raspi-config nonint do_i2c 0
```

### 4.2 Enable SPI (if needed)
```bash
sudo raspi-config nonint do_spi 0
```

### 4.3 Enable Serial Port (if needed)
```bash
sudo raspi-config nonint do_serial_hw 0
sudo raspi-config nonint do_serial_cons 1
```

### 4.4 Enable Camera Interface
```bash
sudo raspi-config nonint do_camera 0
```

### 4.5 Verify I2C is enabled
```bash
ls /dev/i2c-*
# Should show: /dev/i2c-0  /dev/i2c-1
```

### 4.6 Reboot to apply changes
```bash
sudo reboot
```

---

## 5. Install Prerequisite Libraries

SSH back in after reboot, then install all required libraries in one command:

```bash
sudo apt-get update

sudo apt-get install -y \
  libgpiod-dev \
  libgpiod2 \
  libjson-c-dev \
  libjson-c5 \
  libcamera-dev \
  libcamera-apps \
  rpicam-apps \
  libasound2-dev \
  libjpeg62-turbo-dev \
  libv4l-dev \
  v4l-utils \
  libboost-program-options-dev \
  i2c-tools \
  build-essential \
  cmake \
  git \
  python3 \
  python3-pip
```

> **Note:** `libboost-program-options-dev` may fail to download due to mirror issues. If it fails, proceed to Step 6 which provides a workaround using symlinks.

### 5.1 Install nanomsg (required by MATLAB IO server)
MATLAB's IO server requires nanomsg. Install it from source as the apt package version may be insufficient:

```bash
cd ~
git clone https://github.com/nanomsg/nanomsg.git
cd nanomsg
cmake . -DCMAKE_INSTALL_PREFIX=/opt/nanomsg
make -j2
sudo make install
sudo ldconfig
cd ~
```

---

## 6. Fix Library Symlinks

MATLAB's linker requires unversioned `.so` symlinks. Even if the apt install succeeds, these symlinks may be missing. Create them manually:

```bash
# Check what versioned libraries exist
find /usr/lib/arm-linux-gnueabihf -name "libasound.so*"
find /usr/lib/arm-linux-gnueabihf -name "libjpeg.so*"
find /usr/lib/arm-linux-gnueabihf -name "libboost_program_options.so*"
```

Create unversioned symlinks for each:
```bash
sudo ln -sf /usr/lib/arm-linux-gnueabihf/libasound.so.2 \
            /usr/lib/arm-linux-gnueabihf/libasound.so

sudo ln -sf /usr/lib/arm-linux-gnueabihf/libjpeg.so.62 \
            /usr/lib/arm-linux-gnueabihf/libjpeg.so

sudo ln -sf /usr/lib/arm-linux-gnueabihf/libboost_program_options.so.1.74.0 \
            /usr/lib/arm-linux-gnueabihf/libboost_program_options.so

sudo ldconfig
```

Verify all three symlinks exist:
```bash
ls -la /usr/lib/arm-linux-gnueabihf/libasound.so
ls -la /usr/lib/arm-linux-gnueabihf/libjpeg.so
ls -la /usr/lib/arm-linux-gnueabihf/libboost_program_options.so
```

Each should show as a symlink (`->`) pointing to the versioned file.

### 6.1 Fix MATLAB server directory permissions
```bash
sudo mkdir -p /opt/MATLAB
sudo chown -R operator:operator /opt/MATLAB
sudo chmod -R 755 /opt/MATLAB
```

---

## 7. Network Configuration

### 7.1 Find and note the Pi's IP address
```bash
hostname -I
# Note the first IP address shown, e.g. 192.168.0.168
```

### 7.2 Recommended: Set a Static IP (optional but avoids reconnection issues)
Edit the DHCP configuration:
```bash
sudo nano /etc/dhcpcd.conf
```

Add at the bottom (adjust to your network):
```
interface wlan0
static ip_address=192.168.0.168/24
static routers=192.168.0.1
static domain_name_servers=192.168.0.1
```

Press `Ctrl+X`, then `Y`, then `Enter` to save.

```bash
sudo reboot
```

### 7.3 Configure SSH keepalive (prevents connection drops during MATLAB server build)
```bash
echo "ClientAliveInterval 60" | sudo tee -a /etc/ssh/sshd_config
echo "ClientAliveCountMax 10" | sudo tee -a /etc/ssh/sshd_config
sudo systemctl restart ssh
```

---

## 8. MATLAB Windows PC Setup

### 8.1 Verify support packages are installed
In MATLAB Command Window:
```matlab
targetinstaller
```
Confirm both Raspberry Pi support packages show as installed.

### 8.2 Test basic connectivity
In MATLAB Command Window:
```matlab
r = raspi('192.168.0.168', 'operator', 'your_password')
```
This should connect and display board information. If it works here, Simulink Connected IO will also work.

```matlab
clear r
```

---

## 9. Connect the Board in Simulink

### 9.1 Open or create your Simulink model
In MATLAB: **Home** → **Simulink** → New Model (or open existing)

### 9.2 Set the Hardware Board
1. In Simulink, click the **Hardware** tab in the toolbar
2. Click **Hardware Settings**
3. In the Configuration Parameters window, go to **Hardware Implementation**
4. Set **Hardware board** to: `Raspberry Pi Zero 2 W`
   - If you have a different Pi model, select the appropriate board
5. Click **OK**

### 9.3 Configure the Target Hardware
1. In the **Hardware** tab, click **Hardware Settings**
2. Go to **Target Hardware Resources** → **Groups** → **Board Parameters**
3. Set the following:
   - **Host name:** `192.168.0.168` (your Pi's IP address)
   - **Username:** `operator`
   - **Password:** your password
   - **Build directory:** `/home/operator/MATLAB` (default is fine)
4. Click **OK**

### 9.4 Switch to Connected IO mode
In the **Hardware** tab:
- Click the dropdown arrow next to **Run with IO**
- Select **Monitor & Tune**

This enables Connected IO mode where blocks run interactively on the Pi while displaying results in Simulink.

### 9.5 Add hardware blocks
In the Library Browser, search for the hardware blocks you need:
- **I2C Controller Read / Write** — for I2C sensors
- **GPIO Read / Write** — for digital I/O
- **V4L2 Video Capture** — for USB webcams
- **RTSP Video Stream Transmit/Receive** — for CSI camera streaming

### 9.6 Run the model
1. Set **Stop Time** as desired (e.g., `100` seconds, or `Inf` to run until manually stopped)
2. Click **Monitor & Tune** (or press the Run button with IO mode selected)
3. MATLAB will:
   - Connect to the Pi via SSH
   - Transfer and build the IO server on the Pi (first run takes 2-5 minutes)
   - Launch the server
   - Start streaming data to your Simulink displays

> **Note:** The first run will take several minutes as MATLAB compiles the IO server on the Pi. Subsequent runs are faster as the server is cached.

---

## 10. Verify Connection

After the model starts running, verify in the Simulink **Diagnostic Viewer** that you see:
```
### Updating Raspberry Pi I/O server...
### Connecting to board...
### Connected to 192.168.x.x...
### Creating server folder...
### Transferring source files...
### Building MATLAB I/O server...
### Launching MATLAB I/O server...
```

If all steps complete without error, the board is connected and running.


## 11. Troubleshooting

### MATLAB IO server build fails — missing header files

Run the library installation from Step 5 again and ensure symlinks from Step 6 are in place.

Common missing headers and their packages:

| Error | Package to install |
|---|---|
| `gpiod.h: No such file or directory` | `sudo apt-get install -y libgpiod-dev` |
| `json-c/json.h: No such file or directory` | `sudo apt-get install -y libjson-c-dev` |
| `libcamera/orientation.h: No such file or directory` | `sudo apt-get install -y libcamera-dev` |
| `cannot find -lasound` | Create symlink per Step 6 |
| `cannot find -ljpeg` | Create symlink per Step 6 |
| `cannot find -lboost_program_options` | Create symlink per Step 6 |

### SSH connection drops during build

The IO server build is CPU-intensive and takes time. Ensure SSH keepalive is configured (Step 7.3) and do not close the SSH session during the build.

### Cannot open file for writing

Stale SCP processes from a previous failed attempt may be locking files:
```bash
sudo pkill -9 -f "scp -t /opt/MATLAB"
rm -f /opt/MATLAB/mw_server_v25.1.0/raspiPeripheral.tar
sudo chown -R operator:operator /opt/MATLAB
sudo chmod -R 755 /opt/MATLAB
```

### I2C device not found

```bash
# Verify I2C is enabled
ls /dev/i2c-*

# Scan for devices on bus 1
i2cdetect -y 1

# If no devices found, check wiring:
# SDA → GPIO2 (Pin 3)
# SCL → GPIO3 (Pin 5)
# VCC → 3.3V (Pin 1)
# GND → Pin 6
```

### Connected IO mode runs at unexpected sample rate

Set the sample time explicitly in each hardware block. A sample time of `0.1` (10Hz) is recommended for most sensor applications on the Pi Zero 2 W.

### Model shows "I2C module not available" error

Ensure the I2C module number in your Simulink block matches an available bus:
```bash
ls /dev/i2c-*
```
Use module `1` which corresponds to `/dev/i2c-1` (GPIO2/GPIO3 pins).

---

## Quick Reference — Pi Zero 2 W GPIO Pinout for MATLAB

| Function | GPIO | Physical Pin |
|---|---|---|
| I2C SDA (bus 1) | GPIO2 | Pin 3 |
| I2C SCL (bus 1) | GPIO3 | Pin 5 |
| SPI MOSI | GPIO10 | Pin 19 |
| SPI MISO | GPIO9 | Pin 21 |
| SPI CLK | GPIO11 | Pin 23 |
| SPI CE0 | GPIO8 | Pin 24 |
| 3.3V power | — | Pin 1 |
| 5V power | — | Pin 2 |
| GND | — | Pin 6, 9, 14, 20, 25, 30, 34, 39 |

---

*End of setup guide.*