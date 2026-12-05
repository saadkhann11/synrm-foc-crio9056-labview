# SynRM position control - Phase 2

## Quick start (no LabVIEW experience needed)

**What you need:** LabVIEW 2026 Q3 (64-bit); the files are saved in that version. Fixed-point types are standard LabVIEW; no extra toolkit is needed to run the host tests below. Moving to the cRIO-9056 needs the FPGA Module, as you already planned.

**1. Unzip the whole package** to a normal location, for example `C:\SynRM`; this folder is `2_Phase2_FXP_with_Plant_Simulation` inside it. Do not move files out of their folders and do not rename anything: the VIs find each other by relative path.

**What this folder is for:** the fixed-point controller and the proof that it behaves like Phase 1 (test B below). It runs on your PC. For moving to the cRIO, use `3_FPGA_Structure`: it uses the same fixed-point blocks, arranged in the five FPGA loops with the hardware I/O placeholders.

**2. Check that it works (2 minutes).**
1. Open `SynRM_Phase2_FXP.lvproj`, then double-click `Sections\Control_Period_FXP.vi` in the project window. Always open these VIs through this project: the FPGA structure (folder `3_FPGA_Structure`) uses the same file names, and a project keeps the two sets apart. The front panel (the grey window with the controls) opens.
2. Set these inputs: in `Operator_Command` > `Manual`, set `OPEN` to true (click the button so it lights up). `Vdc ADC In (V)` is already set to 2.857 (the ADC voltage; x140 gives about 400 V DC link, enter 2.143 for 300 V). Set `Carrier In` to 0.25. Leave everything else as it is.
3. Click the **Run** arrow (top left of the window).
4. You should see: `Ctrl State out` > `state` = 1, `fault` off, `FIFO Frame` with 14 values, `PWM Gates` with the three `_high` gates on and the `_low` gates off, and all `Status_Fault` flags off.

**3. Where the code lives.** On any VI, press **Ctrl+E** to switch between the front panel (the controls) and the block diagram (the code).

