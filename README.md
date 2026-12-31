# Sandboxes

A single-page hub linking my single-file browser toys:

- ECG Sandbox — https://brandonzjg-ctrl.github.io/ecg-sandbox/
- Voxel Sandbox — https://brandonzjg-ctrl.github.io/voxel-sandbox/
- Ancient Life Sandbox — https://brandonzjg-ctrl.github.io/ancient-life-sandbox/
- Sheet Music Sandbox — https://brandonzjg-ctrl.github.io/music-sandbox/
- Piano Sandbox — https://brandonzjg-ctrl.github.io/piano-sandbox/

Live at **https://brandonzjg-ctrl.github.io/**.

## Entering (one time, no password)

There is **no passcode**. The hub is static (GitHub Pages), so the card lives only in this
browser's `localStorage` (key `sandbox-hub-card-v1`, `{accounts:{...}, session}`).

1. Give a **player name** (2–16 letters, digits, space, `_`, `-`), your **birthdate**, and a
   **parent/guardian's Gmail** (required when the birthdate makes you under 13; optional but
   format-checked — must end `@gmail.com` — when 13+). Tick the Valley Policies box → **Enter**.
   Age is computed on the birthdate (`ageFrom`), the tag next to the parent field says
   "(required — you are N)" / "(not needed — you are N)". Birthdate and parent Gmail are stored
   in the browser card only (`birth`, `ageAtEntry`, `parent`), shown in the signed-in panel, and
   never sent anywhere.
2. **Quick browser check** (`#fmver`): a 6-digit seal code is shown on an amber slip (no mail
   server); type it. 10-minute expiry, 3 wrong tries void the slip ("New code").
3. Done. The browser is remembered (`store.session`) — on every later visit you are already in;
   no prompt, no code. Signing out keeps the checked card, so re-entering the same name skips the
   code.
4. **Valley Policies v1** (`#polmodal`, six rules): Be kind · One player, one card · Play fair ·
   One browser, one card (no passwords) · Keep it PG (under 13 enters with a parent's Gmail) · The worlds are shared. Acceptance is
   stored per card (`policyV`, `policyAt`); if `POLICY_V` bumps, entry re-asks (gate `'policy'`).

Cards from the pre-birthdate version (verified, no `birth`) still enter; `__hub.state()` and `__hub.cards()` expose birth/age/parent.

The launcher gate: clicking a card, the brand link, or keys 1–5 calls `window.launch(href)` —
gate `'ok'` navigates; otherwise it remembers `pending` and opens the enter / policy dialog, and
launches it as soon as entry succeeds. Keys are ignored while a dialog is open or an input is
focused. Header pill `#acctbtn` shows `Name ✓`; launch bar chips `#chip1..#chip3` show the steps.
`window.__hub` exposes `gate() launch() state() navigate(f) reset() setPolicy() openAuth()
openPolicy()` (`navigate` is injectable so tests never leave the page). Dialogs close on ✕,
backdrop or Esc; `@media (max-height:640px)` keeps them unclipped at 800×479.
