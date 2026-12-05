# SynRM FPGA project structure (Project 2)

Open `SynRM_FPGA_Sensorless_Only.lvproj`. Target: cRIO-9056 (RT CompactRIO Target and its FPGA target), 40 MHz.
Modules as in the hardware document: NI-9401 in Mod1 to Mod3 (gate outputs), NI-9215 in Mod4 to Mod6 (phase currents, IGBT temperatures), NI-9215 in Mod7 (DC-link voltage, encoder).

This is a structure for hardware integration. FPGA I/O nodes, the DMA FIFO, loop timers and compilation are not configured; their places are marked on the diagram.

Relation to the other folders: the fixed-point blocks are the same as in `2_Phase2_FXP_with_Plant_Simulation` (verified there against Phase 1 on the PC), with name icons added. This project is the one to continue with on the cRIO.

## This variant: sensorless only

This project (`SynRM_FPGA_Sensorless_Only.lvproj`) is the sensorless-only alternative to the switchable structure. FPGA_Main.vi has no encoder input: Mod7/AI1, `Enc Params` and `Encoder_Decode_FXP.vi` are removed, there is no `Sensorless` register (the estimate is always used), Loop 4 writes the estimated `Speed (rad/s)` and `Theta_m (rad)`, and the overspeed check in Loop 2 uses the estimated speed. The sections about the encoder and the `Sensorless` register below apply to the switchable project only. Everything else is the same.

## Where things are

| Target | Folder | Content |
|---|---|---|
| My Computer | Host | `Host_Main.vi` |
| RT CompactRIO Target | RT | `RT_Main.vi` |
| FPGA Target | FPGA Main | `FPGA_Main.vi` (five loops) |
| FPGA Target | Sections | `CurrentOffset_FXP.vi`, `Encoder_Decode_FXP.vi`, `PWM_Gates_FXP.vi`, `Deadtime_FXP.vi`, `Init_FXP.vi`, `FIFO_Write_FXP.vi` |
| FPGA Target | Blocks | the fixed-point FOC blocks (Clarke, Park, PI, MTPA, SVPWM, state machine, ...), `FOC_Execution_FXP.vi`, `Fault_Detection_FXP.vi` |
| all targets | Typedefs | `Operating_Parameters`, `Mode_Parameters`, `Operating_Mode`, `Operator_Command`, `Status_Fault` |

Every subVI has an icon with its name.

- `Host_Main.vi`: structure only. Reference inputs, parameter configuration, monitoring, fault indication, plotting and logging, with TODO placeholders connected to the RT VI.
- `RT_Main.vi`: structure only. FPGA communication, reference handling and the DMA FIFO read loop, with TODO placeholders for the hardware calls.

`CurrentOffset.vi` and `Deadtime.vi` were renamed to `CurrentOffset_FXP.vi` and `Deadtime_FXP.vi` so they do not clash with other VIs of the same name.

## FPGA_Main.vi

There is no simulation plant in this VI. Inputs come from placeholders named after the module and channel, values between the loops are front-panel indicators read through local variables, and values from the RT CPU are front-panel controls (registers).

| Loop | Inputs | SubVIs | Outputs (shared) |
|---|---|---|---|
| 1 Analog Input | `Mod4/AI0 (Ia)`, `Mod4/AI1 (Ib)`, `Mod4/AI2 (Ic)`, `Mod4/AI3 (IGBT temp)`, `Mod7/AI0 (Vdc)`, `Mod7/AI1 (Encoder)`; current offsets and `Enc Params` from the RT | `CurrentOffset_FXP.vi`, `Encoder_Decode_FXP.vi` | `Ia (A)`, `Ib (A)`, `Ic (A)`, `DC Link (V)` (= AI0 x 140), `IGBT Temp (0.01 C)`, `Position (deg)`, `Speed (rpm)`, `Speed (rad/s)`, `Theta_m (rad)`, `Theta_e (rad)`, `Encoder OK`, `Input Ready` |
| 2 Monitoring and Protection | locals of Loop 1 and Loop 4, `Fault Params` | `Fault_Detection_FXP.vi` | `Fault`, `Fault Code` |
| 3 FIFO Communication | local `Monitor` | `FIFO_Write_FXP.vi` | `FIFO Frame` output of `FIFO_Write_FXP` (wire it to the DMA FIFO Write node) |
| 4 Analysis (FOC) | locals `Ia`, `Ib`, `Ic`, `Theta_m`, `Speed (rad/s)`, `DC Link`; `Command`, `Operating_Parameters`, `Mode_Parameters`, `Operating_Mode` from the RT | `Init_FXP.vi` (before the loops), `FOC_Execution_FXP.vi` | `Da`, `Db`, `Dc`, `Controller Enable`, `Monitor` |
| 5 PWM Generation | locals `Da`, `Db`, `Dc`, `Controller Enable`, `Fault`; `PWM N` and `PWM inv N` from the RT | `Triangle_Carrier_FXP.vi`, `PWM_Gates_FXP.vi` (with `Deadtime_FXP.vi`) | `Mod1/DIO0 (U High)` ... `Mod1/DIO5 (W Low)` |

