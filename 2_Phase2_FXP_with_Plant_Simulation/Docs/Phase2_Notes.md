# SynRM position control - Phase 2 (fixed-point, FPGA-ready structure)

Status: **host-simulated and verified against Phase 1. Not run on hardware.**

## Contents

| Folder | Content |
|---|---|
| `Blocks\` | The Phase 1 encoder control chain in fixed-point LabVIEW types: Clarke, Park, inverse Park, sin/cos, angle to turns, motion state machine (with homing), position controller, speed PI, MTPA, current PI, decoupling, SVPWM, fault detection, and `FOC_Execution_FXP.vi` which runs one complete control period (Ts = 100 us). |
| `Sections\` | Code separated by execution order: `Init_FXP.vi` (1 initialization), `Read_Inputs_FXP.vi` (2 read inputs, **placeholder**), `FOC_Execution_FXP.vi` in `Blocks\` (3 FOC execution), `Write_Outputs_FXP.vi` (4 write outputs, **placeholder**), `FIFO_Write_FXP.vi` (5 FIFO write, **placeholder**), and `Control_Period_FXP.vi` which runs steps 2 to 5 once, for host testing. |
| `Typedefs\` | `Operating_Mode`, `Mode_Parameters`, `Operator_Command` (manual + auto sequence), `Operating_Parameters`, `Status_Fault`. Numeric fields are fixed-point. |

Controller state goes in and out explicitly (`Ctrl State in` / `Ctrl State out`). In an FPGA loop the state goes through a shift register, initial value from `Init_FXP.vi`. There is no shared global data.

## Not included

(Update: the five-loop FPGA VI and the RT and host structure VIs are in `3_FPGA_Structure`.) Not in this folder: a full 5-loop FPGA VI, an RT VI, a host VI, changes to the target FPGA.vi, FPGA desktop-execution simulation, real FPGA I/O / FIFO / single-cycle-timed-loop nodes, hardware results. The three placeholders are marked in their VI descriptions.

## Fixed-point formats (signed, `<word length, integer bits>`)

| Signals | Format |
|---|---|
| Phase currents, MTPA currents, torque | `<24,8>` |
| Rotor angle (rad) | `<32,8>` |
| Speed, positions, angle thresholds, speed commands | `<32,12>` |
| Time (state timer, timeout, Ts) | `<40,16>` |
| Speed integrator, torque limit | `<28,8>` |
| Voltages, current-loop integrators, Vdc, V_max | `<26,10>` |
| Kp speed | `<32,6>` |
| Kp d/q | `<32,10>` |
| Ki d/q, Ki speed | `<32,16>` |
| Ld, Lq | `<32,2>` |
| Pole pairs p | `<16,8>` |
| Max modulation index | `<18,2>` |
| Duty cycles | `<20,2>` |
| FIFO frame values | `<40,16>` |

The integral gains need 16 fraction bits: with 10 the value 2513 clipped to about 512 and the position response lagged. This was found and fixed during verification.

## Verification against Phase 1 (host)

The Phase 1 plant and main VI were run unchanged with the fixed-point chain in place of the double-precision controller, one 3 s open/close auto cycle per scenario.

| Scenario | State / fault code vs Phase 1 | Largest difference |
|---|---|---|
| Position (open/close cycle) | identical in all 600 logged rows | position 0.05 deg |
| Speed mode | identical | position 0.03 deg, speed 0.08 rad/s |
| Torque mode | identical | position 0.2 deg |
| With load torque | identical | position 0.001 deg |
| Move timeout fault | identical (fault code 32) | position 0.01 deg |
| Overspeed fault | identical (fault code 2) | fault-onset timing within a few samples |

Currents and voltages differ only by the quantization of the formats above. One note: the first run after a different scenario can start from Phase 1's saved start position and look different. Re-running gives the normal result; this is a Phase 1 start-position behaviour, not a fixed-point effect.

## FPGA notes

- Set the To Fixed-Point rounding mode explicitly on your target. Verification used the host default.
- MTPA, decoupling and SVPWM contain square root and divide. Use a normal loop, not a single-cycle timed loop, or pipeline them.
- The limited path of the decoupling differs from the integer model by at most 1 LSB.
- SVPWM floors Vdc at 1 V.
- State and command are int32. Time is accumulated in fixed point with 24 fraction bits.
- Constants are slightly more exact than the 6-digit constants in Phase 1.
- Position-limit fault is gated by outward speed (|w| > 0.5 rad/s) and the fault code is OR-ed, as in current Phase 1.
- The cluster controls and indicators of the section VIs have the same field names, order and formats as the typedefs in `Typedefs\`.
- `FOC_Execution_FXP.vi` (typedef interface) calls `FOC_Core_FXP.vi`, which holds the control chain.

## FIFO frame

14 values per frame, signed `<40,16>`, in this order: state, theta_ref, theta, w_ref, T_ref, id_ref, iq_ref, id, iq, vd, vq, pos_err, enable (0 or 1), fault_code. FIFO type, depth and target are open. Write the elements of `FIFO Frame` in order at the marked placeholder.

## Open points (needed for hardware)
Most of these are now settled; the table "Where the hardware details fit" below shows where each one is implemented. Still open: FIFO type, the final loop rates on the target and the dead time.


Target and clock, C Series modules, FPGA module version, FIFO type and depth, where position/speed/MTPA/state machine run (FPGA or RT), loop rate, one-period delay, dead time, word length.

## Gate signals and fault flags (added)
- Gate_Signals_FXP: gate_high = (duty > carrier) AND enable, gate_low = (NOT (duty > carrier)) AND enable. Carrier and duties are signed 20/2. Dead time, carrier generation and the digital output mapping are FPGA I/O and are added on the target.
- Status_Fault_FXP: fault code bits 1, 2, 4, 8, 16, 32 map to overcurrent, overspeed, position_error, undervoltage, overvoltage, move_timeout.
- Verified: carrier sweep (duty 0 vs carrier +0.5 and -0.5), enable false gives all six gates off, fault code 37 gives overcurrent, position_error, move_timeout, and a cold run of Control_Period_FXP gives state 1 with no faults.


## Where the hardware details fit

| Requirement | Where it is implemented |
|---|---|
| cRIO-9056, 40 MHz, NI-9401 gates, NI-9215 inputs | Replace the placeholders in `Read_Inputs_FXP.vi` (NI-9215 reads) and `Write_Outputs_FXP.vi` (NI-9401 gate outputs). |
| Measurement formats: current `<16,9>`, DC voltage `<16,10>` unsigned, encoder voltage `<16,4>` unsigned | Implemented in `Read_Inputs_FXP.vi`: the three currents come in as signed `<16,9>` and are converted to the internal `<24,8>`. The DC-link ADC voltage (`Vdc ADC In (V)`) comes in as signed `<18,5>`, which covers the 0 to 16 V ADC range of the unsigned format; the result of the x140 scaling is the internal `<26,10>`. The encoder voltage is decoded in `Sections\Encoder_Decode_FXP.vi` (0 to 10 V = 0 to 360 deg, read through the NI-9215); `Read_Inputs_FXP.vi` and the closed-loop test still take `theta_m` and `w` directly, so wire the decoder outputs into `Meas In`. |
| `P2_CurrentOffset_FXP.vi` after the current measurement | Implemented as `Sections\P2_CurrentOffset_FXP.vi` (pass-through placeholder with the three currents in and out) and called in `Read_Inputs_FXP.vi` directly after the current inputs. The offset correction goes inside it. |
| DC-link voltage = measured value x 140 | Implemented in `Read_Inputs_FXP.vi` (constant 140, result `<26,10>`). Checked: ADC input 2.857 V gives 400 V. |
| `P2_Deadtime_FXP.vi` per half-bridge | Implemented as `Sections\P2_Deadtime_FXP.vi` (pass-through placeholder: high and low gate in, high and low gate out) and called three times in `Write_Outputs_FXP.vi`, once per half-bridge, after `Gate_Signals_FXP.vi`. The dead-time logic goes inside. Make sure dead time is not applied twice with the gate driver. |
| No extra delay between measurement and duty cycle | `Control_Period_FXP.vi` computes the duties from the measurements of the same period and applies them in that period. There is no one-period delay in this structure. |
| FIFO depth adjustable (500,000 default) | Not in these typedefs. The FIFO frame layout is above; the depth belongs where you create the DMA FIFO. |
| Operation and System Parameters typedefs | Closest to `Operator_Command`, `Operating_Mode` and `Mode_Parameters` (operation side) and `Operating_Parameters` (system side: gains, limits, motor data, position limits) in `Typedefs\`. |
| 10 kHz control period | `Ts` = 100 us in `Operating_Parameters`. |

Not part of this folder (as listed in "Not included" above; the five-loop FPGA VI with Input Ready, the protection loop and the RT and host structure are in `3_FPGA_Structure`): the flux-map MTPA option and the selectable MTPA mode. The MTPA used here is the lookup-table form used in Phase 1.

## Encoder decode (added)
The newer FPGA version of the encoder decode (single values instead of clusters, with a While-loop test VI) is in `4_Encoder_FPGA` and in the FPGA structure (`3_FPGA_Structure`). The version below is the one used by this Phase 2 simulation.

`Sections\Encoder_Decode_FXP.vi`: input Enc ADC In (V) signed 18/5, Enc Params (zero offset deg 32/10, pole pairs 16/8, 1/Ts 32/16, electrical offset rad 32/8), Enc State in (previous position deg 32/10). Output Enc Out: theta_m rad 32/8, w rad/s 32/12, position_deg 32/10, speed_rpm 32/16, theta_e rad 32/8, encoder_ok (false outside -0.5 to 10.5 V), and Enc State out. Speed is the position difference (wrapped to -180..180 deg) times 1/Ts; the first call has no previous position. Checked on the host with four cases (90 deg, wraparound at 360 deg both ways, zero and electrical offsets); all values matched. Filtering and the Input Ready handshake belong to the analog input loop.

## Sensorless estimator (added)

- `Blocks/Angle_Estimator_FXP.vi`: HFI + PLL with torque feed-forward, 3-period warm-up, angle frozen while the drive is off. Formats: theta 36/8, pll_int 32/12, currents 24/8, voltages 26/10, w 32/12, eps 32/4; constants Kp 32/12, KiTs 32/8, G_demod 32/6, FF_k 32/4, Ts, Ts/Lq, 1/(2 pi), a_f 32/0, 1/p 32/2. SinCos_FXP input in turns 36/12.
- `Blocks/Angle_Estimator_Params.vi`: computes the constants (checked: Kp 444.221, KiTs 9.8696, G_demod 7.5761, Ts/Lq 1.1455e-3, FF_k 0.5, a_f 0.06283).
- Verification on the Phase 1 plant (`Test_Sensorless`): identical state changes, no fault, angle error 0.42 vs 0.38 elec deg rms, position difference 0.04 deg rms / 0.44 deg max. See README test C and the sensorless technical documentation.
- Not in fixed point: flux observer and blend (monitoring functions; blend weight 0 below 30 rad/s).
