# #08 [CRYPTO] Quorum

- **Points:** 152 | **Solves:** 456
- **Target / Artifact:** `c3_quorum.zip`
- **Flag:** `Shaastra{never.zero.is.never.random.c58e}`

![Challenge Card](../../assets/08-quorum-card.png)

### 1. Understanding the Scheme
`c3_quorum.zip` splits a 32-byte AES-GCM key byte-by-byte via 3-of-5 Shamir secret sharing over `GF(2^8)` (`f(x) = s xor a*x xor b*x^2`) across 1,080 hourly re-deals, keeping Meera (`x = 2`) and Kabir's (`x = 5`) shares.

### 2. Spotting the Biased Coefficient Bug
The dealer draws coefficients using `1 + secrets.randbelow(255)`, restricting `a` and `b` to `[1, 255]` (`!= 0`).

### 3. Eliminating Wrong Key Bytes Over 1,080 Hours
For each candidate key byte guess `s' in [0, 255]` and each hour's `(m, k)` shares:
```text
m xor s' = 2*a xor 4*b
k xor s' = 5*a xor 25*b
```
Solving the 2x2 system over `GF(2^8)` yields `(a, b)`. Any guess producing `a == 0` or `b == 0` in any of the 1,080 re-deals is eliminated, leaving key `26974403911edd1dd5a2bbbe529716838a31412a8ecc058df622e15d4d327a23` to decrypt `vault.enc`.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/08-quorum-walkthrough-1.png)
