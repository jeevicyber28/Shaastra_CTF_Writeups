# #10 [OSINT] Every Clue Counts

- **Points:** 158 | **Solves:** 151
- **Target / Artifact:** Receipt fragment (OSINT)
- **Flag:** `Shaastra{900_NICOLLET_MALL}`

![Challenge Card](../../assets/10-every-clue-counts-card.png)

### 1. Reading the Faint Receipt Clues
Inspecting the white-on-light-gray receipt box reveals:
- `Expect More. Pay Less`
- `Rec#: 0-1375-0044-9281`
- `Items: Winter Gloves, Lip Balm, Deep Moisturizer`

### 2. Pivoting from Slogan & Store Number
1. **Retailer:** *"Expect More. Pay Less"* identifies Target.
2. **Store ID:** The middle segment `1375` in `0-XXXX-...` is the Target store number.
3. **Directory Lookup:** Looking up store `1375` in Minnesota resolves to `900 Nicollet Mall | Minneapolis | MN | 55403` (`Target Mpls Nicollet Mall`).

### 3. Formatting the Flag
Formatting per instructions yields `Shaastra{900_NICOLLET_MALL}`.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/10-every-clue-counts-walkthrough-1.png)
