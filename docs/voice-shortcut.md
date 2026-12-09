# "Hey Siri, Archon note" (iPhone Shortcut)

Dictate an idea any time; it lands in `inbox/voice/` and shows up in the 9:45 PM check-in.

## 1. Make a GitHub token (one time)
GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
- Repository access: **Only select repositories → marimbel/archon**
- Permissions: **Contents → Read and write** (nothing else)
- Expiration: your choice (90 days is a good default)
Copy the token. It only goes into the Shortcut on your phone — never paste it into a chat or this repo.

## 2. Build the Shortcut
Shortcuts app → + → name it **Archon note**. Add these actions in order:

1. **Dictate Text** — Stop Listening: After Pause
2. **Base64 Encode** — input: Dictated Text, Line Breaks: None
3. **Current Date**
4. **Format Date** — Date Format: Custom, `yyyy-MM-dd-HHmmss`
5. **Get Contents of URL**
   - URL: `https://api.github.com/repos/marimbel/archon/contents/inbox/voice/[Formatted Date].md`
   - Method: **PUT**
   - Headers:
     - `Authorization` = `Bearer <your token>`
     - `Accept` = `application/vnd.github+json`
   - Request Body: **JSON**
     - `message` (Text) = `voice note`
     - `content` (Text) = *Base64 Encoded* variable
6. **Show Notification** — `Sent to Archon`

## 3. Use it
"Hey Siri, Archon note" → talk → done. Also works from the Action Button, Back Tap, or a home-screen icon.

## Replying to the check-in
No setup needed: when the 9:45 PM notification opens the chat, tap the mic in the Claude app and talk.
