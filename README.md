AI DVD HON HD32
https://mega.nz/file/xeNEHAJR#Nq0dlNGJZ3hVcQ9_AmZDMktYmaiFP1MiwEM3y2Z8y9o

v.8 Mirror
https://mega.nz/file/1akgTTRS#EcsjIGFbaewypuvW55g7xeh1EJuLhJ2bk51wObxoAMw

# Zero Circle Pulse Memory (ZCPM-32)

**Version:** 0.2 | **License:** GPL-3.0-or-later | **Status:** Experimental FPGA prototype

## Overview

ZCPM-32 is a ROM-controlled pulse-memory coprocessor research project intended for use alongside the MediaTek MT1389DE DVD decoder. Its goal is to reconstruct standard-definition video into higher-resolution progressive images using virtual electrical correlations, compact mathematical instructions, and streaming spatial reconstruction.

The long-term target is 7680 × 4320 output with approximately 32 KiB of additional writable memory, without storing an entire 8K frame. The present RTL implements byte-packet capture and replay, not a complete video pipeline.

## Architecture

- MediaTek MT1389DE retains its original firmware, SDRAM and DVD decoding functions.
- Video capture bridge converts supported DVD output to a digital pixel stream.
- ZCPM core contains a constant instruction ROM, 32,768-byte RAM array and virtual Ohm pulse generator.
- Proposed streaming radial reconstruction stage generates destination pixels from nearby source samples.
- Proposed HDMI 2.1 subsystem provides final 8K output.

## Mathematical model

For byte `b` in 0–255, virtual resistance is `R = 256 - b`. With virtual voltage `V = 16`, current is `I = V/R` and power is `P = V*I`. Exact byte recovery uses `b = 256 - R`.

A digital phase accumulator generates diagnostic pulses from the virtual resistance. The electrical quantities are numerical representations, not measurements of mains electricity. The pulse mapping itself does not compress information; compression is provided by pattern instructions and raw-data fallback. Current RTL stores bytes in RAM rather than in physical pulses.

The software image reference uses radial weighted interpolation and bob-style field reconstruction. It can produce an 8K raster but cannot guarantee restoration of details missing from the source.

## Files

| File | Purpose |
| --- | --- |
| `core.v` | ROM-controlled packet capture and replay core |
| `zc_pulse.v` | Standalone pulse, RAM and Ohm modules |
| `boot.bin`, `boot.hex` | Illustrative ROM instruction contents |
| `pulse_codec.py` | CONST/RAW compression reference |
| `radial_reference.py` | Software radial image reconstruction |
| `tb.v` | RTL testbench |
| `Makefile` | Simulation commands |
| `480i_bob.png` | Synthetic input preview |
| `zcpm_comparison.png` | Software comparison image |
| `zcpm_8k_simulated.png` | 7680 × 4320 software result |
| `COPYING` | Full GNU GPL version 3 text |

## Build and test

Install Python 3, NumPy, Pillow, Icarus Verilog and Make. From the extracted project directory:

```sh
python3 -m pip install numpy Pillow
make test
python3 radial_reference.py
```

The last command writes `output.png`. For FPGA development, add `core.v` to a Vivado project, select the actual device, provide board-specific clock and pin constraints, synthesize, and verify timing and resource utilization before programming.

## MT1389DE integration

1. Preserve the original DVD firmware and SDRAM.
2. Verify the board revision, output format and electrical levels.
3. Use an appropriate capture bridge; do not connect analog video directly to FPGA logic.
4. Implement the video stream adapter, clock-domain crossing, line buffers and hardware scaler.
5. Implement audio synchronization and verified output PHY.
6. Validate at 1080p before attempting 4K or 8K.

**Do not flash `boot.bin` into the MT1389DE.** It is not MediaTek machine code. Never connect this prototype directly to mains electricity.

## Verification status

- Python compression round-trip: passed.
- All 256 reversible Ohm mappings: passed.
- Software 8K raster generation: passed with synthetic input.
- ZIP integrity: passed.
- RTL simulation, synthesis, board integration, actual 32 KiB total resource usage and real-time 8K: not verified.
- Compression and radial reconstruction are separate software references, not integrated into the current RTL.

## License

SPDX-License-Identifier: `GPL-3.0-or-later`

The original ZCPM-32 project source is offered under the GNU General Public License, version 3 or (at your option) any later version. You may redistribute and/or modify it under the terms of that license. When distributing covered modified code or binaries, comply with the applicable GPL terms, including corresponding-source obligations.

This program is distributed WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

See [COPYING](COPYING) for the full license text included with the project and the [official GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.en.html). No proprietary MediaTek firmware or third-party proprietary IP is included or relicensed. Confirm copyright attribution before publication.

## References

