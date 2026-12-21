# Telegram–Dotagram add-on: how to use ChatGPT Dot in selected Telegram Business chats

This companion to telegram-dotagram-setup explains how a ChatGPT Dot can answer in an existing private Telegram conversation, whether personal or work-related. The other person does not need to message a separate bot. The Dot identifies itself as an AI assistant and does not impersonate the account owner.

**Ava is the project owner's Dot name in these examples. Use your own Dot's name.** The handoff phrase is an example of a command you configure, not a built-in Telegram or Dotagram command.

## How to use it

1. **Start with one private chat.** Explain that an AI assistant may reply and get the other person's agreement. In Telegram Business, allow the connected bot to access only the selected chat and grant the minimum permissions required. Do not replace a working connection just to try this guide.
2. **Check that your bridge supports Telegram Business.** The main skill covers a dedicated bot's own private chat. This add-on needs a bridge version or adaptation that accepts connected business-bot events, verifies the allowed chat and replies through that same connection. This guide does not install or include that adaptation. See [Telegram's Business Bot documentation](https://core.telegram.org/bots/features#business-bots).
3. **Set clear reply rules.** Only answer a direct request or an unmistakable continuation of the assistant's conversation. Label replies with the assistant's name. At work, limit replies to agreed topics, such as gathering details or sharing approved information. Leave prices, commitments and disputes to the account owner. Do not initiate outreach or share information from other chats.
4. **Test one reply, handoff and resumption.** Send one agreed incoming message and confirm that the assistant replies in that same chat. Test the owner's configured pause command, for example “Ava, I'll take it from here.” The assistant should acknowledge the handoff and pause. Ask the other person to address the assistant by name with a question to test resumption. Leave ongoing replies off until all checks pass.

**Pilot status:** an automated reply in one selected private chat was confirmed. Live handoff, resumption, and a fresh setup using this guide have not yet been verified. Do not publish private messages, chat IDs, credentials or URLs with embedded secrets.
