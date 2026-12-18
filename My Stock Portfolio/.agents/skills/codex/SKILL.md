---
name: codex
description: >-
  Connect and authenticate the VPS with Hermes Codex OAuth using Device Auth mode,
  verify ai-gateway completions, and log the refresh timestamp.
---
# 🧠 Skill: `/codex`

## Objective
To seamlessly connect and authenticate the system with Hermes Codex OAuth using Device Auth mode. The Access Token natively expires **10 days** after login, meaning this skill must be executed periodically whenever the token drops.

> [!WARNING]
> Avoid running separate `codex login` flows across multiple machines (e.g., Windows PC and VPS) on the same ChatGPT account (`darkxzdragon@gmail.com`). OAuth refresh-token rotation and multi-session security checks can trigger early `token_revoked` errors on the other machine before the 10-day window expires.

## Execution Steps

1. **Initiate Device Login:**
   - Execute the command: `ssh root@185.250.38.247 "codex login --device-auth"`
   - The CLI will output a Device Login URL and a Code.

2. **User Action:**
   - Provide the authentication instructions to the user clearly in the chat:
     > เปิดเบราว์เซอร์ไปที่ลิงก์นี้: [URL]
     > กรอก Code นี้: [CODE] (ล็อกอินด้วย account darkxzdragon@gmail.com)
   - Do NOT ask the user to paste any localhost URLs back. Wait for them to confirm they have completed the login on their browser.

3. **Verification:**
   - Once the user confirms, the CLI process on the VPS should have automatically completed and updated `/root/.codex/auth.json`.
   - Run a quick curl test through `ai-gateway.js` using `gpt-5.6-terra` to ensure the new token is working:
     `ssh root@185.250.38.247 "curl -H 'x-agent-id: antigravity' -H 'Content-Type: application/json' -d '{\"model\":\"gpt-5.6-terra\",\"messages\":[{\"role\":\"user\",\"content\":\"Ping\"}]}' http://localhost:18810/openai/v1/chat/completions"`
   - Confirm to the user that the connection is active and state that it will last for the next 10 days (unless invalidated by another device login on the same account).

4. **Logging:**
   - On success, append a log entry into `docs/skills/codex-login.log` in the local repo with the current Date and Time. Format: `[YYYY-MM-DD HH:mm:ss] Hermes Codex successfully connected.`
   - Ensure you commit and push this log to the VPS to maintain the historical record.