Numeric formats of the I/O: currents signed FXP 16,9; Mod7 AI0 signed 20,5; DC link signed 26,10; encoder voltage signed 18,5; temperature unsigned 16 (0.01 C); duties and carrier signed 20,2.

## PWM carrier (Loop 5)

`Triangle_Carrier_FXP.vi` makes the triangle carrier on the FPGA. It is a counter, not a signal generator: every iteration of Loop 5 it counts up by 1 until it reaches `N`, then down by 1 until 0, then up again. The carrier is `count x inv N`, so it runs 0 to 1 and back (signed 20,2), and there is no divide on the FPGA.

- `N = f_loop / (2 x f_sw)`. With Loop 5 as a single-cycle timed loop at 40 MHz and 10 kHz switching, `N = 2000`.
- The RT writes `PWM N` (U16) and `PWM inv N` = 1/N (signed 32,0). The defaults are 2000 and 0.0005.
- New duties (`Da`, `Db`, `Dc`) are taken only when `at bottom` is true (count = 0) and held for the rest of the period, so the gates never see a duty change in the middle of a period. `at bottom` is also the point to trigger the current sampling.
- `PWM_Gates_FXP.vi` compares each duty with the carrier: duty > carrier gives the high gate on, otherwise the low gate on.

## Fixed-size arrays

A top-level FPGA VI cannot have a variable-size array on its front panel. The two MTPA tables in `Operating_Parameters` (`id_LUT.table`, `iq_LUT.table`) are fixed size 65 in `Typedefs\Operating_Parameters.ctl` and in `FPGA_Main.vi`. The RT must write all 65 points. The `FIFO Frame` indicator was taken off the panel of `FPGA_Main.vi`; the frame now goes from `FIFO_Write_FXP` straight to the DMA FIFO Write node.

## Before the first compile (checklist)

1. Replace the I/O placeholders with the real C Series I/O nodes: Mod4 AI0-AI3, Mod7 AI0-AI1 (Loop 1) and Mod1 DIO0-DIO5 (Loop 5).
2. Replace Square Root and Divide with High Throughput Math in `SVPWM_FXP`, `Decoupling_FF_FXP`, `MTPA_FXP` and `Fault_Detection_FXP` (comment on each diagram).
3. Create the DMA FIFO (depth 500000) and put the FIFO Write node in Loop 3, wired to `FIFO Frame` of `FIFO_Write_FXP`.
4. Add loop timers: Loop 4 at the control rate (10 kHz), Loop 1 fast enough for the control loop. Make Loop 5 a single-cycle timed loop on the 40 MHz clock (see PWM carrier below).
5. Fill `Deadtime_FXP.vi` and set the current offsets and `Enc Params`.
6. Compile, then test the encoder alone first (`4_Encoder_FPGA`), then with the drive disabled, then at low current.

## TODO list

The TODO list is on the diagram of `FPGA_Main.vi`. Each line has a tag such as `[ref 4]`, and the same tag sits next to the block it is about. The subVIs use the same method (`Encoder_Decode_FXP`, `PWM_Gates_FXP`).

High Throughput Math: `SVPWM_FXP`, `Decoupling_FF_FXP`, `MTPA_FXP` and `Fault_Detection_FXP` use the standard Square Root/Divide, which the FPGA target does not accept. Each has a comment saying to replace them with the High Throughput Math functions.

## Encoder decode (Encoder_Decode_FXP.vi)

GEL 2351 single-turn encoder on Mod7 AI1, 0 V = 0 deg, 10 V = 360 deg. Per loop iteration:

