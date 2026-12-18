# #15 [MISC] Torsion

- **Points:** 270 | **Solves:** 356
- **Target / Artifact:** `torsion.zip` (`befunge.py`, `torsion.bf`)
- **Flag:** `Shaastra{th353_4r3_n0t_th3_p4g3s_y0u_4r3_l00k1ng_f0r}`

![Challenge Card](../../assets/15-torsion-card.png)

### 1. Understanding the Befunge-93 Torus
`torsion.zip` contains a Befunge-93 flag checker (`torsion.bf`) and Python interpreter (`befunge.py`) running on an 80x25 wrap-around torus that reads input via `~`.

### 2. Why Static Reading Fails (Self-Modifying Grid)
Early instructions dynamically modify cells on the grid (such as cell `64`) using `p` (put) and later read modified values via `g` (get), mixing each consumed character into updated cells before verification.

### 3. Instrumenting the Interpreter
Instrumenting `befunge.py` around `~`, `p`, `g`, and `@` logs comparison operations and dumps stack/grid states so the valid input can be reconstructed and verified against the unmodified interpreter.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/15-torsion-walkthrough-1.png)
