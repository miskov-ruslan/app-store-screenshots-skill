# Connect the StoreLight MCP server

The user does these steps. Do not ask them to paste the key into the chat.

1. Sign in at https://storelight.dev/en/account and create a key under **Keys for AI assistants**. The account is free and comes with credits for a first set.
2. Copy the command shown there and run it in a separate terminal window, not with `!` inside Claude Code: otherwise the key ends up in the conversation. Right after the key is created the command already contains it. The key is shown only once. For Claude Code the command looks like this:

   ```bash
   claude mcp add-json storelight --scope user '{"type":"http","url":"https://storelight.dev/api/mcp","headers":{"Authorization":"Bearer YOUR_KEY"},"timeout":120000}'
   ```

   `--scope user` keeps the key in the user's own settings, outside the project.
3. Check it:

   ```bash
   claude mcp get storelight
   ```

   The status should be `Connected`.
4. Start a new Claude Code session, so that it loads the tools, and repeat the request there.

Cursor, VS Code, Codex and Gemini CLI: the same page has settings for each of them. They are also on https://storelight.dev/en/mcp.

## If it does not connect

- **401**: the key was not copied in full, the command still had `YOUR_KEY` or `sl_live_…` instead of the key, or the key was revoked. Create a new one.
- **Connected, but no tools**: start a new session.
- **The key got into the chat or a file**: revoke it on the account page and create a new one.
- **The server exists with an old key**: run `claude mcp remove storelight -s user`, then add it again.
