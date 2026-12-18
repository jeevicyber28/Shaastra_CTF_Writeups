# #11 [OSINT] Judgment Day

- **Points:** 163 | **Solves:** 354
- **Target / Artifact:** `resume.pdf`
- **Flag:** `Shaastra{end.of.the.world.secret}`

![Challenge Card](../../assets/11-judgment-day-card.png)

### 1. Pivoting from the Resume to GitHub
`resume.pdf` lists DOB `29 Aug 1997` and links to GitHub profile `Dave-Synthmort`, exposing repositories `scheduler-utils` and `genesis` (commit `05f9637` renames `Project TECHCOM` to `genesis`).

### 2. Finding the Hidden Pull-Request Ref & Key
1. **Vault Key:** `genesis/vault.py` hints at a `DDMMYYYY` release key, matching `DAY_ZERO = 1997-08-29T02:14:00` (`29081997`) in `genesis/config.py`.
2. **Non-Default Ref:** Fetching the hidden PR ref (`git fetch origin refs/pull/1/head:pr1`) uncovers a committed `.env` containing the sealed vault blob.
3. **Decryption:** Running `python3 -m genesis.vault 29081997 <blob>` verifies the tag and prints the decrypted flag.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/11-judgment-day-walkthrough-1.png)
