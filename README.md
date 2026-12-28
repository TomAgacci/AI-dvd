Rom Coefficient
https://mega.nz/file/IP0WUKDQ#RaSrebh1t3cR4h5Qnvxi-w-3QLtJRIWsbZJVEjui59g

Rom Mathematical Coefficient Hex
https://mega.nz/file/VbV3QBTZ#sadSEuaPl8dSwIcLGnvWA9niYAjB846IbAUbcKJNOGw

Rom Honrom8k
https://mega.nz/file/5GVBQSaL#dIiDjZl6j9EZtnrygLcbPlCLZSQVtZFBTT07g7Zdc8s

Final alpha dev- AI DVD
https://mega.nz/file/BCdRyIAK#ahUrwqdGSd9M7UU8iByW9FY7OkjXstHtAR5ui8vFHd4

Distortion Fix 240/480 interlace scan
https://mega.nz/file/FCNQwaBC#LLldYs8U-G1yCPcVig0047A0wsOd10rMlv3FUAxT4U4

AI-DVD Testbench
https://mega.nz/file/Yf1FRBZa#JkPNMMe7wsaSOAnA7wh2WTai6RaT9AakkuSZHsQEGvo

Complete HON Motion32 RTL v.4
https://mega.nz/file/pHVgEKbS#JbWFgjngStVdWrbaoMZO01zgrFhZSVH0_9h6LbbFgQM

Complete HON Motion32 Source
https://mega.nz/file/8LcVXADI#LDkkxDlylB0MjaRJAwNFOxHmfS4RJdvcWFfOQprievc

AI DVD HON DUAL FIELD
https://mega.nz/file/sbN12SKR#FV3tkIx5h_qbM4EhAWRv20EYIjAVLJbD_IB_AXx-3F8

AI DVD HON HD32
https://mega.nz/file/xeNEHAJR#Nq0dlNGJZ3hVcQ9_AmZDMktYmaiFP1MiwEM3y2Z8y9o

v.8 Mirror
https://mega.nz/file/1akgTTRS#EcsjIGFbaewypuvW55g7xeh1EJuLhJ2bk51wObxoAMw

# AI DVD - Zero Circle HON-HD32

## Quantitative 480i to 8K Picture Reconstruction

Version: HON-HD32
License: GNU GPL v3.0 or later
SPDX-License-Identifier: GPL-3.0-or-later
Target chipset: MediaTek MT1389DE
Additional RAM target: 32 KiB
Maximum output: 7680 x 4320

---

## 1. Project Description

AI DVD is an experimental quantitative video reconstruction
system designed to upscale standard-definition DVD images
to 8K resolution.

The project combines:

- Zero Circle mathematical reconstruction.
- Hand of Nature (HON) pattern correlation.
- Dominant color denominator analysis.
- Quantitative missing-pixel deduction.
- Virtual Ohm-correlated pulse memory.
- Subpixel contour reconstruction.
- Nonlinear color coverage refinement.
- Continuous scanline processing.

The objective is to reconstruct higher-definition picture
information without requiring a complete 8K frame buffer,
large additional RAM allocations or a separate general-
purpose processor in the intended fixed-function design.

---

## 2. Supported Resolutions

| Format | Resolution |
|---|---|
| NTSC DVD | 720 x 480i |
| Square-pixel 4:3 source | 640 x 480 |
| PAL DVD | 720 x 576i |
| HD | 1920 x 1080 |
| 4K | 3840 x 2160 |
| 8K | 7680 x 4320 |

A 4:3 image reconstructed to 8K occupies 5760 x 4320
active pixels, with 960-pixel borders on either side.

A 16:9 image can occupy the complete 7680 x 4320 raster.

The current reconstruction core accepts progressive
RGB24 scanlines. Live interlaced decoding must be handled
by an upstream deinterlacing circuit.

---

## 3. System Architecture

```text
DVD DISC
    |
    v
MEDIATEK MT1389DE
    |
    v
480i VIDEO DECODING
    |
    v
DEINTERLACING
    |
    v
PACKED OHM PULSE MEMORY
    |
    v
ROLLING SCANLINE STORAGE
    |
    v
HON QUANTITATIVE REDUCTION
    |
    v
DOMINANT COLOR CORRELATION
    |
    v
ZERO CIRCLE PICTURE FILL
    |
    v
NONLINEAR CONTOUR REFINEMENT
    |
    v
STREAMING PIXEL OUTPUT
    |
    v
7680 x 4320p VIDEO
```

The capture, deinterlacing and physical 8K output interfaces
remain hardware integration tasks.

---

## 4. Zero Circle Pulse Memory

The pulse-memory system uses virtual electrical quantities
to encode and regenerate binary values.

Let:

    b = original 8-bit binary value
    R = virtual resistance
    V = virtual voltage
    I = virtual current
    P = virtual power
    N = virtual pulse count

Equations:

    R = 256 - b
    V = 16
    I = V / R
    P = V * I
    P = V^2 / R
    N = R

