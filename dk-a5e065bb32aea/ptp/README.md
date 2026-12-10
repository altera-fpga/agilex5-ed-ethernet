# Altera Agilex 5 Precision Time Protocol (IEEE 1588) System Example Design

System Example Design for the [Agilex 5 FPGA E-Series 065B Premium Development Kit (DK-A5E065BB32AEA)](https://www.altera.com/products/devkit/po-3284/agilex-5-fpga-e-series-065b-premium-development-kit) demonstrating 2-port 10G PTP (IEEE 1588) with HPS, MSGDMA, and packet switch.

## Description

The 2-port 10G PTP System Example Design demonstrates IEEE 1588v2 with hardware timestamping on the Agilex™ 5 065B Premium Development Kit, with an HPS-hosted PTP software stack.

## Project Details

- **Family**: Agilex 5
- **Quartus Version**: 26.3
- **Patch Number**: Unknown
- **Development Kit**: [DK-A5E065BB32AEA](https://www.altera.com/products/devkit/po-3284/agilex-5-fpga-e-series-065b-premium-development-kit)
- **Device Part**: A5ED065BB32AE4S
- **Category**: HPS, Ethernet
- **URL**: https://github.com/altera-fpga/agilex5-ed-ethernet
- **Design Package**: dk-a5e065bb32aea-ptp-2p10g.zip

## Documentations

- **Title**: Design and Build Readme
**URL**: https://github.com/altera-fpga/agilex5-ed-ethernet/blob/rel/26.3/dk-a5e065bb32aea/ptp/README.md
- **Title**: Software / Yocto Build Readme
**URL**: https://github.com/altera-fpga/agilex5-ed-ethernet/blob/rel/26.3/dk-a5e065bb32aea/ptp/software/yocto_linux/README.md

## Dependency

- Altera Quartus Prime Pro (see Release Notes for the supported version)
- Software / Yocto: [software/yocto_linux/README.md](software/yocto_linux/README.md)

## Compiling via Makefile (hardware and software)

The top level Makefile is in the design root (`ptp/`). The Quartus project (`top.qpf` / `top.qsf`) lives in `synth/`.

Run `make help` from `ptp/` for the public build targets and common commands.

Public stem: `dk-a5e065bb32aea-baseline-ptp10G`  
Hardware revision (SOF / RBF basename): `agilex5-dk-a5e065bb32aea_gsrd_ghrd_PTP_2P10G` (`REVISION_NAMES` in `project_config.mk`).

**Full build (hardware and software):**

```bash
make dk-a5e065bb32aea-baseline-ptp10G-all
```

This builds the hardware SOF, generates its core RBF, then builds the Yocto SD
software image. The FSBL-inserted SD SOF and QSPI/JIC outputs are generated
separately by `make sd-postprocess`.

**Hardware build only:**

```bash
make dk-a5e065bb32aea-baseline-ptp10G-build
```

This calls `synth/Makefile` (`make -C synth all`) and then copies `synth/output_files/top.sof`
to `output_files/agilex5-dk-a5e065bb32aea_gsrd_ghrd_PTP_2P10G.sof` for the install and software targets.

**Software build only**, after the hardware build generates the required SOF (core RBF is produced automatically):

```bash
make dk-a5e065bb32aea-baseline-ptp10G-software-yocto_linux_sd-build-sw
```

This runs `quartus_pfg` to create the core RBF, then
`software/yocto_linux/build.sh <core.rbf> sd`.
The KAS build includes this module's `meta-custom` layer, whose U-Boot environment
append sets `bootfile=kernel_sed.itb` and the SD root device to `/dev/mmcblk0p2`.

**Install core RBF only** (SOF + `quartus_pfg` → `install/binaries/`):

```bash
make dk-a5e065bb32aea-baseline-ptp10G-install-core-rbf
```

Yocto design selection (`ETH_DESIGN`, default `PTP_2P10G`), RBF/DTB names, and kas details:
[software/yocto_linux/README.md](software/yocto_linux/README.md).

## Directory structure

```text
ptp/
+-- Makefile / project_config.mk / swbuild_config.mk
+-- src/                        # HARDWARE - RTL / Qsys / custom IP
+-- synth/                      # HARDWARE - Quartus project + Makefile
|   +-- output_files/
+-- verification/               # HARDWARE - UVM TB
+-- software/
    +-- yocto_linux/            # SOFTWARE - see software/yocto_linux/README.md
```

| Path | Role |
|------|------|
| `src/` | RTL, Qsys, custom IP |
| `synth/` | Quartus project and compile `Makefile` |
| `verification/` | UVM testbench and regressions |
| `software/yocto_linux/` | Yocto / KAS BSP |

## Hardware compile only from synth folder (`synth/Makefile`)

From `ptp/synth/`:

```bash
make all
```

Also available: `make synth`, `make compile`, `make asm`, `make clean`. Outputs under `synth/output_files/` (SOF name is `top.sof`).

The top-level Makefile copies that SOF to
`output_files/agilex5-dk-a5e065bb32aea_gsrd_ghrd_PTP_2P10G.sof` and generates the matching
`.core.rbf` for Yocto.

## Programming files (SOF + FSBL)

`u-boot-spl-dtb.hex` comes from the Yocto deploy images after a Yocto build.

After a Yocto build:

```bash
cd synth/
quartus_pfg -c -o hps=on \
  -o hps_path=../software/yocto_linux/build/tmp/deploy/images/agilex5e/u-boot-spl-dtb.hex \
  output_files/top.sof \
  output_files/top.rbf
```

Or use the revision-named SOF produced by the top-level Makefile under `output_files/`.
To run the repository's full SD post-processing flow, including generation of the
HPS and core RBFs from the Yocto SPL HEX, run from the project root:

```bash
make sd-postprocess
```

This writes `qspi_helper.hps.jic`, `ghrd.hps.jic`, `ghrd.hps.rbf`, and
`ghrd.core.rbf` under `software/yocto_linux/build/tmp/deploy/images/agilex5e/`
and copies them into `install/binaries/software/yocto_linux_sd/`. The target is
also listed by `make help`.

## Verification (UVM)

See [verification/README.txt](verification/README.txt).

## Software

Software overview (board setup, FSBL, optional standalone kernel/ATF/U-Boot builds):  
**[software/README.md](software/README.md)**.

Yocto / KAS, `ETH_DESIGN`, RBF/DTB names, `build.sh`, binaries:  
**[software/yocto_linux/README.md](software/yocto_linux/README.md)**.