| Order | VI (in `Sections\`) | What it does | Your action |
|---|---|---|---|
| 1 | `Init_FXP.vi` | Start values of the controller, runs once | Wire to your loop |
| 2 | `Read_Inputs_FXP.vi` | Reads inputs: currents (signed 16/9), DC-link ADC voltage x140, operator command. Calls `P2_CurrentOffset_FXP.vi` right after the currents | **Replace the input controls with your NI-9215 reads and the encoder.** |
| 2a | `P2_CurrentOffset_FXP.vi` | Placeholder (pass-through) for the current offset correction | Put your offset correction inside |
| 2b | `Sections\Encoder_Decode_FXP.vi` | Encoder decode (GEL 2351, 0 to 10 V = 0 to 360 deg, single turn, read through the NI-9215): position in deg and rad, speed in rad/s and rpm from the position difference with wraparound at 360 deg, electrical angle (pole pairs and offset), range check. Fixed-point, host-tested | Call it before `Read_Inputs_FXP.vi` and wire its theta_m and w into Meas In. Set the zero offset, pole pairs and 1/Ts in Enc Params; feed Enc State out back to Enc State in. Filtering is left to the analog input loop |
| 3 | `Blocks\FOC_Execution_FXP.vi` | The full FOC control chain, one period | Use as it is |
| 4 | `Write_Outputs_FXP.vi` | PWM duties and the six gate signals; calls `P2_Deadtime_FXP.vi` once per half-bridge | **Replace the output indicators with your NI-9401 gate outputs.** |
| 4a | `P2_Deadtime_FXP.vi` | Placeholder (pass-through) for one half-bridge, high and low gate in and out | Put your dead-time logic inside |
| 5 | `FIFO_Write_FXP.vi` | Builds the 14-value FIFO frame | **Add your FIFO Write node** |

On the block diagram of each of the **bold** VIs there is a note starting with "FPGA TODO" saying exactly what to replace. If you do not see it, scroll down on the diagram.

**4. What is already done for you:** the controller (Clarke, Park, speed/position/current control, MTPA, decoupling, SVPWM, motion state machine, fault detection), the gate-signal logic, the fault decoder, and the cluster definitions in `Typedefs\`. All in fixed-point types.

**5. What is not included** (needs your hardware details): the real I/O, the FIFO node, the FPGA target, the loop timing, dead time. These are listed in `Docs\Phase2_Notes.md` under "Open points".

**6. Optional: check against Phase 1.** See test B below. It runs the Phase 1 plant with this fixed-point controller and the traces should match Phase 1.

---
Fixed-point (FXP) version of the Phase 1 encoder FOC chain, with the code separated by execution order. Host-simulated and verified against Phase 1. **Not run on hardware.**

## Folders

| Folder | What is in it |
|---|---|
| `Sections\` | The execution-order structure. **Start with `Control_Period_FXP.vi`**: one control period = read inputs, FOC execution, write outputs, FIFO write. Also `Init_FXP.vi`, `Read_Inputs_FXP.vi` (placeholder), `Write_Outputs_FXP.vi` (placeholder), `FIFO_Write_FXP.vi` (placeholder), `P2_CurrentOffset_FXP.vi` (placeholder) and `P2_Deadtime_FXP.vi` (placeholder). |
| `Blocks\` | The fixed-point blocks. `FOC_Execution_FXP.vi` is section 3 (the full control chain for one period); the other VIs are the blocks it calls. |
| `Typedefs\` | Operating_Mode, Mode_Parameters, Operator_Command, Operating_Parameters, Status_Fault. |
| `Test_ClosedLoop\` | Test setup only (project `SynRM_Phase2_ClosedLoop_Test.lvproj`), not part of the FPGA code: a copy of the Phase 1 project with its controller replaced by a wrapper around `Blocks\FOC_Core_FXP.vi`, so the fixed-point chain runs on the Phase 1 plant. `Scenarios\` holds the parameter sets used for the checks (speed, torque, load, timeout, overspeed). |
| `Docs\` | `Phase2_Notes.md`: scope, fixed-point formats, verification results, FPGA notes, FIFO frame layout. |

## How to test

**A. Phase 2 VIs.** Open `SynRM_Phase2_FXP.lvproj`, then `Sections\Control_Period_FXP.vi`. Set `Operator_Command` > Manual > `OPEN` = true, leave `Vdc ADC In (V)` at 2.857 (about 400 V after x140) and set `Carrier In` = 0.25, leave the rest at default, run once. Expect `Ctrl State out` state 1 with no fault, `FIFO Frame` with 14 values, `PWM Gates` with the three high-side gates on, and `Status_Fault` with all flags off. Feed `Ctrl State out` back into `Ctrl State in` to run several periods.

**B. Closed loop against Phase 1.** Open `Test_ClosedLoop\SynRM_Phase2_ClosedLoop_Test.lvproj`, then `SynRM_Encoder_Main.vi` in it. Run the auto open/close sequence for 3 s and compare with the original Phase 1 project; traces should overlay (position within about 0.05 degrees, same states and fault codes). To use a scenario, point the params folder at `Test_ClosedLoop\Scenarios\<name>` and load params. Note: a run started right after a different scenario can start from Phase 1's saved start position; run it again.

Keep the folder structure as it is; the VIs find each other by relative path.

---
## Interfaces

The cluster controls and indicators of the section VIs use the same field names, order and fixed-point formats as the `.ctl` files in `Typedefs\`: `Operator_Command`, `Operating_Mode`, `Mode_Parameters`, `Operating_Parameters` (including `Position_Limits` and `Load`), and the `Status_Fault` indicator.

- `Blocks\FOC_Execution_FXP.vi` is section 3 with that interface. It calls `Blocks\FOC_Core_FXP.vi`, which holds the control chain.
- `Sections\Read_Inputs_FXP.vi` takes `Meas In` (ia_a, ib_a, ic_a as signed 16/9, theta_m, w), `Vdc ADC In (V)` (signed 18/5) and `Operator_Command`. It passes the currents through `P2_CurrentOffset_FXP.vi`, converts them to the internal 24/8 format, multiplies the ADC voltage by 140 for the DC-link voltage, and gives the internal command (RESET, then CLOSE, then OPEN, then the automatic command). The STOP flag, the auto-sequence timing fields and the `Load` fields are carried in the interface but not used by the control chain (the load is a plant-side quantity).
- `Sections\Write_Outputs_FXP.vi` calls `Blocks\Gate_Signals_FXP.vi`: duties plus a triangle carrier (0..1) become the six gate signals (A/B/C high and low, complementary, all off when Enable is false). `P2_Deadtime_FXP.vi` is called once per half-bridge on the high and low gate; it is a placeholder for your dead-time logic.
- `Blocks\Status_Fault_FXP.vi` decodes the fault code into the flags (1 overcurrent, 2 overspeed, 4 position error, 8 undervoltage, 16 overvoltage, 32 move timeout).
- `Sections\Control_Period_FXP.vi` has `Carrier In` as a control and `PWM Gates` and `Status_Fault` as indicators; these are on the panel only, not on the connector pane.

---
## Sensorless estimator in fixed point (added)

Details: `Docs/SynRM_Sensorless_Technical_Documentation.docx` (section 7).

| File | What it is |
|---|---|
| `Blocks/Angle_Estimator_FXP.vi` | HFI + PLL angle estimator in fixed point (same algorithm as Phase 1 `Angle_Estimator.vi`). No divide, no square root. Calls `SinCos_FXP.vi` and `Park_FXP.vi`. The flux observer is not included (monitoring only, its blend weight is 0 in this speed range). |
| `Blocks/Angle_Estimator_Params.vi` | Set-up, runs once (on the cRIO: on the RT). Turns the Phase 1 `Est Params` into the fixed-point constants (KiTs, G_demod, Ts/Lq, FF_k, 1/p, a_f, ...) and gives the start state with the initial angle. |
| `Test_Sensorless/` | Test setup only (project `SynRM_Sensorless_FXP_Test.lvproj`): a copy of the switchable Phase 1 project in which `Controller/Estimator/Angle_Estimator.vi` is a wrapper around `Blocks/Angle_Estimator_FXP.vi`. The rest of the controller and the plant are Phase 1, so any difference comes from the fixed-point estimator. |

**C. Sensorless check against Phase 1.** Open `Test_Sensorless/SynRM_Sensorless_FXP_Test.lvproj`, then `SynRM_Main.vi`. Set `angle source` = 1, `auto sequence` on, `use saved position` off, `run periods` = 30000, and run. Compare with `SynRM_Main.vi` of File 2 (Phase 1) with the same settings.

Result (3 s auto cycle): same state changes (OPENING 0.502 s, OPEN 1.098 s, CLOSING 2.002 s, CLOSED 2.598 s), no fault; angle error 0.42 elec deg rms (Phase 1: 0.38), peak 2.8 elec deg (Phase 1: 2.9); rotor position difference to Phase 1 0.04 deg rms, 0.44 deg max during the move. With a 30 elec deg start-up error both converge about 18 ms after the drive is enabled.

Formats: angle signed 36/8 (electrical rad, unwrapped), currents 24/8, voltages 26/10, speeds 32/12, PLL error 32/4.
