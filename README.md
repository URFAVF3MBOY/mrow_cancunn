# mrow kernel for cancunn

Custom kernel for the **moto g power 5G (2024)** (`cancunn`, MediaTek MT6855 / Dimensity 7020),
built from Motorola's kernel source release `MMI-V1UDS35H.26-14-6-2-9` (Linux 5.10, GKI + MediaTek `mgk_64_k510`).
`uname -r` reports `5.10.240-mrow`.

Everything is built by GitHub Actions; the repo holds only the workflow. The source zip lives in the `source` release.

## Building

Actions → **Build kernel** → *Run workflow*. Inputs:

| Input | Default | Meaning |
|---|---|---|
| `base_defconfig` | `gki_defconfig` | GKI base config |
| `defconfig` | `mgk_64_k510_defconfig` | MediaTek overlay merged on top |
| `lto` | `thin` | `full` (stock, slowest), `thin`, `none` (fastest, also turns off CFI) |
| `device` | `cancunn` | Motorola `ext_config` fragment suffix |
| `build_type` | `none` | extra fragment set: `debug` / `factory` |
| `localversion` | `-mrow` | `uname -r` suffix |
| `extra_config` | *(empty)* | `scripts/config` arguments applied last, e.g. `-e DEVMEM` or `--set-str CMDLINE "..."` |

Each run publishes a `build-N` release containing:
- `kernel-build.zip`: `Image`, `Image.gz`, modules, DTBs, `.config`
- `AnyKernel3-cancunn.zip`: flashable zip (keeps your ramdisk, so root survives)

ccache is kept between runs. Rebuilds with the same config are fast. **Any config change recompiles
almost everything** (every file includes the generated `autoconf.h`), about 25 minutes.

### Example: build for the moto-windows WinPE RAM-disk test
```
extra_config: -e DEVMEM -e STRICT_DEVMEM --set-str CMDLINE "stack_depot_disable=on kasan.stacktrace=off kvm-arm.mode=protected cgroup_disable=pressure cgroup.memory=nokmem mem=7G"
```
`CONFIG_CMDLINE_EXTEND=y` is set, so this string is appended to the bootloader's command line.
(LK ignores the cmdline field in boot.img, so the kernel config is the only place to add arguments.)

## Flashing

- **AnyKernel3 zip**: flash it from the KernelSU / Magisk manager or a kernel flasher app.
- **Raw boot image**: use **fastbootd** (`adb reboot fastboot`, then `fastboot flash boot_a boot.img`) or `dd` as root.
  Bootloader-mode fastboot rejects every boot image on this phone ("Preflash validation failed").
- Back up `boot_a` before flashing anything.

## Ideas / roadmap

- **Overclocking**: on MT6855 the CPU frequency tables live in CSRAM and are driven by the MCUPM firmware
  (`mediatek,cpufreq-hw`). Adding higher OPPs is not just a kernel table edit, so the first step is finding
  where the OPP/voltage tables come from (EEM / CSRAM / preloader).
- GPU DVFS table tuning
- Governor / scheduler tweaks, I/O scheduler options

## License

The kernel source is GPL-2.0 (Motorola / MediaTek / Linux). Builds published here include that source via the `source` release.
