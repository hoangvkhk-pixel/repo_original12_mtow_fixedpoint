ORIGINAL12 MTOW FIXED-POINT MLP PORTABLE

Run:
  run_mlp_original12_fixedpoint_split300k_mtow_cy06_optimize.bat

Settings:
  backend = MLP split normal/duck
  normal model = models\aero_mlp_original12_normal_qkhead_300k_hard40k
  duck model = models\aero_mlp_original12_duck_qkhead_300k_hard40k
  cores = 10
  objective = mtow_out
  H optimization range = 200..10000 m
  a_dihedral_mag branch rules:
    normal_*_1 and normal_*_3 = 30..50 deg
    normal_*_2 = 0 deg
    duck_*_x = 0..10 deg
  cy_max = 0.6
  initial population per branch = 140
  fixed-point = on
  fp_relax = 0.5
  fp_max_iter = 10
  fp_tol_abs = 1.0 kg
  fp_tol_rel = 0.001

Output:
  gen_mlp_fixedpoint_split300k_original12_mtow_cy06_Hmin200

Initial populations:
  init_mtow_Hmin200

Log:
  logs\optimize_fixedpoint_mlp10_mtow_Hmin200.log

Logic:
  m0_guess -> cy_req = 9.81*m0_guess/(q*S_ref) -> trim/sizing -> mtow_out -> update m0_guess.
  Recheck final MLP best candidates with AVL before final comparison.
