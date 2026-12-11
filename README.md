# hp-zbook-fan

Linux hwmon driver for the fans on the **HP ZBook Studio G8** (board ID `8873`). It reports fan RPM and lets you switch the EC fan mode.

Stock Linux shows nothing useful here. `hp-wmi` exposes only `pwm1_enable`, and the firmware rejects every value with `EINVAL`. No fan RPM is visible at all.

## Upstream status

Fan speed readout has been submitted to the mainline kernel for the in-tree `hp-wmi` driver. It is **awaiting review**.

- **v2** (2026-12-11, [`upstream/v2/`](upstream/v2/)) is the current version, with 2 patches:
  1. `platform/x86: hp-wmi: Move legacy fan speed fallback into helper`: a preparatory refactor with no functional change.
  2. `platform/x86: hp-wmi: Add fan speed readout for ZBook Studio G8`: `fan1_input`/`fan2_input` on hp-wmi's hwmon device, read through the firmware's thermal status WMI query (0x28, page 7) instead of raw EC registers. `pwm1_enable` stays hidden on this board.
- **v1** (2026-11-22, [`upstream/v1/`](upstream/v1/)) also had a patch mapping `pwm1_enable` 0 ("full speed") to EC fan mode 1. It was dropped in v2 because mode 1 turned out not to be a fixed full speed (see below).

The upstream driver offers readout only: no fan mode switching and no `fanN_target`. Track the series on [lore.kernel.org](https://lore.kernel.org/platform-driver-x86/?q=ZBook+Studio+G8).

Once it reaches your distribution's kernel, you can use `hp-wmi` for fan speeds. Keep this module if you want `fan_mode` or `fanN_target`. If not, uninstall it with `sudo dkms remove hp-zbook-fan/1.0 --all`.

## What it provides

`sensors` (lm_sensors) and other hwmon tools pick up these files:

| sysfs file | meaning |
|---|---|
| `fan1_input`, `fan2_input` | current RPM (CPU fan, GPU fan) |
| `fan1_target`, `fan2_target` | RPM target the EC is currently aiming for |
| `fan_mode` (rw) | EC fan curve: `0` = default, `1` = more aggressive, `2` = alternative (see below) |

```sh
d=$(dirname $(grep -l hp_zbook_fan /sys/class/hwmon/*/name))
cat $d/fan1_input
echo 1 | sudo tee $d/fan_mode   # more aggressive curve
echo 0 | sudo tee $d/fan_mode   # back to auto
```

The mode survives suspend/resume: the driver writes it back on resume. To set the mode at boot, use the module option `mode=` (e.g. `options hp_zbook_fan mode=0` in `/etc/modprobe.d/`).

## What the fan modes do

None of the modes is a fixed fan speed. Each selects a fan curve that still follows temperature, so the same mode gives different RPM depending on how warm the machine is and whether it runs on AC or battery. Measured fan 1 targets:

| Conditions | mode 0 | mode 1 | mode 2 |
|---|---|---|---|
| Nov 22, CPU ~56 °C, idle (power source not recorded) | ~3700–4000 | ~4700 | ~4000 |
| Dec 11, AC, CPU ~45 °C, idle | ~3100 | ~3450 | ~2450 |
| Dec 11, AC, mode 1 under full CPU load | | 3100 → 3850 within 60 s | |

Mode 1 is consistently faster than the default curve, so use it when you want more cooling. Mode 2 isn't consistent: it matched the default curve in November and ran below it in December. Treat it as experimental.

## Limitations: no arbitrary PWM

The EC firmware does not accept a raw duty cycle or RPM target from the OS. These were all tested on BIOS T92 01.25.00 and had no effect:

- writing the target registers `FTGC`/`FT2C` (0x2F/0x36), even repeatedly every 50 ms. The EC owns them.
- `MFAC`/`CFAN` (0xD5/0xD6, the DSDT's `KFCL`/`KSFS` path). Writes are dropped.
- `SFSD` (PWM0 in EC shared memory). The method runs but nothing changes.
- the zone temperature override path (`CRZN`/`TEMP`).

The only fan control the EC honours is the per-fan mode nibble in `AFAN` (0x2D). The DPTF `IETM.IMOK` method writes the same register. Values above 2 are rejected.

## EC register map (from DSDT)

| reg | name | use |
|---|---|---|
| 0x2D | AFAN | fan mode, low nibble fan 1, high nibble fan 2 (0..2) |
| 0x2E | FRDC | fan 1 tach period, RPM = 245760 / value |
| 0x2F | FTGC | fan 1 target period (read-only) |
| 0x35 | FR2C | fan 2 tach period |
| 0x36 | FT2C | fan 2 target period (read-only) |

## Install (DKMS)

```sh
sudo dnf install dkms kernel-devel   # or your distro's equivalent
sudo cp -r . /usr/src/hp-zbook-fan-1.0
sudo dkms install hp-zbook-fan/1.0
echo hp_zbook_fan | sudo tee /etc/modules-load.d/hp_zbook_fan.conf
sudo modprobe hp_zbook_fan
```

The module loads only on boards with DMI vendor HP and board name `8873`. Other HP business laptops with the same DSDT layout may work if you add their board ID, but that is untested.

All EC access goes through the kernel ACPI EC driver (`ec_read`/`ec_write`), so it cannot collide with firmware ACPI accesses.

Use at your own risk.
