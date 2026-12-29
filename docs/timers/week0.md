# Week 0 – SHAKTI SoC Build (Task 4)

**Team:** T05 – PWM Timers and Watchdog  
**Member:** Pravartak Bais  
**Platform:** VSDSquadron FM Kit (iCE40UP5K-SG48)  
**Environment:** Ubuntu 24.04 on WSL2

## 1. Objective

To build the SHAKTI E-class SoC using the provided FM Kit source and verify successful FPGA synthesis, place-and-route and timing performance.

## 2. Tools Used

| Tool | Version |
|---|---|
| Yosys (YOWASP) | 0.72.0.0.post1310 |
| nextpnr-ice40 (YOWASP) | 0.11.1.0.post826 |
| Icarus Verilog | 12.0 |
| RISC-V GCC | 13.2.0 |
| IceStorm tools | Installed |

## 3. Build Procedure

1. Extracted the provided SHAKTI VSDSquadron FM Kit source.
2. Entered the `fm_kit` directory.
3. Checked the required tool installations using `make check-tools`.
4. Installed and configured the YOWASP versions of Yosys and nextpnr.
5. Executed `make clean`.
6. Executed `make hardware`.
7. Verified timing and resource utilisation from `build/pnr.log`.

## 4. Results

**Maximum core clock frequency:** 14.21 MHz  
**Required frequency:** 12.00 MHz  
**Timing status:** PASS

### FPGA Resource Utilisation

| Resource | Used | Available | Utilisation |
|---|---:|---:|---:|
| Logic cells (ICESTORM_LC) | 4365 | 5280 | 82% |
| RAM blocks (ICESTORM_RAM) | 20 | 30 | 66% |

## 5. Generated Build Files

- `base.asc`
- `pnr.log`
- `seed.mem`
- `synth.log`
- `vsd_shakti_top.json`

## 6. Conclusion

The SHAKTI E-class SoC was successfully synthesized and implemented using the FM Kit source. The final place-and-route result achieved a maximum core clock frequency of 14.21 MHz, passing the required 12 MHz timing constraint.

**Note:** Physical FPGA programming and USB-UART verification have not yet been performed because an FPGA board was unavailable.

## 7. Evidence

Build terminal screenshots are stored in the `evidence/` directory.
