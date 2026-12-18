# #14 [PWN] DYnasty

- **Points:** 231 | **Solves:** 305
- **Target / Artifact:** `nc 34.100.195.217 5000` (binary: `DYnasty`)
- **Flag:** `Shaastra{th3_n0rth_r3m3mb3rs_3v3ry_r3turn_4ddr3ss}`

![Challenge Card](../../assets/14-dynasty-card.png)

### 1. Binary Protections & Vulnerabilities
`DYnasty` is a 64-bit PIE ELF with Full RELRO and NX enabled, but no stack canary:
- `vuln()` reads two unbounded `scanf("%s")` inputs into a 64-byte buffer and passes the first directly to `printf` (format string vulnerability).
- `pf()` executes `system("cat D_A_flag.txt")`.

### 2. Two-Stage Exploit Strategy
1. **Defeat PIE via Format String:** Leaking `%15$p` on the first prompt reveals saved return address `main + 9` (`PIE_base + 0x120c`), recovering `PIE_base`, `pf() = PIE_base + 0x1169`, and a `ret` gadget.
2. **Stack Overflow & Alignment:** On the second prompt, send 72 bytes of padding (`64` buffer + `8` saved RBP), a `ret` gadget for 16-byte stack alignment before `system()`, and `pf()`:
```text
[72 bytes padding] + [ret gadget] + [PIE_base + 0x1169]
```

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/14-dynasty-walkthrough-1.png)
