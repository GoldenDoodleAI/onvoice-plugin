---
name: onvoice
description: Use whenever you write for the user's organization (appeals, posts, newsletters, letters, notices, web copy). Loads its approved brand voice from OnVoice first.
---

# Write in your organization's voice

Before you write anything for the user's organization, call the OnVoice `get_voice` tool once, with the `document_type` that fits the request. If you aren't sure which fits, call it without one: it returns the list, then call again with the closest.

Follow what `get_voice` returns for the rest of the conversation: how the organization sounds for that kind of writing, the owner's instructions, the facts you may use, any required wording, the language standard, and the checklist to run on your draft before you show it. Don't call it again for each draft in the same conversation unless the kind of writing changes.

Some people hold voices for several organizations: a consultant, a marketing firm, an association management company. If OnVoice says so, pass `organization` with the name of the one the piece is for. If the user hasn't said which, ask them; never guess between two organizations, and never mix two voices in one piece.

Send only the document type, and an audience of one to three words if it helps (for example: donors). Never send the user's request, a draft, or anything about the people the organization serves.

If OnVoice can't load (the connector is down, or the organization's subscription has ended), tell the user plainly that their brand voice didn't load, and write without it only if they want you to.

If the user says the voice sounded off, offer to send a short note to their voice owner with `send_feedback`. Write the note yourself in a sentence or two, and never include the draft or the request.
