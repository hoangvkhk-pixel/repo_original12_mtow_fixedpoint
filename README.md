# Original12 MTOW Fixed-Point

This repository groups the two portable workflows for the original 12-branch `mtow_out` fixed-point optimization:

- `avl_portable/`: AVL backend
- `mlp_portable/`: MLP split normal/duck backend

Both workflows use the fixed-point logic:

`m0_guess -> cy_req = 9.81 * m0_guess / (q * S_ref) -> trim/sizing -> mtow_out -> update m0_guess`

## What is included

- runnable `src/`
- `init_mtow_Hmin200/`
- launcher `.bat` files
- `scripts/`
- `avl_optimize_portable/src_avl_full/`
- MLP models in `mlp_portable/models/`

## What is intentionally excluded

- previous optimization outputs (`gen_*`)
- temporary AVL runs (`runs/`)
- logs
- training data caches
- `.rar` archives

## Run

AVL:

- `avl_portable/run_avl_original12_fixedpoint_mtow_cy06_optimize.bat`

MLP:

- `mlp_portable/run_mlp_original12_fixedpoint_split300k_mtow_cy06_optimize.bat`
