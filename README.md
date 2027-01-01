# Risorgi

**One memory for all your AI apps.**

[Risorgi](https://www.risorgi.com) keeps what matters to you: notes, saved pages, quotes, pictures, PDFs, and what your AI
apps save for you. With this plugin, Claude looks there when an answer depends on you, and saves what will still matter
later. What you tell Claude, your other AI apps know too.

## Set it up

1. Add the plugin.
2. On its page, under Connectors, connect Risorgi and sign in. In Claude Code, type `/mcp` and choose Risorgi.

You need a Risorgi account, which is free: [risorgi.com](https://www.risorgi.com/app?new).

## Try it

- "What did I decide about the website's prices? Look in Risorgi first."
- "Save the decisions from this conversation to Risorgi, one note for each."
- "Find the article on sleep I saved last month, and tell me what it says about naps."

## What is in it

| Part | What it does |
| --- | --- |
| Risorgi's connection | Lets Claude search, read, save and organize your library, with ten tools. |
| `look-in-risorgi` | Tells Claude when to look there: when you ask about your projects, your people, what you saved or what you decided. |
| `save-to-risorgi` | Tells Claude what is worth saving and how to write it: decisions, lasting preferences, facts and links, one clear note for each, without repeating what is there. |

## What it may do

You sign in on Risorgi's own page. Claude never sees your password.

- **Always:** search and read your library, and those of your teams that Claude may use.
- **While its switch is on:** save by itself what will matter later, which can include personal things, and tell you;
  organize (which includes editing a note); and move things to the Trash, where you can put them back for 30 days. The
  three switches are yours, in Risorgi under Integrations › AI permissions, and in a team's library its admins have a say.
  The page where you press Allow shows which are on; for a new account, all three are.
- **In a team:** everyone in it reads its library, so Claude is told to keep what is about you alone in your own.
- **Never:** delete an item for good, or change your account, your plan or your sign-in.

When Claude rewrites a note, Risorgi keeps the words it replaced for 30 days, and you can put them back.

You can disconnect Claude in Risorgi, under Integrations, at any time.

## What it sends, and where

The plugin talks to one place, `https://www.risorgi.com/mcp`, over HTTPS, and only when Claude uses one of Risorgi's tools:

- the words it searches for, and the ids of what it reads;
- what it saves or changes: the text of the note, the address of the page, its tags.

Nothing else of your conversation goes to Risorgi. By itself, Claude saves only what comes up in the conversation you are
in: nothing from its own memory, from your past chats or from files you shared goes to Risorgi unless you ask for it.

Nothing runs on your computer: no scripts, no hooks, no background process, and no telemetry in the plugin. What Risorgi
keeps, and for how long, is in its [Privacy Policy](https://www.risorgi.com/privacy).

## Help

How it works, and every tool: [risorgi.com/docs/ai-apps](https://www.risorgi.com/docs/ai-apps). Questions, or something not
working: [hey@risorgi.com](mailto:hey@risorgi.com). Something about security: the same address, with "Security" in the
subject.

## License

[MIT](LICENSE). It covers this plugin. Risorgi itself is a service with its own [Terms](https://www.risorgi.com/terms), and
its name and logo are not part of the licence.
