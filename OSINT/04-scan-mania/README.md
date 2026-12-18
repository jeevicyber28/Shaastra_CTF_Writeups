# #04 [OSINT] Scan Mania

- **Points:** 105 | **Solves:** 395
- **Target / Artifact:** diskkkk.zip (diskkkk.img)
- **Flag:** `Shaastra{Th!s_1s_the_fl@g}`

![Challenge Card](../../assets/04-scan-mania-card.png)

### 1. Inspecting & Extracting the Partition
Unzipping `diskkkk.zip` yields a 100 MB raw disk image (`diskkkk.img`) containing an MBR partition table with an ext4 filesystem starting at sector `2048` (`202752` sectors). Extracting that slice with `dd` produces `part.img`, inspectable directly via `debugfs`.

### 2. Enumerating Files & Detecting Spoofed Extensions
Checking directories with `debugfs -R 'ls -l ...'` uncovers `window.png` and `flag`. Running `file` on extracted copies shows both are actually HEIF/HEIC images (`ISO Media, HEIF Image HEVC Main or Main Still Picture Profile`).

### 3. Recovering Both Halves of the Flag
1. **First Half (Image Metadata):** Inspecting `window.png` metadata reveals a multi-layer Base64 string beginning with `Vm14U1MySXlSa2RpUm14VllXdEtjVmxz...`; repeated Base64 decoding recovers `Shaastra{Th!s_1s`.
2. **Second Half (HEIC Image Content):** Decoding the HEIC image `flag` renders handwritten text reading `_the_fl@g}`.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/04-scan-mania-walkthrough-1.png)
