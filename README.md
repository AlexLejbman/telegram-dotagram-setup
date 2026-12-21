# Telegram to ChatGPT Dot: Dotagram setup skill

Use this skill to connect the private chat of a dedicated Telegram bot to your ChatGPT Dot through [Dotagram](https://github.com/evansumarosenberg/Dotagram). An incoming message can trigger a reply without polling or leaving your computer on. The repository provides instructions, not the bridge software.

## Choose your workflow

- **Private chat with your own bot:** use the [main setup skill](skills/telegram-dotagram-setup/SKILL.md). Start here if you want to message your Dot directly in Telegram.
- **Selected existing Telegram Business chats:** use the [Telegram Business add-on](docs/telegram-business-addon.md). This separate scenario needs a bridge that supports connected business bots; the main skill does not enable it.

**Ava is the project owner's Dot name in the examples. Use your own Dot's name.**

## Install in Codex

From a working directory with Node.js and npm:


```bash
npx skills add AlexLejbman/telegram-dotagram-setup --skill telegram-dotagram-setup
```

Choose Codex in the installer. In a new session, ask:

> Use $telegram-dotagram-setup to connect my dedicated Telegram bot's private chat to my ChatGPT Dot. Run one owner-only test first; leave ongoing replies off.

You can also give [SKILL.md](skills/telegram-dotagram-setup/SKILL.md) to your agent directly. Installing the skill does not connect your accounts or deploy the bridge.

## What you need

- A dedicated Telegram bot created through the official BotFather.
- Access to ChatGPT Sites and plugin setup, and a ChatGPT Dot that supports [MCP Events](https://developers.openai.com/plugins/build/mcp-events).
- The account owner to enter the bot token in the protected hosting secret field, verify the Telegram account, and send the agreed test phrase. Never paste secrets into a chat.

A successful test means an incoming Telegram message triggered the Dot and Telegram accepted a reply in the same bot chat. The one-time test stops after the agreed reply. Ongoing replies require separate approval and are subject to the task's actual run limits.

## What has been tested

The main workflow is for one owner and one private bot chat. It does not cover groups, other people's private chats, Telegram Business or history import. In the live pilot, five separate messages triggered five replies in about six minutes, and a later message triggered another reply the next day. A fresh install using only the published skill has not yet been independently verified. The add-on documents its own pilot status separately.

## Feedback and license

[Open an issue](https://github.com/AlexLejbman/telegram-dotagram-setup/issues/new) or use the [existing feedback thread](https://github.com/AlexLejbman/telegram-dotagram-setup/issues/1). Tell us which workflow you tried, the last step that worked, and whether Telegram returned a reply. Do not share tokens, verification codes, private messages, chat IDs or links with secrets.

[Dotagram](https://github.com/evansumarosenberg/Dotagram) was created by Evan Suma Rosenberg and is distributed separately. This repository's materials are under the [MIT license](LICENSE).
