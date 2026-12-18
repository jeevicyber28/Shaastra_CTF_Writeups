# #01 [CRYPTO] Time Capsule

- **Points:** 50 | **Solves:** 491
- **Target / Artifact:** c1_time_capsule.zip (capsule.bin)
- **Flag:** `Shaastra{time.is.not.a.secret.key.2b9f}`

![Challenge Card](../../assets/01-time-capsule-card.png)

### 1. Initial Inspection & Key Idea
Extracting `c1_time_capsule.zip` gives the encryption script, `capsule.bin`, and a desk note narrowing the sealing moment to `23:47 IST` on `28 November 2026` (Chennai, UTC+05:30).

- The first 16 bytes of `capsule.bin` store the plaintext IV (`capsule[:16]`), and the remaining bytes are AES-128-CBC ciphertext (`capsule[16:]`).
- The AES key is derived deterministically from the millisecond Unix timestamp: `sha256(str(timestamp_ms).encode()).digest()[:16]`.

### 2. Narrowing the Search Space
Because the exact minute (`23:47:00.000` through `23:47:59.999 IST`) is known, there are only `60 * 1,000 = 60,000` candidate timestamps, which decrypt in under a second in Python by checking for valid PKCS#7 padding and readable UTF-8 text.

### 3. Solver Script
```python
from datetime import datetime, timedelta, timezone
from hashlib import sha256
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

ist = timezone(timedelta(hours=5, minutes=30))
start = datetime(2026, 11, 28, 23, 47, 0, tzinfo=ist)
raw = open("capsule.bin", "rb").read()
iv, ciphertext = raw[:16], raw[16:]

for offset in range(60_000):
    moment = start + timedelta(milliseconds=offset)
    ts_ms = int(moment.timestamp() * 1000)
    key = sha256(str(ts_ms).encode()).digest()[:16]
    try:
        pt = unpad(AES.new(key, AES.MODE_CBC, iv).decrypt(ciphertext), 16).decode("utf-8")
        print(ts_ms, moment.isoformat(), pt)
    except (ValueError, UnicodeDecodeError):
        pass
```

### 4. Root Cause
A predictable timestamp should never serve as the sole secret input to key derivation. Generate a high-entropy key with a CSPRNG and store timestamps only as non-secret metadata.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/01-time-capsule-walkthrough-1.png)
