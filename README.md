# SHAKTI-003 | Team T05 – PWM Timers and Watchdog

**Problem Statement:** PS4 (Part B)  
**Work Area:** PWM Timers and Watchdog  
**Team:** T05  
**Team Lead:** Pravartak Bais  
**Sprint Duration:** 21 December 2026 – 31 January 2027

---

## 1. Project Overview

Team T05 is responsible for developing and integrating the PWM Timers and Watchdog peripheral for the SHAKTI-003 SoC.

The project aims to implement six PWM channels, input capture functionality, watchdog timer functionality and complementary PWM outputs with configurable dead time.

The developed peripheral will be integrated into the SHAKTI SoC using the standard peripheral interface and verified through simulation and hardware testing on the VSDSquadron FPGA Mini.

## 2. Team Members

| Name | Role |
|---|---|
| Pravartak Bais | Team Lead |
| Navya Rai | Team Member |
| Navya Singh | Team Member |

## 3. Project Objectives

- Implement six PWM timer channels.
- Integrate the existing SHAKTI PWM cluster (`mkpwm`).
- Develop PWM period and duty-cycle control.
- Implement input capture for pulse-width measurement.
- Develop a watchdog timer with timeout, refresh key and reset request.
- Implement complementary PWM outputs with dead-time insertion.
- Verify functionality through simulation and FPGA hardware testing.
- Demonstrate PWM applications using LEDs, a servo motor and a buzzer.

## 4. Hardware and Development Tools

### Hardware

- VSDSquadron FPGA Mini
- Breadboard and jumper wires
- 3.3 V USB-UART adapter (CH340 or CP2102)
- LEDs and 330 Ω resistors
- Push buttons and slide switches
- 10 kΩ pull-up resistors
- 8-channel, 24 MHz USB logic analyser
- SG90 servo motor
- Passive buzzer
- Separate 5 V servo power supply

### Software

- Yosys – RTL synthesis
- nextpnr – FPGA place and route
- Icarus Verilog – RTL simulation
- RISC-V GCC – Firmware compilation
- Git and GitHub – Version control
- SHAKTI RTL from `shakti_vsdfpga` (`fm_kit` configuration)

## 5. Memory Map and Peripheral Details

According to the SHAKTI-003 Address Map:

| Peripheral | Base Address | End Address | Size | PLIC IRQ |
|---|---|---|---|---|
| PWM 0–5 | `0x0003_0000` | `0x0003_05FF` | 6 × 256 bytes | 22 |
| Watchdog | `0x0005_0000` | `0x0005_00FF` | 256 bytes | 23 |

**PWM output pins:** Any GPIO through the pin multiplexer.

**Top module:** `shakti003_timers`

## 6. Repository Structure

```text
shakti003-t05-timers/
│
├── README.md
│
├── verilog/
│   ├── rtl/
│   │   ├── soc/
│   │   └── timers/
│   │
│   ├── dv/
│   │   ├── timers_pwm/
│   │   ├── timers_capture/
│   │   └── timers_wdt/
│   │
│   └── includes/
│       └── includes.rtl.timers
│
├── fpga/
│   ├── shakti003_fpga_mini.pcf
│   └── timers/
│
├── fw/
│   └── timers/
│       └── pwm_demo/
│
└── docs/
    └── timers/
        ├── week0.md
        └── README.md
```

## 7. Weekly Development Plan

### Week 0 – Development Environment Setup

**Duration:** 21–27 December 2026

**Tasks:**
- Create the T05 GitHub repository.
- Add VSD as a collaborator.
- Install Yosys, nextpnr, Icarus Verilog and RISC-V GCC.
- Build the SHAKTI SoC using the `fm_kit` configuration.
- Flash the VSDSquadron FPGA Mini.
- Verify UART communication and receive the `hello` message through FPGA pin 38 (TX).
- Arrange the required breadboard components.

**Deliverables:**
- GitHub repository skeleton.
- `docs/timers/week0.md`
- Development tool versions.
- FPGA utilisation report.
- Photograph of the running FPGA board.
- Git tag: `week0`.

**Acceptance Criteria:** Repository URL is recorded in the Teams sheet and every team member independently builds and flashes the SoC on their own FPGA board.

**Status:** Accepted (as recorded in the sprint Progress sheet).

---

### Week 1 – PWM Cluster Integration

**Duration:** 28 December 2026 – 3 January 2027

**Tasks:**
- Wrap SHAKTI's existing PWM cluster (`mkpwm`) as a single peripheral slot.
- Integrate the PWM cluster using the standard peripheral port list.
- Map the PWM peripheral at `0x0003_0000`.
- Develop the required RTL wrapper.
- Create simulation testbenches for PWM functionality.

**Deliverables:**
- `verilog/rtl/timers/*.v`
- `verilog/dv/timers_pwm/`

**Acceptance Criteria:** PWM period and duty cycle must be correct in simulation.

**Git tag:** `week1`

---

### Week 2 – PWM Firmware and Hardware Demonstration

**Duration:** 4–10 January 2027

**Tasks:**
- Develop the PWM driver in C.
- Generate a 50 Hz PWM signal for the SG90 servo.
- Generate buzzer tones using PWM.
- Implement LED fading using PWM duty-cycle control.
- Test the demonstrations on the breadboard.

**Deliverables:**
- `fw/timers/pwm_demo/`

**Acceptance Criteria:** All three demonstrations (servo, buzzer and LED fade) must run successfully on the FPGA board.

**Git tag:** `week2`

---

### Week 3 – Input Capture Implementation

**Duration:** 11–17 January 2027

