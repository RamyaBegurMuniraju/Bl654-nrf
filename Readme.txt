# BL654 as a USB Bluetooth Dongle using Zephyr

This guide explains how to set up the Zephyr Project, build the `samples/bluetooth/hci_usb` firmware, and flash it to a Laird BL654 dongle (nRF52840 SoC) to function as a USB Bluetooth HCI controller for Linux BlueZ.

## 1. Prerequisites

### Hardware

* Laird BL654 USB dongle or BL654 DVK (USB connected).

### Software

* Zephyr Project SDK: [https://docs.zephyrproject.org/latest/develop/getting\_started/index.html](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
* West (Zephyr build tool): [https://docs.zephyrproject.org/latest/develop/west/index.html](https://docs.zephyrproject.org/latest/develop/west/index.html)
* nRF Command Line Tools (`nrfjprog`): [https://www.nordicsemi.com/Products/Development-tools/nRF-Command-Line-Tools](https://www.nordicsemi.com/Products/Development-tools/nRF-Command-Line-Tools)
* Git
* Python 3

## 2. Install Zephyr

```bash
# Install dependencies (Ubuntu/Debian example)
sudo apt update
sudo apt install --no-install-recommends git cmake ninja-build gperf \
    ccache dfu-util device-tree-compiler wget \
    python3-dev python3-pip python3-setuptools python3-tk python3-wheel \
    xz-utils file make gcc gcc-multilib g++-multilib libsdl2-dev

# Clone Zephyr
git clone https://github.com/zephyrproject-rtos/zephyr.git
cd zephyr

# Initialize and update west workspace
west init -l .
west update
west zephyr-export

# Install Python dependencies
pip3 install -r scripts/requirements.txt
```

## 3. Build the `hci_usb` Sample

```bash
cd zephyr

# Build sample for BL654 (nRF52840-based)
west build -b nrf52840dongle_nrf52840 samples/bluetooth/hci_usb --pristine -- -DCONF_FILE=usbd_next_prj.conf
```

* Output firmware: `build/zephyr/zephyr.hex`

## 4. Flash the Firmware

### Using nRF Util (DFU package)

```bash
# Generate DFU package
nrfutil pkg generate --hw-version 52 --sd-req 0x00 --application build/zephyr/zephyr.hex --application-version 1 app.zip

# Flash to BL654
nrfutil device program --firmware app.zip --traits nordicDfu
```

## 5. Verify USB HCI Operation

1. Plug the BL654 USB dongle into a Linux machine.
2. Check kernel messages:

```bash
dmesg | grep -i bluetooth
```

3. List Bluetooth controllers:

```bash
hciconfig
```

4. Bring up the interface:

```bash
sudo hciconfig hci0 up
```

5. Scan for BLE devices:

```bash
bluetoothctl
scan on
```

## 6. Summary

Flashing the Zephyr `hci_usb` firmware onto the BL654 turns it into a standard USB Bluetooth dongle. Linux recognizes it via BlueZ, enabling BLE and classic Bluetooth applications.