- [MT1389DE/E example service manual](https://www.manualslib.com/manual/1277297/Hyundai-He-Dx330.html)
- [AMD ZCU104 development platform](https://www.amd.com/en/products/adaptive-socs-and-fpgas/evaluation-boards/zcu104.html)
- [AMD streaming line-buffer guidance](https://docs.amd.com/r/en-US/ug934_axi_videoIP/Line-Buffer-Placement)



OLD
-------------------------------------------------
# AI-dvd
A system for the MediaTek MT1389DE DVD Chip

# Zero Circle Pulse Memory (ZCPM-32)

**Version:** 0.2 | **License:** GPL-3.0-or-later | **Status:** Experimental FPGA prototype

## Overview

ZCPM-32 is a ROM-controlled pulse-memory coprocessor research project intended for use alongside the MediaTek MT1389DE DVD decoder. Its goal is to reconstruct standard-definition video into higher-resolution progressive images using virtual electrical correlations, compact mathematical instructions, and streaming spatial reconstruction.

The long-term target is 7680 × 4320 output with approximately 32 KiB of additional writable memory, without storing an entire 8K frame. The present RTL implements byte-packet capture and replay, not a complete video pipeline.

## Architecture

- MediaTek MT1389DE retains its original firmware, SDRAM and DVD decoding functions.
- Video capture bridge converts supported DVD output to a digital pixel stream.
- ZCPM core contains a constant instruction ROM, 32,768-byte RAM array and virtual Ohm pulse generator.
- Proposed streaming radial reconstruction stage generates destination pixels from nearby source samples.
- Proposed HDMI 2.1 subsystem provides final 8K output.

## Mathematical model

For byte `b` in 0–255, virtual resistance is `R = 256 - b`. With virtual voltage `V = 16`, current is `I = V/R` and power is `P = V*I`. Exact byte recovery uses `b = 256 - R`.

A digital phase accumulator generates diagnostic pulses from the virtual resistance. The electrical quantities are numerical representations, not measurements of mains electricity. The pulse mapping itself does not compress information; compression is provided by pattern instructions and raw-data fallback. Current RTL stores bytes in RAM rather than in physical pulses.

The software image reference uses radial weighted interpolation and bob-style field reconstruction. It can produce an 8K raster but cannot guarantee restoration of details missing from the source.

## Files

| File | Purpose |
| --- | --- |
| `core.v` | ROM-controlled packet capture and replay core |
| `zc_pulse.v` | Standalone pulse, RAM and Ohm modules |
| `boot.bin`, `boot.hex` | Illustrative ROM instruction contents |
| `pulse_codec.py` | CONST/RAW compression reference |
| `radial_reference.py` | Software radial image reconstruction |
| `tb.v` | RTL testbench |
| `Makefile` | Simulation commands |
| `480i_bob.png` | Synthetic input preview |
| `zcpm_comparison.png` | Software comparison image |
| `zcpm_8k_simulated.png` | 7680 × 4320 software result |
| `COPYING` | Full GNU GPL version 3 text |

## Build and test

Install Python 3, NumPy, Pillow, Icarus Verilog and Make. From the extracted project directory:

```sh
python3 -m pip install numpy Pillow
make test
python3 radial_reference.py
```

The last command writes `output.png`. For FPGA development, add `core.v` to a Vivado project, select the actual device, provide board-specific clock and pin constraints, synthesize, and verify timing and resource utilization before programming.

## MT1389DE integration

1. Preserve the original DVD firmware and SDRAM.
2. Verify the board revision, output format and electrical levels.
3. Use an appropriate capture bridge; do not connect analog video directly to FPGA logic.
4. Implement the video stream adapter, clock-domain crossing, line buffers and hardware scaler.
5. Implement audio synchronization and verified output PHY.
6. Validate at 1080p before attempting 4K or 8K.

**Do not flash `boot.bin` into the MT1389DE.** It is not MediaTek machine code. Never connect this prototype directly to mains electricity.

## Verification status

- Python compression round-trip: passed.
- All 256 reversible Ohm mappings: passed.
- Software 8K raster generation: passed with synthetic input.
- ZIP integrity: passed.
- RTL simulation, synthesis, board integration, actual 32 KiB total resource usage and real-time 8K: not verified.
- Compression and radial reconstruction are separate software references, not integrated into the current RTL.

## License

SPDX-License-Identifier: `GPL-3.0-or-later`

The original ZCPM-32 project source is offered under the GNU General Public License, version 3 or (at your option) any later version. You may redistribute and/or modify it under the terms of that license. When distributing covered modified code or binaries, comply with the applicable GPL terms, including corresponding-source obligations.

This program is distributed WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

See [COPYING](COPYING) for the full license text included with the project and the [official GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.en.html). No proprietary MediaTek firmware or third-party proprietary IP is included or relicensed. Confirm copyright attribution before publication.

## References

- [MT1389DE/E example service manual](https://www.manualslib.com/manual/1277297/Hyundai-He-Dx330.html)
- [AMD ZCU104 development platform](https://www.amd.com/en/products/adaptive-socs-and-fpgas/evaluation-boards/zcu104.html)
- [AMD streaming line-buffer guidance](https://docs.amd.com/r/en-US/ug934_axi_videoIP/Line-Buffer-Placement)
