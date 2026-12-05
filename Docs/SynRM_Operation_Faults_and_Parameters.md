# SynRM Position Control (Phase 1 simulation, encoder and sensorless): Operation, Fault Codes and Parameter Guide

Applies to SynRM_Main.vi (switchable: angle source 0 = encoder, 1 = sensorless); angle source 0 gives the same encoder control as the Phase 1 encoder version. Control period Ts = 1/f_sw = 100 µs (10 kHz).

---

## 1. Fault codes

`fault code` is a bit field, so several faults can be present at once (add the values). The first cause is latched by the state machine and stays until **RESET**. Any fault puts the drive in state 5 FAULT (drive off, duty cycles 0.5, integrators held).

| Code | Fault | Trigger | Typical cause / action |
|---|---|---|---|
| 1 | Overcurrent | √(id²+iq²) > I_trip (default 35 A) | Wrong gains, wrong motor data, short. Check gains and the current limit. |
| 2 | Overspeed | \|ω\| > w_trip (default 314.159 rad/s) | Runaway, wrong angle or sign. |
| 4 | Position error / travel limit | (a) tracking error \|θref − θ\| > pos_err_max while holding CLOSED or OPEN (not checked during a move); or (b) rotor beyond a position limit (min/max) AND still moving outward faster than 0.5 rad/s | **Most common in practice:** the load torque exceeds the torque the drive can produce, so the rotor is pushed off its hold position. Torque capability is set by the **current limit** (default 1.6 A, rated) and the motor data; see "MTPA T_max" indicator. Raise the current limit or lower TL. Also seen if limits sit too close to the targets. |
| 8 | DC undervoltage | Vdc < Vdc_min | Supply too low. |
| 16 | DC overvoltage | Vdc > Vdc_max | Supply too high. |
| 32 | Move timeout | Move (OPENING/CLOSING) not finished within t_timeout | Slow move (low speed_cmd/torque_cmd, large travel, stall under load). Raise t_timeout. |

Combined example: 36 = 32 + 4.

**Position configuration code** (checked once before the run; a non-zero value stops the run at the first period):

| Code | Meaning |
|---|---|
| 0 | OK |
| 1 | CLOSED position outside the position limits |
| 2 | OPEN position outside the position limits |
| 3 | OPEN and CLOSED closer than twice the home window |

**Motion states:** 0 IDLE, 1 CLOSED, 2 OPENING, 3 OPEN, 4 CLOSING, 5 FAULT.
**Commands:** 0 none, 1 OPEN, 2 CLOSE, 3 RESET.

---

## 2. Closed-loop logic (one control period, Control_Task.vi)

Executed every Ts, in this order:

1. **Measurement.** Phase currents ia, ib, ic, encoder position θm and speed ωm come from the plant.
2. **Clarke** (abc → αβ), then electrical angle **θe = p·θm** (encoder mode), **SinCos**, **Park** (αβ → dq) gives **id, iq**.
3. **Motion_State_Machine** takes the command (OPEN/CLOSE/RESET), the state and the fault, and outputs the position reference **θref** and the drive enable.
   - RESET → IDLE. A fault or timeout → FAULT (RESET only leaves it).
   - From IDLE outside both home windows, OPEN/CLOSE starts a homing move. Inside a home window it resumes CLOSED/OPEN.
   - A move ends when |θ − θtarget| < εθ and |ω| < εω; then the state becomes OPEN or CLOSED and the position is held.
   - Load ON/OFF is not a state; it never resets the controller.
4. **Mode selection** (Mode Params.mode), see section 3.
5. **MTPA.vi** converts Tref to id_ref and iq_ref with two 1-D lookup tables built from the flux maps (id_ref = LUTid(Tref), iq_ref = LUTiq(Tref)). iq is limited to √(I_max² − id²). If MTPA is disabled: id_ref = id_const (default 1.0 A), iq_ref = Tref·inv_Kt.
6. **Current_Controller.vi.** Two PI controllers: vd_PI = PI(id_ref − id), vq_PI = PI(iq_ref − iq).
7. **Decoupling_FF.vi** (if enabled): ωe = p·ωm, vd = vd_PI − ωe·Lq·iq, vq = vq_PI + ωe·Ld·id (nominal Ld, Lq). The vector is scaled so that √(vd²+vq²) ≤ Vmax = Vdc/√3. While limited, the PI integrators are frozen (anti-windup).
8. **InvPark** (dq → αβ), then **SVPWM**, which gives duty cycles Da, Db, Dc (min/max zero-sequence injection).
9. **Fault_Detection** supervises current, speed, position error and Vdc. Fault code = Fault_Detection OR 4 (travel limit) OR 32 (timeout).
10. Duty cycles go to **Plant_Task** (inverter, SynRM electrical model, mechanics with end stops), and the new currents, position and speed close the loop.