Binary regeneration:

    b = 256 - N

Packed memory representation:

    M = R - 1
    M = 255 - b
    b = 255 - M

The packed representation avoids storing entire pulse
waveforms.

This mapping is reversible but does not independently
compress arbitrary binary data.

Actual memory reduction is achieved through scanline
reuse, compact mathematical tables and streaming output.

All electrical quantities are virtual. The system does not
require a physical electricity meter or mains connection.

---

## 5. HON: Hand of Nature Reconstruction

HON is the project's name for source-derived mathematical
pattern deduction.

The source image supplies examples of its own structures,
color transitions and recurring detail.

Define:

    S = source image
    D = quantitative reduction
    L = reduced image
    U = reconstruction function
    R = missing-detail residual

    L = D(S)

    R = S - U(L)

The reconstruction estimates missing information using
directionally correlated residual patterns.

    H = B + C * R

Where:

    H = reconstructed pixel
    B = base pixel estimate
    C = confidence coefficient
    R = learned residual

The current C implementation learns local residuals from
preceding 3 x 3 source-image regions.

HON is a statistical reconstruction method, not an external
physical force or a guarantee of exact missing information.

---

## 6. Hybrid Color Reconstruction

The color reconstruction system originated from the
Zero Circle v0.8 color-denominator concept.

Normalized color ratios:

    T = R + G + B

    Cr = R / (T + epsilon)
    Cg = G / (T + epsilon)
    Cb = B / (T + epsilon)

These ratios describe relative color composition.

The current HON-HD32 implementation uses a bounded,
integer-based approximation through local RGB endpoints.

Define:

    A = local dark color endpoint
    B = local light color endpoint
    P = estimated intermediate color
    D = B - A

Color coverage projection:

    t = dot(P - A, D) / dot(D, D)

Reconstructed color:

    Q = A + t * (B - A)

The coverage value is constrained to the range 0 to 1.

This allows intermediate pixels to be reconstructed
according to local color relationships and estimated
object boundaries.

---

## 7. Higher Definition Contour Refinement

HON-HD32 applies nonlinear coverage refinement rather
than relying exclusively on linear interpolation.

The normalized refinement function is:

    F(t) = 3t^2 - 2t^3

The integer implementation uses a coverage range of
0 through 256.

    F(t) = t^2 * (768 - 2t) / 65536

This improves the definition of certain color boundaries
while limiting reconstructed values to a valid color range.

Applications include:

- Lettering and numbers.
- Fine object contours.
- Curved boundaries.
- Surface texture transitions.
- Color separation.
- DVD subtitle reconstruction.

---

## 8. Quantitative Zoom Scanning

An experimental Zoom32 mode evaluates nine subpixel
positions within each output pixel.

```text
+---+---+---+
| A | B | C |
+---+---+---+
| D | E | F |
+---+---+---+
| G | H | I |
+---+---+---+
```

Each position is reconstructed using local color and
HON pattern correlations.

The virtual magnified image does not require a complete
memory buffer.

The experimental averaging-based Zoom32 mode performed
slightly worse than the standard color hybrid in the
controlled text test.

HON-HD32 therefore uses direct high-resolution contour
reconstruction as its preferred processing method.

---

## 9. Fixed 32 KiB Memory Architecture

| Memory component | Bytes |
|---|---:|
| Three packed RGB scanlines | 6480 |
| HON residual tables | 1728 |
| Pattern counters | 64 |
| Streaming output buffer | 768 |
| Stack reservation | 4096 |
| Hardware interface reserve | 19632 |
| Total | 32768 |

Persistent reconstruction state:

    9040 bytes

Available additional memory after persistent state:

    23728 bytes

The reconstruction core uses:

- No dynamic heap allocation.
- No full-frame buffer.
- No floating-point arithmetic.
- No external mathematical libraries.
- Fixed-size memory structures.
- Integer calculations.
- Reusable scanline buffers.

The host compiler reported 352 bytes of stack usage
for the HON-HD32 reconstruction function.

Complete embedded-system memory consumption remains
subject to target compiler and hardware verification.

---

## 10. 480-Line to 8K Reconstruction Test

Test subject:

    Single cupcake with colorful frosting decorations.

Input:

    Width: 640
    Height: 480
    Pixels: 307200
    Aspect ratio: 4:3

Output:

    Width: 7680
    Height: 4320
    Pixels: 33177600
    Active width: 5760
    Active height: 4320
    Color format: RGB24

Active picture expansion:

    Horizontal: 9x
    Vertical: 9x
    Total: 81x

Complete output raster expansion:

    108x

Uncompressed output:

    99532800 bytes

The test used a static simulation of 480i by separating
and recombining the even and odd source-image lines.

PNG dimensions and file integrity were verified.

---

## 11. Text Reconstruction Benchmark

Controlled source:

    320 x 180

Reference:

    800 x 450

