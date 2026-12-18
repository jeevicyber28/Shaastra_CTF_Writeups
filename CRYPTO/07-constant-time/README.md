# #07 [CRYPTO] Constant Time

- **Points:** 151 | **Solves:** 465
- **Target / Artifact:** `ctaes.py`, `memo.txt`, `memo.txt.enc`, `vault.txt.enc`
- **Flag:** `Shaastra{no.inverse.no.nonlinearity.no.secret.a6d3}`

![Challenge Card](../../assets/07-constant-time-card.png)

### 1. Spotting the Missing "Slow Part"
Inspecting `ctaes.py` shows the engineer stripped multiplicative inversion in `GF(2^8)` from the AES S-box, leaving only the affine bit transform:
```python
sbox(x) = x ^ rotl8(x, 1) ^ rotl8(x, 2) ^ rotl8(x, 3) ^ rotl8(x, 4) ^ 0x63
```

### 2. Why Linearity Collapses AES
`AddRoundKey`, `ShiftRows`, `MixColumns`, and the affine-only key schedule all become affine over `GF(2)`. Ten rounds collapse into:
```text
E(P, K) = M_P * K xor b_P   (mod 2)
```

### 3. Recovering the Key via Gaussian Elimination
Using the known plaintext-ciphertext pair (`memo.txt` and `memo.txt.enc`):
1. Compute `b = E(P, 0)` with the all-zero key.
2. Encrypt with each single-bit key `2^i` (`i in 0..127`) to recover column `i` of `M_P` (`E(P, 2^i) xor b`).
3. Solve `M * K = C_memo xor b` over `GF(2)` via Gaussian elimination to recover key `76bba2c68c5ad5edb0aa0eef76413e46` and decrypt `vault.txt.enc`.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/07-constant-time-walkthrough-1.png)
