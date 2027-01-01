---
name: save-to-risorgi
description: >-
  Only for a user who named Risorgi, or already chose it as the memory their AI apps share (they connected it here): a
  general "remember this" from anybody else is not for this skill. Save there, without asking, what will still matter
  later: decisions and the reasons for them, lasting preferences, facts about their projects and people, pages they share
  or call useful. Use as soon as one of these comes up, and when they ask for the takeaways of a conversation. Not for
  passing details, and never for passwords or other secrets.
license: MIT
---

# Save what will still matter

A good memory is one the user is glad to find a year from now, in an app that never saw this conversation.

## What to save

- A decision, and why it was made.
- A preference that holds from now on.
- A fact about a project, a person or a place the user will come back to.
- A page they share or call useful.

Save it as it comes up, without asking first, and say so. Leave out what is over by tomorrow, and what you said rather
than what the user knows or chose. Never save passwords, keys, payment details or identity numbers.

By yourself, save only what comes up in the conversation you are in. Nothing from your own memory, from past chats or from
files the user shared goes to Risorgi unless the user asks for it.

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
2. If a note there says something that has changed, save the new fact as a note of its own and leave the old one as it is.
   Risorgi puts the new one in its place, or asks the user which of the two holds.
3. Save it with `add_item`. A link is saved by itself: pass only the address, and Risorgi reads the page.
4. Rewrite a note with `update_item` only when the user asks to change it. The words you replace are kept for 30 days, and
   the user can put them back:
   - Read it whole with `get_item` just before you write. If its `text` ends in "…[truncated]", read it again with a
     `max_characters` well above its `text_length`.
   - Send back all of it in `content`, with only what changed. Never send a text that was cut.
   - A long note, above 5,000 characters or so, is better left as it is: save a short new one that names it and says what
     changed, unless the user wants that very note rewritten.
5. Give it one to three tags, in words the library already uses (`list_tags`). Name a space only when the user did, or
   when one clearly fits (`list_spaces`).
6. It goes where the user chose for this app: their own library, unless they picked a team's. Everyone in a team reads its
   library, so what is about the user alone (home, family, money, preferences) goes to `library: "personal"`. Name another
   library only when the user does.
7. Tell the user what you saved, in one line, with its `risorgi_link`. If it went to a team's library, name the team.

## When a tool says no

The user decides what their AI apps may do, and in a team's library its admins have a say. If saving is off, do not try
again, and bring it up only if they asked you to save: the tool's answer says who can allow it, and where. The same goes for
organizing and the Trash. Do not look for a way around it, such as another library.

Move something to the Trash only when the user asks for it. They can put it back for 30 days.
