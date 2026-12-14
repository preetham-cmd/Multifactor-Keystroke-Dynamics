# RhythmID — Typing Rhythm Login Demo

A small VS Code project demonstrating keystroke dynamics (behavioral biometrics) alongside password authentication.

## Requirements
- Node.js (LTS recommended)
- VS Code

## Run
1. Extract the ZIP file.
2. Open the extracted `typing-biometric-login` folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Run:

   ```bash
   npm install
   npm start
   ```

5. Open http://localhost:3000 in your browser.

## Try it
1. Enter a demo username (3–30 letters/numbers/underscore/hyphen) and a test password (8–128 characters).
2. Type the same password three times at a natural pace. After each typing attempt, click **Capture typing sample**.
3. Click **Create account**.
4. Type the password again and click **Log in**.
5. Click **Log out** to end the session.

## Important limitations
- This is an educational prototype, not production-ready authentication.
- Accounts are stored in memory and are lost when the server restarts.
- The timing threshold is illustrative and will not reliably distinguish every user.
- Do not use a real or reused password.
- For production: use a database, HTTPS, a strong `SESSION_SECRET`, rate limiting, CSRF protections where applicable, account recovery, security testing, and a privacy policy. Provide a fallback because typing rhythm can change with fatigue, keyboard, device, or accessibility needs.
- Keep this project on localhost unless you have implemented production security controls.

## Production session secret
On macOS/Linux, set `SESSION_SECRET` in your environment before starting. On Windows PowerShell:

```powershell
$env:SESSION_SECRET = "replace-with-a-long-random-secret"
npm start
```
