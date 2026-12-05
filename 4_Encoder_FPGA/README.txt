Encoder decode - FPGA test

Encoder_FPGA_Test.vi
  One While Loop for testing the encoder directly on the FPGA (no simulation):
  - Mod7/AI1 (Encoder) is the FPGA I/O placeholder - replace it with the NI-9215 Mod7 AI1 I/O node [ref 1].
  - Encoder_Decode_FXP.vi runs every iteration; the previous position is kept in a shift register.
  - Indicators: Encoder Voltage (V), Position (deg), Speed (rpm), w (rad/s), Theta_m (rad), Theta_e (rad), Encoder OK.
  - Add a Loop Timer and set Enc Params inv_Ts to the loop rate in 1/s [ref 2].
  - Enc Params defaults: zero offset 0 deg, pole pairs 2, inv_Ts 10000 (100 us loop), electrical offset 0 rad [ref 3].
  - Stop button ends the loop.
  Put both VIs under the FPGA target of your project.

Formulas and full description: section 11 of 1_Phase1_Simulation\Docs\SynRM_Phase1_Encoder_VI_Technical_Documentation.docx
and the "Encoder decode" section of 3_FPGA_Structure\Docs\Project2_Structure.md.

Encoder_Decode_FXP.vi
  The decode subVI (0 V = 0 deg, 10 V = 360 deg, GEL 2351). Inputs: Encoder Voltage (V), Enc Params,
  Position Prev (deg). Outputs: Position (deg), Speed (rpm), w (rad/s), Theta_m (rad), Theta_e (rad),
  Encoder OK, Position Prev out (deg).
