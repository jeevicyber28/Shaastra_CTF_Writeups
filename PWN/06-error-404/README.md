# #06 [PWN] ERROR 404!

- **Points:** 107 | **Solves:** 363
- **Target / Artifact:** `nc 34.100.195.217 5001` (binary: `err`)
- **Flag:** `Shaastra{th3_c4k3_w4s_4_l13_but_th3_0v3rfl0w_w4s_r34l}`

![Challenge Card](../../assets/06-error-404-card.png)

### 1. Inspecting the Binary
Disassembling `err` reveals `vuln()` without a stack canary:
- `access_level` sits at `[rbp - 0x4]`, initialized to `0`.
- The username buffer `buf` begins at `[rbp - 0x50]`.
- Unbounded `scanf("%s", buf)` checks whether `access_level == 0x539` (`1337`).

### 2. Calculating Offset & Payload
The offset from `rbp - 0x50` to `rbp - 0x4` is `80 - 4 = 76` bytes. Unlike `strcpy()`, `scanf("%s")` only terminates on whitespace (not null bytes), allowing a direct 32-bit little-endian overwrite with `p32(0x539)`:
```text
[76 bytes padding] + [p32(0x539)]
```

### 3. Root Cause
Sending 76 filler bytes followed by little-endian `0x00000539` to `nc 34.100.195.217 5001` sets `access_level = 1337` and prints the flag. Always enforce bounded input widths (`fgets()` or width-limited `scanf`).

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/06-error-404-walkthrough-1.png)
