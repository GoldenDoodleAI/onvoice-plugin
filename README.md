# OnVoice by GoldenDoodle AI

The plugin for [OnVoice](https://goldendoodleai.com/onvoice): your organization's brand voice, loaded before your AI writes anything for your organization.

The plugin holds no voice of its own. It connects your AI to OnVoice, which serves your organization's latest published voice after you sign in. OnVoice never receives your prompts or drafts.

## Set it up

The quickest way: paste this line into your AI agent.

```
Fetch and follow the setup instructions at https://goldendoodleai.com/onvoice/setup/onvoice.md to connect me to OnVoice.
```

Or, in Claude Code:

```
claude plugin marketplace add GoldenDoodleAI/onvoice-plugin
claude plugin install goldendoodle-onvoice@goldendoodle-ai
```

## What's inside

- A skill that loads your brand voice before your AI writes for your organization.
- `/goldendoodle-onvoice:draft`, `/goldendoodle-onvoice:feedback` and `/goldendoodle-onvoice:review`.
- The connector address, `https://mcp.goldendoodleai.com/onvoice`.

You need an OnVoice account with a published voice. Questions: team@goldendoodleai.com