1. Position (deg) = V x 36 - zero_offset_deg, wrapped to 0..360.
2. d = Position - Position Prev, wrapped to -180..+180 (handles the 360/0 crossing).
3. Speed (deg/s) = d x inv_Ts (inv_Ts = loop rate in 1/s); Speed (rpm) = deg/s / 6; w (rad/s) = deg/s x pi/180.
4. Theta_m (rad) = Position x pi/180; Theta_e (rad) = Theta_m x pole_pairs + elec_offset_rad, wrapped to 0..2 pi.
5. Encoder OK = -0.5 V <= V <= 10.5 V.

Only the previous position is stored (shift register); the speed is a backward difference, so no previous speed is needed. If a speed filter is added later, its previous output must be stored as well. A standalone FPGA test of this VI is in `4_Encoder_FPGA`.

## Opening the project

Open the VIs through `SynRM_FPGA.lvproj`, not as loose files. The Phase 2 simulation folder uses the same file names for the blocks and typedefs; inside a project each set stays separate.

## Sensorless (added)

Details: `Docs/SynRM_Sensorless_Technical_Documentation.docx` (section 8).

| Target | File | What it is |
|---|---|---|
| FPGA | `FPGA/Sections/Sensorless_Estimate_FXP.vi` | Loop 4 section: Clarke of Ia/Ib/Ic, applied voltage of the previous period back to alpha/beta, then `Angle_Estimator_FXP.vi`. Outputs `Theta_m est` and `w est` (to use in Meas instead of the encoder values), `Theta_e est`, `Est State out`, `Estimate FXP` (v_inj_d, id_f, iq_f). FPGA TODO [S1]-[S5] on its diagram. |
| FPGA | `FPGA/Sections/Sensorless_Angle_Loop4_FXP.vi` | Wrapper used in Loop 4 of FPGA_Main: holds the estimator state and selects encoder or estimate for Meas.theta_m and Meas.w. |
| FPGA | `FPGA/Blocks/Angle_Estimator_FXP.vi` | Same block as in Phase 2 (verified there on the plant). |
| RT | `RT/Sensorless/Angle_Estimator_Params.vi` | Computes `Est Params FXP` and the start state; write them to the FPGA before enabling. |

**In FPGA_Main.vi (Loop 4, tag [ref 12]):** `FPGA/Sections/Sensorless_Angle_Loop4_FXP.vi` sits on the Meas wire in front of `FOC_Execution_FXP.vi`. It calls `Sensorless_Estimate_FXP.vi` and keeps the estimator state inside (loaded from `Est State init` on the first call). New RT registers in Loop 4: `Sensorless` (false = encoder angle and speed pass through unchanged, true = estimated angle and speed), `Est Params FXP` and `Est State init` (write both from the RT with `Angle_Estimator_Params.vi` before enabling). `Monitor in` comes from a `Monitor` local variable (previous period, as Loops 2 and 3 use it). Switch `Sensorless` only with the drive disabled. The rest of FPGA_Main is unchanged, including the typedef links.

**FOC_Core_FXP TODO for sensorless:** add `v_inj_d` to the d voltage before InvPark [S2]; use `id_f`, `iq_f` in the current PI, id >= 0.5 A with iq scaled by id_ref/id [S3]; sensorless gain set and 600 deg/s reference ramp [S4].

**High Throughput Math:** `SinCos_FXP` may be replaced by the High Throughput Sine & Cosine after wrapping the angle into its input range. Only Divide and Square Root need High Throughput versions (SVPWM_FXP, Decoupling_FF_FXP, MTPA_FXP, Fault_Detection_FXP); Add, Subtract, Multiply, Select and comparisons compile as they are. The estimator itself has no divide and no square root.

## Operating modes (Operating_Mode typedef)

`Position`, `Speed`, `Torque`, `Free-run Speed`, `Free-run Torque`. In the two free-run modes `FOC_Core_FXP.vi` runs the speed PI on `speed_cmd` (Free-run Speed, torque limited by MTPA T_max) or applies `torque_cmd` with the speed-PI output capped at |torque_cmd| and the speed limited to `torque_speed_limit` (Free-run Torque). The OPEN/CLOSE positions are not used. The encoder angle is single-turn, so continuous rotation needs no extra handling. Sensorless free-run at speed on the FPGA needs the flux observer in fixed point (the FPGA estimator is HFI + PLL, standstill and low speed).

Torque limit on the FPGA: `Operating_Parameters` MTPA.T_max and MTPA.I_max, written by the RT (defaults 25.78 N·m / 22 A).
