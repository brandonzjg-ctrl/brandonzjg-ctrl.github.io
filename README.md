# Sandboxes

A single-page hub linking my single-file browser toys:

- ECG Sandbox — https://brandonzjg-ctrl.github.io/ecg-sandbox/
- Voxel Sandbox — https://brandonzjg-ctrl.github.io/voxel-sandbox/
- Ancient Life Sandbox — https://brandonzjg-ctrl.github.io/ancient-life-sandbox/
- Sheet Music Sandbox — https://brandonzjg-ctrl.github.io/music-sandbox/

Live at **https://brandonzjg-ctrl.github.io/**.

## Player card (login, verification, policies)

The hub is static (GitHub Pages), so accounts live only in this browser's `localStorage`
(key `sandbox-hub-card-v1`) — there is no server and no real security boundary.

- **Sign in / Create account** (`#authmodal`): player name (2–16: letters, digits, space, `_`, `-`)
  + passcode (≥ 6 chars, stored as SHA-256 with a random salt via `crypto.subtle`, FNV fallback).
  Creating a card requires: 13+, accepting the **Valley Policies v1** checkbox.
- **Verification** (`#fmver`): a 6-digit seal code is shown on a slip in the modal (no mail server);
  10-minute expiry, 3 wrong tries void the slip ("New code"). Unverified accounts are routed back
  to verification on sign-in. 5 wrong passcodes lock sign-in for 30 s.
- **Valley Policies v1** (`#polmodal`, six rules): Be kind · One player, one card · Play fair ·
  Keep your passcode private · Keep it PG (13+) · The worlds are shared. Accepting is recorded per
  account (`policyV`, `policyAt`); if `POLICY_V` bumps, sign-in re-asks (gate = 'policy').
- **Launcher gate**: clicking a card (`.titlelink`/`.art` overlay), the brand link, or pressing
  keys 1–4 calls `window.launch(href)`: gate `'ok'` → navigate; else remember `pending` and open
  the sign-in or policy modal; after success the pending href launches. Keys are ignored while a
  modal is open or an input is focused. Header pill `#acctbtn` shows `Name ✓` when signed in;
  the launch bar (`#chip1..#chip3`) shows the three steps. `window.__hub` exposes
  `gate()/launch()/state()/navigate(f)/reset()/setPolicy()/openAuth()/openPolicy()` for tests
  (`navigate` is injectable so tests never leave the page).
- CSS: `.modal/.sheet` dialogs (close ✕ / backdrop / Esc), `.slip` amber seal code, compact
  `@media (max-height:640px)` so the verify + policy dialogs fit an 800×479 window without scrolling.