**Tasks:**
- Implement input capture functionality.
- Measure the width of an incoming pulse.
- Develop the required RTL logic.
- Create simulation testbenches.
- Compare the measured pulse width against a logic analyser reading.

**Deliverables:**
- `verilog/rtl/timers/*.v`
- `verilog/dv/timers_capture/`

**Acceptance Criteria:** Measured pulse width must be within one clock tick of the logic-analyser reading.

**Git tag:** `week3`

---

### Week 4 – Watchdog Timer Implementation

**Duration:** 18–24 January 2027

**Tasks:**
- Implement the watchdog peripheral at `0x0005_0000`.
- Develop watchdog timeout functionality.
- Implement the refresh key mechanism.
- Generate a reset request when the watchdog expires.
- Verify normal refresh and timeout behaviour.

**Deliverables:**
- `verilog/rtl/timers/*.v`
- `verilog/dv/timers_wdt/`

**Acceptance Criteria:** The FPGA board must reset when firmware stops refreshing the watchdog.

**Git tag:** `week4`

---

### Week 5 – Complementary PWM and Dead-Time Insertion

**Duration:** 25–31 January 2027

**Tasks:**
- Implement complementary PWM outputs.
- Add configurable dead-time insertion.
- Verify the timing relationship between complementary outputs.
- Capture the output waveforms using a logic analyser.
- Complete the final project documentation.

**Deliverables:**
- `verilog/rtl/timers/*.v`
- `docs/timers/README.md`

**Acceptance Criteria:** Dead time must be clearly demonstrated using a logic-analyser capture.

**Git tag:** `week5`

---

## 8. RTL Development Guidelines

The following rules must be followed throughout the project:

1. Use Verilog-2005 only; SystemVerilog is not permitted.
2. Prefix module names with `shakti003_timers_`.
3. The main peripheral top module must be named `shakti003_timers`.
4. Use one clock signal (`clk`) and one active-low reset (`rst_n`).
5. Use synchronous reset release and avoid gated clocks.
6. Do not include FPGA-specific primitives inside `verilog/rtl/`.
7. Keep each RTL module in a separate file, with the filename matching the module name.
8. Memories must be implemented using separate memory wrapper modules where required.
9. Maintain the RTL source list in `verilog/includes/includes.rtl.timers`.
10. Every testbench must print PASS or FAIL as its final line.
11. `make sim` must return a non-zero exit status when a test fails.

### Standard Peripheral Interface

The peripheral must follow the standard AXI4-Lite 32-bit slave interface specified in the sprint Submission format sheet, with:

- `clk`, `rst_n`, `clk_en`
- AXI4-Lite read and write channels
- Interrupt output to the PLIC
- GPIO input, output and output-enable signals

## 9. Verification and Testing Strategy

| Test Area | Verification Method |
|---|---|
| PWM period | RTL simulation |
| PWM duty cycle | RTL simulation |
| Servo control | FPGA hardware |
| Buzzer tone | FPGA hardware |
| LED fading | FPGA hardware |
| Input capture | Simulation and logic analyser |
| Watchdog timeout | Simulation and FPGA hardware |
| Watchdog refresh | Simulation and FPGA hardware |
| Complementary PWM | Logic analyser |
| Dead-time insertion | Logic-analyser waveform capture |

All newly added tests must pass before the corresponding weekly submission.

## 10. Documentation and Reporting

Project documentation will be maintained in `docs/timers/`.

The documentation should include:

- Peripheral overview and architecture.
- RTL module descriptions and port details.
- Register map and address allocation.
- PWM configuration and operation.
- Input capture functionality.
- Watchdog operation.
- Complementary PWM and dead-time operation.
- Simulation results.
- FPGA utilisation and timing reports.
- Hardware photographs and logic-analyser captures.

## 11. GitHub Submission and Version Control

All weekly work must be committed to the team's GitHub repository.

| Milestone | Required Git Tag |
|---|---|
| Week 0 | `week0` |
| Week 1 | `week1` |
| Week 2 | `week2` |
| Week 3 | `week3` |
| Week 4 | `week4` |
| Week 5 | `week5` |
| Final submission | `final` |

Weekly submissions must be pushed by Sunday at 23:59 and reviewed by VSD on Monday.

**Final submission deadline:** 31 January 2027, 23:59.

VSD will collect the final files from the `final` tag. The collected paths for T05 are:

- `verilog/rtl/timers/`
- `verilog/dv/timers_*/`
- `verilog/includes/includes.rtl.timers`
- `fw/timers/`
- `docs/timers/`

The `fpga/` and local `verilog/rtl/soc/` directories support development but are not among the final collected paths.

## 12. Team Responsibility

| Member | Primary Responsibility |
|---|---|
| Pravartak Bais | Team coordination, RTL integration and documentation |
| Navya Rai | PWM RTL development and verification |
| Navya Singh | Firmware demonstrations, hardware testing and verification |

All members will participate in integration, debugging and final validation.

## 13. Expected Final Outcome

At the end of the SHAKTI-003 sprint, Team T05 aims to deliver a fully verified PWM Timers and Watchdog peripheral with:

- Six integrated PWM channels.
- Accurate PWM period and duty-cycle generation.
- Working servo, buzzer and LED demonstrations.
- Input pulse-width measurement.
- Watchdog timeout and refresh functionality.
- Complementary PWM outputs with dead-time insertion.
- Passing simulation tests and FPGA hardware verification.
- Complete technical documentation.

---

**Team T05 | SHAKTI-003**

**Team Lead:** Pravartak Bais  
**Problem Statement:** PS4 (Part B)  
**Project:** PWM Timers and Watchdog
