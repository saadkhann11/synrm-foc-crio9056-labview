# SynRM Field-Oriented Position Control on cRIO-9056 FPGA (LabVIEW)

Position control for a **synchronous reluctance motor (SynRM)**, taken from a double-precision simulation to a **fixed-point FPGA implementation** on an NI **cRIO-9056**. It supports both **encoder** and **sensorless** rotor-angle feedback, and the angle source can be switched at run time.

![SynRM simulation front panel](docs/images/front-panel.png)

## Highlights

- **Field-oriented control:** Clarke and Park transforms, d/q current PI loops with anti-windup, MTPA current reference, speed and position loops, and space-vector PWM at 10 kHz (Ts = 100 µs).
- **Sensorless angle estimation:** high-frequency injection (HFI) with a PLL, written in fixed point with no divide and no square root. It runs in Loop 4 of the FPGA structure and is selected against the encoder with one register.
- **Motion state machine:** IDLE, CLOSED, OPENING, OPEN, CLOSING and FAULT, with OPEN and CLOSE commands, a home window, travel limits and move timeout.
- **Protection:** bit-field fault code covering overcurrent, overspeed, position error or travel limit, DC under- and overvoltage, and move timeout. Faults latch until RESET.
- **Nonlinear plant model:** the motor is simulated from saturated flux maps ψd(id, iq) and ψq(id, iq), so the controller is tested against a realistic plant before it reaches hardware.
- **Fixed-point verification:** Phase 2 runs the FPGA fixed-point blocks on the PC against the Phase 1 plant, with test scenarios for speed, torque, load, overspeed and timeout.
- **FPGA / RT / host structure:** a five-loop FPGA VI at 40 MHz (analog input, protection, FIFO, FOC, PWM with dead time and a self-generated triangle carrier), plus RT and host VIs. This is the integration skeleton for hardware: the I/O nodes, DMA FIFO and loop timers are marked as placeholders on the diagram.

## Repository layout

| Folder | Contents | Open |
|---|---|---|
| `1_Phase1_Simulation` | Encoder control, double precision, with plant | `SynRM_Phase1.lvproj` → `SynRM_Encoder_Main.vi` |
| `File1_Sensorless` | Phase 1, sensorless only | `SynRM_Sensorless.lvproj` |
| `File2_Switchable` | Phase 1, encoder or sensorless (angle source 0/1) | `SynRM_Switchable.lvproj` → `SynRM_Main.vi` |
| `2_Phase2_FXP_with_Plant_Simulation` | Fixed-point blocks run on the PC with the Phase 1 plant, plus closed-loop and sensorless tests | `SynRM_Phase2_FXP.lvproj` |
| `3_FPGA_Structure` | FPGA, RT and host structure for the cRIO-9056 | `SynRM_FPGA.lvproj` |
| `3_FPGA_Structure_Sensorless_Only` | The same structure without encoder input | `SynRM_FPGA_Sensorless_Only.lvproj` |
| `4_Encoder_FPGA` | Encoder decode test on the FPGA (NI-9215, 0 to 10 V) | |
| `Docs` | Operation, fault codes and parameter guide, plus technical documentation | |

Keep the folder structure as it is: the VIs find each other by relative path.

## Hardware

- NI cRIO-9056
- NI-9401 digital I/O (Mod1 to Mod3): inverter gate outputs
- NI-9215 analog input (Mod4 to Mod6): phase currents and IGBT temperatures
- NI-9215 analog input (Mod7): DC-link voltage and the analog absolute encoder (0 to 10 V)
- Three-phase IGBT inverter and SynRM

## Requirements

- LabVIEW 2025 or newer
- LabVIEW FPGA Module and LabVIEW Real-Time Module for the `3_*` and `4_*` folders

## Notes

- The flux maps in `MotorData/` are **synthetic**, generated from a saturation model with realistic magnitude. They stand in for the client's measured motor data, so torque figures quoted in the docs differ from what the synthetic maps give. The docs mention a `MotorData_Original` folder, which is not included here.
- The cRIO address in the FPGA projects is a link-local placeholder. Set your own target address.
- See `Docs/SynRM_Operation_Faults_and_Parameters.md` for the fault codes, the order of operations in each control period, and all parameters.

![Block diagram](docs/images/block-diagram.png)

---
Developed by **Saad Khan**, Certified LabVIEW Developer. This is client work shared with permission; motor data has been replaced with synthetic data.
