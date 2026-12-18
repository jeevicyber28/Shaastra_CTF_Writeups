# #16 [WEB] Laggy Tetris

- **Points:** 318 | **Solves:** 249
- **Target / Artifact:** `http://34.100.195.217:8081`
- **Flag:** `Shaastra{n3v3r_g0nn4_g1v3_y0u_4n_I_p13c3}`

![Challenge Card](../../assets/16-laggy-tetris-card.png)

### 1. Recognizing the Input-Buffering Architecture
Inspecting the frontend JavaScript at `http://34.100.195.217:8081` reveals that inputs (`L`, `R`, `X`, `Z`, `D`, `H`) are buffered into <=64-character strings per `2000 ms` window and submitted to JSON endpoints:
- `POST /api/start` returns a session token, deterministic piece deal, `window_ms` (`2000`), `max_actions` (`64`), `max_windows` (`15`), and `target_lines` (`50`).
- `POST /api/play` accepts `{"token": ..., "windows": [...]}`.

### 2. Offline Beam-Search Tetris Solver
Because the piece sequence is known up front, an offline 10x20 Tetris beam-search solver simulates all 4 rotations and placements with hard drop (`H`), scores boards for line clears and minimal holes/height, packs moves into `<= 64`-char windows, respects the 2s pacing intervals, and submits to `/api/play` until `status: "won"` returns the flag.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/16-laggy-tetris-walkthrough-1.png)
