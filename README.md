# GoldenDoodle AI plugin

The plugin for [GoldenDoodle AI](https://goldendoodleai.com/goldendoodle): your organization's brand voice, loaded before your AI writes anything for your organization.

The plugin holds no voice of its own. It connects your AI to GoldenDoodle, which serves your organization's latest published voice after you sign in. GoldenDoodle never receives your prompts or drafts.

## Set it up

The quickest way: paste this line into your AI agent.

```
Fetch and follow the setup instructions at https://goldendoodleai.com/goldendoodle/setup.md to connect me to GoldenDoodle.
```

Or, in Claude Code:

```
claude plugin marketplace add GoldenDoodleAI/onvoice-plugin
claude plugin install goldendoodle@goldendoodle-ai
```

## What's inside

- A skill that loads your brand voice before your AI writes for your organization.
- `/goldendoodle:draft`, `/goldendoodle:feedback` and `/goldendoodle:review`.
- The connector address, `https://mcp.goldendoodleai.com/goldendoodle`.

You need a GoldenDoodle account with a published voice. Questions: team@goldendoodleai.com