When the drive is disabled (IDLE, FAULT): duties = 0.5, integrators held.

---

## 3. Logic of each mode (Mode Params.mode)

All modes share steps 1–3 and 5–10 above. The modes differ only in how Tref is produced.

### Mode 0: Position (default, verified)
- Position_Controller: **ωref = sat(Kpos·(θref − θ)·π/180, ±ωmax)** (P only).
- Speed_Controller: **Tref = sat(Kp·eω + Ki∫eω dt, ±Tmax)**, eω = ωref − ω. Integral state is kept between periods.
- Tmax comes from the MTPA table at the current limit (default 1.6 A gives about 0.87 N·m).
- Used for normal OPEN/CLOSE moves and for holding against load.

### Mode 1: Speed
- Stage 1: drive at constant **speed_cmd** (rad/s, default 20) toward the target, using the speed PI.
- Stage 2: within **switch_dist** (deg, default 10) of the target, decelerate to **torque_speed_limit** (default 15 rad/s).
- Stage 3: within **arrival_window** (deg, default 1), hand over to the Position-mode cascade and hold.

### Mode 2: Torque
- Stage 1: apply constant **torque_cmd** (N·m, default 2) as Tref toward the target (still limited by Tmax and the current limit).
- Stage 2: within **switch_dist**, speed-limited to **torque_speed_limit**.
- Stage 3: within **arrival_window**, Position cascade holds.
- Note: torque_cmd above Tmax is clipped by the current limit.

### Modes 3 and 4: Free-run speed / Free-run torque
- Mode 3 holds a constant speed **speed_cmd** (rad/s mech, 1000 rpm = 104.72) continuously; the reference is ramped at 500 rad/s². Torque is limited by the current limit (MTPA T_max).
- Mode 4 applies a constant **torque_cmd** (N·m) continuously; the speed is limited to ±**torque_speed_limit** (rad/s), where the speed controller holds it.
- The OPEN/CLOSE positions are not used: travel-limit and position-error checks (fault 4) and the move timeout (fault 32) are off. Overcurrent, overspeed and DC-link faults stay active (keep the overspeed limit above speed_cmd).
- Start: from power-up at CLOSED the drive starts at once; elsewhere press OPEN (or CLOSE) once. Stop: command 0, or RESET.
- Simulation: set End Stops stop_min = stop_max (for example 0 / 0) to switch the end stops off. The start position is brought into −90…270 deg.
- Sensorless: the speed gains are scaled ×0.25 in free-run.

**Tuning hints:** if a move overshoots, increase switch_dist before tightening arrival_window. If speed_cmd/torque_cmd are lowered, raise t_timeout (otherwise fault 32).

### Magnetic model modes (mag mode, plant side)
- 0: constant Ld_c / Lq_c. Torque capability ≈ 1.5·p·(Ld_c − Lq_c)·I_max²/2 (0.176 N·m with defaults). The MTPA torque limit follows Ld_c/Lq_c (v3).
- 1: Ld/Lq maps.
- 2: flux-linkage maps (default, data in MotorData\; the original data set is kept in MotorData_Original\).

### Angle source
- 0 = encoder (verified, unchanged). 1 = sensorless (HFI + PLL), see section 6. The encoder angle is always shown on the SL graphs for comparison.

---

## 4. Runtime vs pre-run parameters

**Principle.** Controls wired *inside* the main While loop are read every period and act immediately while running. Anything used by the set-up VIs *before* the loop (Main_Config_Validate, Magnetic_Map_Load, MTPA_Table, Plant_Setup, Gain_Calc, Control_Params_Build, Controller_Finalize, Startup_Position, History_Init) is read once at start. Changing it during the run has no effect until the next run. In particular **Control Params is built once**, so every field in it (gains, MTPA enable, Decoupling enable, limits, trip levels, t_timeout, state-machine windows) is fixed during a run.

### 4.1 Can be changed while running
| Control | Effect |
|---|---|
| OPEN, CLOSE, RESET, STOP | Commands |
| Load ON, TL (N·m) | Load torque applied to the plant; never resets the controller |
| auto sequence, t_open, t_close | Automatic OPEN/CLOSE timing |
| cycle interval (s), cycle count | Automatic repeat cycles |
| signal selector | Chooses the plotted history signal |
| run periods, chart every N periods | Run length and display decimation (verify, see note) |
| save params / log data | Save and log actions |

