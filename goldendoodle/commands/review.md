---
description: Review your organization's GoldenDoodle setup with what this AI already knows
---

Call the GoldenDoodle `get_setup_review` tool (with `organization` if the user holds more than one voice). Go through what it returns with the user, answering only from what you already know from your conversations with them: questions setup couldn't answer, people who have left, words they never use, readers the site doesn't mention, and dated facts that have changed. Leave out anything you aren't sure of.

Show the user exactly what you'll send, as a short list. Only after they say yes, call `send_setup_answers`. Never include drafts, client stories, donors' names or anything private. Tell them the suggestions are waiting on their voice's page in GoldenDoodle to accept or dismiss.
