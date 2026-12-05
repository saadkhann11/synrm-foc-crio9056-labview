SynRM position control - complete package (encoder and sensorless)
====================================================================

LabVIEW 2025 (files saved for LabVIEW 2025; they also open in newer versions).
Keep the folder structure; the VIs find each other by relative path.
Open every part through its own project file (.lvproj).

ENCODER
-------
1_Phase1_Simulation                  Phase 1 simulation, encoder (double precision)
   Project:  SynRM_Phase1.lvproj
   Main VI:  SynRM_Encoder_Main.vi

2_Phase2_FXP_with_Plant_Simulation   Phase 2, fixed point, runs on the PC with the Phase 1 plant
   Project:  SynRM_Phase2_FXP.lvproj         (Blocks, Sections, README.md)
   Test_ClosedLoop\  SynRM_Phase2_ClosedLoop_Test.lvproj -> SynRM_Encoder_Main.vi (encoder)
   Test_Sensorless\  SynRM_Sensorless_FXP_Test.lvproj   -> SynRM_Main.vi, angle source = 1

3_FPGA_Structure                     FPGA / RT / host structure for the cRIO-9056
   Project:  SynRM_FPGA.lvproj
   FPGA_Main.vi: encoder or sensorless, selected with the "Sensorless" register
   Loop 5 makes the triangle PWM carrier itself (Triangle_Carrier_FXP.vi), see Docs\Project2_Structure.md

4_Encoder_FPGA                       Encoder decode test on the FPGA (NI-9215, 0-10 V)

SENSORLESS
----------
File1_Sensorless                     Phase 1 simulation, sensorless only
   Project:  SynRM_Sensorless.lvproj
   Main VI:  SynRM_Sensorless_Main.vi

File2_Switchable                     Phase 1 simulation, encoder or sensorless
   Project:  SynRM_Switchable.lvproj
   Main VI:  SynRM_Main.vi            (angle source: 0 = encoder, 1 = sensorless)

3_FPGA_Structure_Sensorless_Only     FPGA structure without encoder input
   Project:  SynRM_FPGA_Sensorless_Only.lvproj

(The fixed-point sensorless estimator is in 2_Phase2_FXP_with_Plant_Simulation\Blocks and
 3_FPGA_Structure\FPGA; the sensorless FPGA section is wired into Loop 4 of both FPGA structures.)

OPERATING MODES (all parts)
---------------------------
Mode Params.mode / Operating_Mode:
   0 Position   1 Speed   2 Torque   3 Free-run Speed   4 Free-run Torque
Free-run speed: speed_cmd in rad/s (1000 rpm = 104.72). Free-run torque: torque_cmd in N.m,
speed limited to torque_speed_limit. In the simulation set End Stops stop_min = stop_max
(for example 0 / 0) to switch the end stops off for a free-run test.
Torque limit = MTPA T_max computed from the flux maps at "current limit (A)" (see the
sensorless technical documentation, section 10).

DOCS
----
Docs\SynRM_Phase1_Encoder_VI_Technical_Documentation.docx   all encoder VIs
Docs\SynRM_Sensorless_Technical_Documentation.docx          sensorless extension, free-run modes,
                                                            torque limit, load test, timing,
                                                            sensorless-only FPGA, SubVI check
Docs\SynRM_Operation_Faults_and_Parameters.md                operation, fault codes, parameters
Each part also has its own Docs folder or README.

Not included: hardware tests, FPGA compilation, mechanical load model.
Nothing has been run on the cRIO.