### 4.2 Must be set before pressing Run (cannot be changed in run mode)
| Group | Parameters |
|---|---|
| Control Params (whole cluster) | Position/Speed/Current gains, voltage limit, **MTPA.enable, MTPA.id_const, Decoupling.enable**, current limit, I_trip, w_trip, Vdc_min/max, pos_err_max, t_timeout, home window, εθ, εω |
| Gains | auto gains, position/speed/current bandwidths (gains are computed once) |
| Mode Params | mode, speed_cmd, torque_cmd, switch_dist, torque_speed_limit, arrival_window |
| Positions | CLOSED position, OPEN position, position limit min/max, end stops, actuator start position |
| Sensorless | Estimator, Sensorless Gains, start-up angle offset, HFI detail periods |
| Plant / motor | Motor Scalars (Rs, p, J, B), mag mode, Ld_c, Lq_c, inverter mode, angle source, f_sw, dt, Vdc, Vdc offset, dead time |
| Motor data | use default data folder, motor data folder (maps and MTPA table are built once) |
| Parameter files / log | params folder, load params, log folder |
| History | history length (buffers are created before the loop) |

To change any item in 4.2, press STOP, change it, run again. The shipped parameter file can be re-saved with **save params**.

> **Verification note (to complete on the LabVIEW machine):** section 4.1 follows the controls moved into the loop in v2 and the Main_Cycle_Logic / Main_Auto_Timer / Main_Stop_Logic / Main_Chart_Gate VIs. Items marked "verify" (run periods, chart every N) should be confirmed on the final Main diagram before sending.

---

## 5. Load torque behaviour (important for fault 4)

- The drive can hold only as much torque as the current limit allows (about 0.87 N·m at 1.6 A in the default setup). Above this, the rotor is pushed off the hold position and the tracking-error check trips **fault 4**.
- The load acts with or against the motion depending on direction, so OPEN and CLOSE under the same TL can behave differently.
- To work with a larger load: increase **current limit (A)** (check "MTPA T_max"), and set it before the run.
- **Torque limit:** MTPA T_max is computed from the flux maps at **current limit (A)** and written into Control Params MTPA.T_max and Speed.T_max before the run (typed values are overwritten): 1.6 A → 0.874 N·m, 3 A → 2.47 N·m, 22 A → 31.8 N·m. To verify: mode 4 with torque_cmd above the limit at an end stop and read the torque graph (22 A gave 31.82 N·m).

---

## 6. Sensorless operation

Details, equations and results: `Docs/SynRM_Sensorless_Technical_Documentation.docx`.

- **How the angle is found:** a +/-40 V square wave is injected on the estimated d-axis (HFI). The demodulated q-current response is the angle error; a PLL turns it into speed and angle. A back-EMF / active-flux observer runs beside it for comparison; its blend weight stays 0 below 30 rad/s, i.e. in the whole speed range of this actuator.
- **What changes in the loop in sensorless mode:** injection added to vd; HF-free currents to the current PI; current-loop gains x 0.6; id kept >= 0.5 A (iq scaled for the same torque); Sensorless Gains (Kpos 25, Kp_spd 0.0503, Ki_spd 1.58); position reference ramped at 600 deg/s in Position mode.
- **Controls (set before Run):** `Estimator` (hfi_amp, hfi_on, pll_kp, pll_ki, w_blend_lo/hi, Rs, Ld, Lq; v_dt and J are filled in automatically), `Sensorless Gains` (Kpos, Kp_spd, Ki_spd, rate_deg_s, cur_scale, id_min), `start-up angle offset (elec deg)` (test input, keep within +/-60), `HFI detail periods`.
- **Graphs (SL ...):** angle (encoder / estimate / observer), angle error and PLL input, speed (encoder / estimate), observer active flux, blend weight, HFI detail (injection and demodulated error at full rate). The encoder traces are only a reference in sensorless mode.
- **Expected:** angle error below about 1 elec deg, short peaks of about 3 elec deg at the start and end of a move; moves take about 0.45 s instead of 0.32 s (600 deg/s reference ramp).
- **Speed mode:** use arrival_window = 3 deg in sensorless mode.
- **Load (fault 4):** in sensorless mode a load step moves the rotor further before the loop catches it (0.5 N·m: about 8.7 deg, encoder 0.27 deg). The position-error window is therefore 4 × pos_err_max in sensorless mode. Keep the travel limits at least 10 deg away from the targets, for example −15 / 195 deg with end stops −20 / 200 deg. Verified: 0.5 N·m, full OPEN/CLOSE cycle, no fault.
- **Observer at standstill:** the observer angle drifts slowly at standstill (more under load). Normal; the controller uses HFI.
