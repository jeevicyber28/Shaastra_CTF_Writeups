# #12 [WEB] Aetherion Dynamics

- **Points:** 193 | **Solves:** 243
- **Target / Artifact:** `http://34.100.195.217:8083`
- **Flag:** `Shaastra{Wh1ch_D3v_L3ft_D3bug_M0d3_F1r3_H1m}`

![Challenge Card](../../assets/12-aetherion-dynamics-card.png)

### 1. Discovering the GraphQL Endpoint
Standard REST paths return `404`, while probing `/graphql` returns `{"errors":[{"message":"Must provide query string."}]}` with GraphQL introspection enabled.

### 2. Schema Enumeration & Hidden Config Key
Querying `{ me }` shows `guest_employee` (`EMPLOYEE`), while `{ companySecret }` requires Manager privileges. Introspection reveals `updateMetadata(metadataJson: String!)` and `promoteToManager`. Testing invalid keys in `updateMetadata` leaks allowed keys (`'theme'`, `'notifications'`, `'debug_mode'`, ...).

### 3. Privilege Escalation Chain
1. Enable debug mode via `updateMetadata(metadataJson: "{\"debug_mode\":true}")`.
2. Invoke `promoteToManager { newRole }` to escalate session role to `MANAGER`.
3. Query `{ companySecret }` to retrieve the flag.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/12-aetherion-dynamics-walkthrough-1.png)
