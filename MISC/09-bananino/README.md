# #09 [MISC] Bananino

- **Points:** 154 | **Solves:** 421
- **Target / Artifact:** `bananino` (ELF binary)
- **Flag:** `Shaastra{k3y_g3n_m4k3s_m3_d1zzy}`

![Challenge Card](../../assets/09-bananino-card.png)

### 1. Reverse Engineering the Constraints
Disassembling `bananino` with `objdump` locates table `T` (`0x2020`) and encrypted reward table `F` (`0x2040`). A valid 12-char key (`A-Z0-9`) satisfies:
1. `(3 * k[i] + k[i+1]) & 0xff == T[i]` for `i = 0..10`
2. `xor_all(k) == 9`

### 2. Collapsing `36^12` Down to 36 Candidates
Rearranging `k[i+1] = (T[i] - 3 * k[i]) & 0xff` forces every subsequent byte once `k[0]` is picked. Testing the 36 candidates isolates `R3V3RS3M4NGO`, which decodes `F[i] ^ k[i % 12] ^ (7*i & 0xff)` to print the flag.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/09-bananino-walkthrough-1.png)
