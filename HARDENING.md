# Desk Assistant: changes from the original Jarvis app

This project is a modified copy of the open-source app at
https://github.com/AbuZar-Ansarii/Jarvis (MIT license, see LICENSE, kept unchanged).
The changes below reduce what the app can see and do. They were made without
being able to compile or run the app, so build it and test it before relying on it.

## What changed

| Area | Before | Now |
|---|---|---|
| Permissions | SMS read, receive and send; contact writing; all-files access; app usage stats; notification listener | All removed. Texts open as a draft in your SMS app. |
| Network | Plain HTTP allowed everywhere; cloud backup on | HTTPS only, except localhost, 127.0.0.1, 10.0.2.2 and *.local (offline Ollama, Home Assistant). Backup off. |
| Screen access | Read every app, including password fields | Password field text is never read. Banking, payment, password-manager, authenticator, permission and installer screens are hidden from the assistant, and it cannot tap, type, swipe or screenshot in them. |
| API key and Telegram token | Plain app storage | Encrypted storage (Android Keystore). Keys saved by older versions are moved over once. |
| Telegram pairing | First person to message the bot became the owner | Nobody is paired automatically. An unknown chat is told its chat ID, and you add it in Settings > Telegram. |
| Approval | A keyword check on one voice path, which spoke a question and then stopped | One approval gate that every task passes through. Risky tasks show an Allow / Deny box on the phone. No answer in 60 seconds means no, so a remote command cannot run while the phone is unattended. The risk word list is wider. |
| Defaults | Always listening on; cloud voice (Microsoft Edge speech) on | Both off until you turn them on. |
| Branding | JARVIS, "Iron Man" labels | Desk Assistant. "Iron Man" wording removed from the app. |

## Known limits

- Features that read your SMS or notifications ("Read my inbox", "Read my SMS") no longer work, and the permission screens may still list them. The README still describes them.
- The approval check looks for risk words in your request. It is a safety net, not a guarantee.
- Apps outside the protected list are still readable by the assistant. Do not leave customer chats open when you give it a task.
- Whatever the assistant reads on screen goes to the AI provider you chose, unless you use a local Ollama model.
- The cloud voice option still sends spoken text to Microsoft when you turn it on.
- Release builds are signed with the debug key. That is fine for your own phone, not for publishing.
- Not changed: Shizuku support, the camera "intruder photo" feature, the app-list permission.
