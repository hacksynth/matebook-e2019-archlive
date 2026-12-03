# Huawei MateBook E 2019 Mainline v7.3.5 Patch Series

Base tree: `linux-stable` tag `v7.3.5`, commit
`988117cc1bb17338c586a4e21ade88b5397eac33`.

Apply in numerical order:

```sh
patch -p1 < 0001-arm64-dts-qcom-sdm850-planck-add-ec.patch
patch -p1 < 0002-platform-arm64-huawei-planck-ec.patch
patch -p1 < 0003-power-supply-huawei-planck-battery.patch
patch -p1 < 0004-usb-typec-ucsi-huawei-planck.patch
patch -p1 < 0005-arm64-dts-qcom-sdm850-planck-touchscreen-pm.patch
patch -p1 < 0006-usb-dwc3-qcom-skip-l2-check-without-host-wakeup.patch
patch -p1 < 0007-arm64-dts-qcom-sdm850-planck-link-ec-backlight.patch
```

The series contains:

| Patch | Content |
|---|---|
| `0001` | EC node, GPIO 40 level-low IRQ, USB-C connector and DT graph links |
| `0002` | EC transport, lid input, backlight, auxiliary devices and Kconfig |
| `0003` | Battery/adapter power supplies |
| `0004` | UCSI and DisplayPort HPD |
| `0005` | Touchscreen on `goodix,gt7375p`: real regulators, reset GPIO, panel follower |
| `0006` | `dwc3-qcom`: only check HS-PHY L2 state on host wakeup suspend |
| `0007` | Link the eDP panel backlight to the Planck EC |

`0005` requires `CONFIG_I2C_HID_OF_GOODIX` (enabled as a module by
`configs/kernel.planck.fragment`). It replaces the plain `hid-over-i2c` binding
because BIOS 1.16 powers the Goodix GXTP7380 from LDO28A/LDO6A with an
active-low reset on TLMM GPIO 99 and advertises no wake capability; without
regulator/reset sequencing `i2c_hid_core_pm_resume()` fails with `-EIO` on every
`s2idle` wakeup while the display is off.

`0006` silences the spurious `port-1 HS-PHY not in L2` error that
`dwc3_qcom_suspend()` logs on every suspend cycle in peripheral mode, or in host
mode without `device_may_wakeup()`.

`0007` lets the EC drive panel brightness (including full power-off on blank)
instead of relying on the panel's own PWM backlight node.

All seven patches pass `git apply --check -p1` against a clean v7.3.5 tree, in
the order above.

The resulting drivers compile as ARM64 modules:

```text
drivers/platform/arm64/huawei-planck-ec.ko
drivers/power/supply/huawei-planck-battery.ko
drivers/usb/typec/ucsi/ucsi_huawei_planck.ko
drivers/hid/i2c-hid/i2c-hid-of-goodix.ko
```

The local compile used a modules-only v7.3.5 tree, so `modpost` was invoked with
`KBUILD_MODPOST_WARN=1`: unresolved core-kernel symbols are expected without a
built `vmlinux`. The built modules carry `vermagic=7.3.5-dirty`, and no C
compiler warning was emitted for the three Planck drivers.

The patched board DTS also compiles with `dtc`; its EC interrupt cells resolve
to GPIO 40 and `IRQ_TYPE_LEVEL_LOW`.

No hardware access or EC write was performed.

## Source of the series

The same base commit is used by the Android port
(`planck-android/patches/kernel`). `0002`, `0004`, `0005`, `0006` and `0007`
carry the fixes found while bringing that port up: the EC driver now serialises
all I2C transfers at a single choke point, the UCSI notifier tolerates a
connector-less UCSI core and walks `adev->dev.parent` for the connector node,
and the two DTS patches wire touchscreen power sequencing and EC backlight.