| Engine | PSNR |
|---|---:|
| Bicubic | 23.50 dB |
| HON32 v0.11 | 23.50 dB |
| Hybrid Color + HON32 | 23.87 dB |
| Zoom32 | 23.77 dB |
| HON-HD32 direct | 24.21 dB |
| HON-HD32 8K, reduced for scoring | 24.25 dB |

The higher-definition reconstruction demonstrated
approximately 8.4 percent lower mean squared error
than the previous color hybrid on this test.

PSNR measures reconstruction accuracy, not guaranteed
character recognition or text legibility.

---

## 12. Source Files

    hon_hd32.c
        Main integer reconstruction engine.

    hon_hd32.su
        Compiler stack-usage report.

    HON_HD32_README.md
        Project documentation.

    HON_HD32_text_8K.png
        Full-resolution text reconstruction.

    HON_HD32_preview.png
        Reduced text reconstruction preview.

Additional demonstration images:

    HON_HD32_single_cupcake_8K.png
    HON_HD32_single_cupcake_comparison.png

---

## 13. Compilation

Requirements:

- C compiler supporting C11.
- GCC or compatible compiler.
- RGB24 source image data.

Compile:

```bash
gcc -std=c11 -O2 -Wall -Wextra \
    -DHOST_TEST hon_hd32.c -o hon_hd32
```

Generate compiler stack report:

```bash
gcc -O2 -fstack-usage \
    -DHOST_TEST hon_hd32.c -o hon_hd32
```

---

## 14. Running a 480-Line to 8K Test

The source must be headerless RGB24 data.

```bash
./hon_hd32 640 480 7680 4320 5760 \
    < input.rgb > output.rgb
```

Argument format:

    hon_hd32
    INPUT_WIDTH
    INPUT_HEIGHT
    OUTPUT_WIDTH
    OUTPUT_HEIGHT
    ACTIVE_OUTPUT_WIDTH

For 16:9 anamorphic DVD reconstruction:

```bash
./hon_hd32 720 480 7680 4320 7680 \
    < input.rgb > output.rgb
```

For 4:3 DVD reconstruction:

```bash
./hon_hd32 720 480 7680 4320 5760 \
    < input.rgb > output.rgb
```

The caller must provide correctly decoded progressive
scanlines and select the appropriate display aspect ratio.

---

## 15. Embedded Integration

Compile the reconstruction core without HOST_TEST.

Provide hardware-specific callbacks for:

    readrow()
    writebytes()

The input callback supplies decoded RGB24 scanlines.

The output callback transfers generated pixel blocks
to the video-output circuitry.

The input and output interfaces must provide appropriate
flow control and remain within the available memory budget.

The intended final architecture uses fixed-function
mathematical circuitry rather than an additional
general-purpose CPU.

---

## 16. MediaTek MT1389DE Integration

The original MediaTek chipset remains responsible for:

- DVD decoding.
- MPEG video decompression.
- Disc navigation.
- Audio processing.
- Original firmware operations.

The Zero Circle reconstruction engine operates after
video decoding.

The current C source is a mathematical reference for
future fixed-function FPGA or dedicated logic.

It is not a directly flashable MediaTek firmware ROM.

An 8K-capable physical video-output interface is required.

---

## 17. Development Status

| Component | Status |
|---|---|
| Virtual pulse memory mapping | Implemented |
| Rolling scanline storage | Implemented |
| Integer HON reconstruction | Implemented |
| Dominant color refinement | Implemented |
| Nonlinear contour refinement | Implemented |
| Fixed-size memory structure | Verified |
| 8K PNG generation | Verified |
| Controlled text testing | Completed |
| Static 480i simulation | Completed |
| Live motion deinterlacing | Pending |
| FPGA synthesis | Pending |
| Complete 32 KiB hardware verification | Pending |
| MT1389DE physical integration | Pending |
| Real-time 8K output | Pending |

---

## 18. Reconstruction Limitations

AI DVD generates estimated high-resolution information
from observed lower-resolution content.

It cannot guarantee exact recovery of information that
was completely removed during the original DVD encoding.

An image with 8K pixel dimensions is not necessarily
equivalent to native optical 8K photography.

The purpose of Zero Circle HON-HD32 is to maximize
practical reconstruction quality while minimizing
additional working memory.

---

## 19. License

SPDX-License-Identifier: GPL-3.0-or-later

This program is free software: you can redistribute it
and/or modify it under the terms of the GNU General Public
License as published by the Free Software Foundation,
either version 3 of the License, or (at your option)
any later version.

This program is distributed in the hope that it will be
useful, but WITHOUT ANY WARRANTY; without even the implied
warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR
PURPOSE.

See the GNU General Public License for more details.

The complete license is supplied in the COPYING file.

https://www.gnu.org/licenses/gpl-3.0.html

---

AI DVD
ZERO CIRCLE
HON-HD32
QUANTITATIVE PICTURE RECONSTRUCTION
32 KiB PULSE MEMORY
480i TO 8K


OLD
-----------------------------------------------------------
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
