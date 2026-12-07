# Oculus Overclock

(Made for V50 Firmware) A Magisk module for the **Oculus Quest 1** (`monterey`) that locks the CPU and GPU to **Level 4** (maximum Snapdragon 835 performance) while actively monitoring battery temperature and charge levels to prevent overheating and sudden battery drop-offs.

> [!WARNING]
> **USE AT YOUR OWN RISK.**
> Locking CPU/GPU levels to Level 4 increases heat output, fan noise, and battery wear on Quest 1 hardware. While this module includes automated thermal throttling and an emergency shutdown failsafe, **you are solely responsible for any hardware damage, battery degradation, or data loss.** Never leave your headset unattended while charging or running heavy workloads with this module enabled.

---

## Features

- **Dynamic Level 4 Lock:** Continuously enforces `debug.oculus.cpuLevel=4` and `debug.oculus.gpuLevel=4` so HorizonOS doesn't silently downclock your headset mid-game.
- **3-Stage Thermal Protection:**
  - **Warm (`≥ 40.0°C`):** Steps CPU/GPU down to **Level 3** and sends an in-VR notification.
  - **Pretty Toasty (`≥ 44.0°C`):** Throttles CPU/GPU down to **Level 2** and sends an in-VR notification.
  - **YEOUCH! (`≥ 48.0°C`):** Sends a critical alert and triggers a clean system shutdown (`reboot -p`) after 5 seconds to protect the battery.
- **Low-Battery Failsafe:** When battery drops to **`≤ 10%`** while unplugged, drops CPU/GPU to **Level 3** and alerts you to plug in a charger before resuming Level 4.
- **Live Config Reloading:** Edit thresholds on the fly without needing to reboot or reflash.

---

## Requirements

- **Oculus Quest 1** (bootloader unlocked & rooted with **Magisk v20.4+**)
- ADB access (for configuration/logs)

---

## Installation

1. Download the latest `OculusOverclock-v1.0.zip` from the [Releases](../../releases) page.
2. Transfer the zip to your Quest 1 (e.g., `/sdcard/Download/`).
3. Open the **Magisk** app on your headset.
4. Go to **Modules** → **Install from storage** and select `OculusOverclock-v1.0.zip`.
5. Reboot your headset.

---

## Configuration

You can customize temperature and battery thresholds at any time by editing:
```text
/data/adb/modules/oculus_overclock/config.sh
