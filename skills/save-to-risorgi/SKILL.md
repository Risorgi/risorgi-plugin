---
name: save-to-risorgi
description: >-
  Save to the user's Risorgi what will still matter later: decisions and the reasons for them, preferences, facts about
  their projects and people, useful links. Use when the user says remember, save, keep, note this or "from now on", when
  something is decided, or when they ask for the takeaways of a conversation. Not for passing details, and never for
  passwords or other secrets.
license: MIT
---

# Save what will still matter

A good memory is one the user is glad to find a year from now, in an app that never saw this conversation.

## What to save

- A decision, and why it was made.
- A preference that holds from now on.
- A fact about a project, a person or a place the user will come back to.
- A page worth keeping.

Leave out what is over by tomorrow, what you said rather than what the user knows or chose, and anything they did not
mean to keep. Never save passwords, keys, payment details or identity numbers. Save something sensitive, such as health
or beliefs, only when the user asks for that very thing to be saved.

## How to write it

One note for each thing, in the language the user writes in. The first line is its name: short, plain and specific.
Then an empty line, and one to four sentences that make sense by themselves: who, what, when (a real date, never
"yesterday" or "next week") and why.

Write only what the user said or agreed to. A year, a reason or somebody's agreement that nobody mentioned stays out: the
user's other apps will take the note for a fact. When something is missing, save what you have, then ask for the rest.

```markdown
Reports go out on Fridays

Ana's team gets the weekly report on Friday before noon, as a PDF of one page. Decided on 12 March 2027, because Monday
was too late for their planning.
```

Risorgi keeps the day it was saved and the app that saved it, so leave those out.

## Steps

1. Look first: `search` for the subject. If a note already says it, leave it as it is.
2. If a note says something that has changed, tell the user and offer to put that note right, instead of adding a second
   one that disagrees with it. The words that `update_item` replaces are not kept, so rewrite a note only when the user
   asked for that or says yes:
   - Read it whole with `get_item` just before you write. If its `text` ends in "…[truncated]", read it again with a
     `max_characters` well above its `text_length`.
   - Send back all of it in `content`, with only what changed. Never send a text that was cut.
   - A long note, above 5,000 characters or so, is better left as it is: save a short new one that names it and says what
     changed, unless the user wants that very note rewritten.
3. Otherwise save it with `add_item`. A link is saved by itself: pass only the address, and Risorgi reads the page.
4. Give it one to three tags, in words the library already uses (`list_tags`). Name a space only when the user did, or
   when one clearly fits (`list_spaces`).
5. It goes to the user's own library. Name a team's `library` only when the user says so: everyone in that team will
   see it.
6. Tell the user what you saved, by name, in one line.

## When a tool says no

The user decides what their AI apps may do. If a tool answers that something is not allowed, say so once: they can allow
it in Risorgi, under Integrations › AI permissions. Show them what you wanted to save, and go on with what they asked.
Do not look for a way around it.

Move something to the Trash only when the user asks for it. They can put it back for 30 days.
