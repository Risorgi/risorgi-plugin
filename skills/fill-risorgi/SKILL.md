---
name: fill-risorgi
description: >-
  Bring what this assistant already knows about the user into their Risorgi, from its own memory and past conversations.
  Use only when the user asks to fill, move, copy or bring their memory or context to Risorgi.
license: MIT
---

# Bring what you know to Risorgi

The user wants the memory you have of them to work in all their AI apps.

1. Collect what you really have: what you remember of the user, and past conversations if you can read them. If you have
   neither, say so and stop. Do not guess, and do not add what you only infer about them.
2. Keep what will still matter in a year: how they like to work, their projects, their people, decisions and the reasons
   for them. Leave out what was temporary. Never include passwords, keys, payment details or identity numbers.
3. `search` for each subject and skip what is there already.
4. Show the names of what you mean to save, in short groups, say what you leave out, and ask. Asking for this is not yet a
   yes to the list: save without showing it only if the user said to go ahead without checking.
5. Save one note for each thing with `add_item`, in the user's own library (`library: "personal"`) unless they name another,
   since it is about them. Its name goes on the first line, then an empty line, then one to four sentences that make sense by
   themselves, with real dates. Give each one to three tags.
6. End with how many you saved, and what you left out and why, in two or three lines.

If a tool answers that saving is not allowed, tell the user what the answer says, who can allow it and where, and wait for
them. Do not save it to another library instead.
