---
name: goldendoodle
description: Use whenever you write for the user's organization (appeals, posts, newsletters, letters, notices, web copy). Loads its approved brand voice from GoldenDoodle first.
---

# Write in your organization's voice

Before you write anything for the user's organization, call the GoldenDoodle `get_voice` tool once, with the `document_type` that fits the request and the `audience` it's for. If you aren't sure which type fits, call it without one: it returns the list of types and audiences, then call again with the closest.

Work out the audience from the request and from who is writing: "a thank-you to our monthly givers" is donors, "a reminder to clients about Tuesday" is people served, "a note to the team about the new schedule" is staff, "our grant report to the foundation" is funders. Pass one to three plain words. If the request doesn't say who it's for, leave audience out and the public voice applies. Never pass a name or anything from the request beyond those few words.

Follow what `get_voice` returns for the rest of the conversation: how the organization sounds for that kind of writing, the owner's instructions, the facts you may use, any required wording, the language standard, and the checklist to run on your draft before you show it. Don't call it again for each draft in the same conversation unless the kind of writing or the audience changes.

Some people hold voices for several organizations: a consultant, a marketing firm, an association management company. If GoldenDoodle says so, pass `organization` with the name of the one the piece is for. If the user hasn't said which, ask them; never guess between two organizations, and never mix two voices in one piece.

Send only the document type and the audience in one to three words (for example: donors). Never send the user's request, a draft, or anything about the people the organization serves.

If GoldenDoodle can't load (the connector is down, or the organization's subscription has ended), tell the user plainly that their brand voice didn't load, and write without it only if they want you to.

If the user says the voice sounded off, offer to send a short note to their voice owner with `send_feedback`. Write the note yourself in a sentence or two, and never include the draft or the request.
