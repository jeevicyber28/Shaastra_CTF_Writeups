# #13 [WEB] 404

- **Points:** 210 | **Solves:** 205
- **Target / Artifact:** `http://34.100.195.217:8082`
- **Flag:** `Shaastra{th353_4r3_n0t_th3_p4g3s_y0u_4r3_l00k1ng_f0r}`

![Challenge Card](../../assets/13-404-card.png)

### 1. Exploring the 404 Support Form
The custom 404 page exposes a support-ticket report form whose backend serializes the ticket via unsafe string concatenation instead of a JSON serializer.

### 2. JSON Field Injection & Privilege Flow
1. Submitting `x","visibility":"internal` inside the note parameter breaks out of the JSON string literal and injects `"visibility":"internal"`.
2. Marking the ticket internal triggers escalation and leaks a staff vault token.
3. Using the staff token in the triage queue across two other teams and calling `/api/vault/unhide` reveals the flag.

### 3. Root Cause
Always serialize structured payloads with `json.dumps` / `JSON.stringify` and enforce strict server-side allowlists.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/13-404-walkthrough-1.png)
