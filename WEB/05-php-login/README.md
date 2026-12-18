# #05 [WEB] Php Login

- **Points:** 106 | **Solves:** 374
- **Target / Artifact:** `http://34.100.195.217:8084`
- **Flag:** `Shaastra{w0w_u_g03_y03r_a45w3r}`

![Challenge Card](../../assets/05-php-login-card.png)

### 1. Reconnaissance
Visiting `http://34.100.195.217:8084` exposes a legacy authentication form whose banner and HTML comment (`ENCRYPTION: MD5`) note MD5 verification.

### 2. PHP Type Juggling ("Magic Hash") Vulnerability
Legacy PHP comparisons using loose equality (`==`) instead of strict comparison (`===` or `hash_equals()`):
```php
if (md5($input_password) == $stored_hash) { ... }
```
parse strings starting with `0e` followed solely by digits as `0 * 10^n = 0`. Any two distinct `0e<digits>` digests compare equal under `==`.

### 3. Exploitation & Remediation
Submitting `240610708` (whose MD5 is `0e462097431906509019562988736854`) satisfies `0 == 0`, authenticates cleanly, and prints the flag. Remediate using `password_hash()`, `password_verify()`, and `hash_equals()`.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/05-php-login-walkthrough-1.png)
