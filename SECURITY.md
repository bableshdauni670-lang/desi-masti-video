# Security & Stability Rules
- Never commit API keys, passwords, private addresses, or raw bank/UPI numbers to GitHub.
- Mask sensitive bank and UPI details in UI and logs (e.g., `XXXX`).
- Enforce user-level access checks so one user cannot read another user's private records.
- Keep video playback active on Like, Comment, and Subscribe; offload heavy network/image work off the UI thread.
