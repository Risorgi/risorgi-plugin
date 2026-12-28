# Risorgi

**One memory for all your AI apps.**

[Risorgi](https://www.risorgi.com) keeps what matters to you: notes, saved pages, quotes, pictures, PDFs, and what your AI
apps save for you. This plugin lets the assistant you are using look there before it answers, and save what will still
matter later. What you tell one app, the others know.

It has no code of its own: Risorgi's connection, and three short instructions that teach an assistant to use it well.

| Instruction | What the assistant does with it |
| --- | --- |
| `look-in-risorgi` | Looks in your Risorgi before answering what depends on you: your projects, preferences, people and past decisions. |
| `save-to-risorgi` | Saves by itself decisions, preferences, facts and links that will still matter, one clear note for each, without repeating what is there. |
| `fill-risorgi` | When you ask for it, brings what the assistant already knows about you to Risorgi. |

## Set it up

You need a Risorgi account, which is free: [risorgi.com](https://www.risorgi.com/app?new).

**ChatGPT and Claude.** Risorgi is in their own directories:
[ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0f2ddca29c8191b17809a87571ffc2),
[Claude](https://claude.ai/directory/connectors/risorgi).

**Perplexity.** Open Plugins, choose Add custom › Import plugin from GitHub, and paste
`https://github.com/Risorgi/risorgi-plugin`. Then press the Risorgi card and sign in.

**Claude Code**

```bash
claude plugin marketplace add Risorgi/risorgi-plugin
claude plugin install risorgi@risorgi
```

Then open Claude Code, type `/mcp`, choose risorgi and sign in.

**Codex**

```bash
codex plugin marketplace add Risorgi/risorgi-plugin
codex plugin add risorgi@risorgi
codex mcp login risorgi
```

**Google Antigravity**

```bash
agy plugin install https://github.com/Risorgi/risorgi-plugin
```

**Hermes**

```bash
hermes plugins install Risorgi/risorgi-plugin --no-enable
hermes plugins enable risorgi
hermes mcp login risorgi
```

Hermes asks before it uses one of Risorgi's tools. Choose Always for the ones you want without a question.

**Gemini, Grok, Muse, Cursor, opencode, or any other app** that takes a remote MCP server: give it
`https://www.risorgi.com/mcp` and sign in when it asks. How each app does it is in
[Risorgi's docs](https://www.risorgi.com/docs#connect).

## Try it

- "What do I already know about this project? Look in Risorgi first."
- "Save the decisions from this conversation to Risorgi."
- "Bring what you know about me to Risorgi."

## What it may do

You sign in on Risorgi's own page. The assistant never sees your password.

- **Always:** search and read your library, and those of your teams that this app may use.
- **While its switch is on:** save by itself what will matter later, which can include personal things, and tell you; organize
  (which includes editing a note); and move things to the Trash, where you can put them back for 30 days. The three switches
  are yours, in Risorgi under Integrations › AI permissions, and in a team's library its admins have a say. The page where you
  press Allow shows which are on; for a new account, all three are.
- **In a team:** everyone in it reads its library, so the assistant is told to keep what is about you alone in your own.
- **Never:** delete an item for good, or change your account, your plan or your sign-in.

When an assistant rewrites a note, Risorgi keeps the words it replaced for 30 days, and you can put them back.

You can disconnect any app in Risorgi, under Integrations, at any time.

## What it sends, and where

The plugin talks to one place, `https://www.risorgi.com/mcp`, over HTTPS, and only when the assistant uses one of
Risorgi's tools:

- the words it searches for, and the ids of what it reads;
- what it saves or changes: the text of the note, the address of the page, its tags.

Nothing else of your conversation goes to Risorgi. Nothing runs on your computer: no scripts, no hooks, no background
process, and no telemetry in the plugin. What Risorgi answers goes to the assistant you asked, under that app's own terms.
What Risorgi keeps, and for how long, is in its [Privacy Policy](https://www.risorgi.com/privacy).

## For developers

Every tool, what it takes and what it answers, is in the [reference](https://www.risorgi.com/docs/ai-apps).

The package follows the open [Agent Plugins](https://agent-plugins.org) format (`plugin.json`, `mcp.json`, `skills/`). The
folders that begin with a dot hold the same facts in the form some apps want them.

## Help

Questions, or something not working: [hey@risorgi.com](mailto:hey@risorgi.com). Something about security: the same address,
with "Security" in the subject.

## License

[MIT](LICENSE). It covers this plugin. Risorgi itself is a service with its own [Terms](https://www.risorgi.com/terms), and
its name and logo, the pictures in `assets/` included, are not part of the licence.
