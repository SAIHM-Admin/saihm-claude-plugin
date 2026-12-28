# SAIHM

Long-term memory for Claude Code that belongs to you.

SAIHM lets Claude save what matters while you work, recall it in later sessions, share one
memory with another person's agent, take the share back, or erase a memory. Your memories
also come with you to other AI assistants and models that use SAIHM.

SAIHM encrypts each memory on your computer before sending it, so neither SAIHM nor the
storage behind it can read your memories. For fast recall, SAIHM also keeps a copy of
your memories on your computer, encrypted under your key. Only your user account can
read it, and you can go without one (see
[What this plugin runs, sends and keeps](#what-this-plugin-runs-sends-and-keeps)).

This plugin adds the SAIHM MCP server,
[`@saihm/mcp-server-pro`](https://www.npmjs.com/package/@saihm/mcp-server-pro) version
0.18.0, which runs on your computer. Its files come with the plugin, so the first start
downloads nothing. It sets up the free tier, and it switches on its own when you upgrade by
card, as described under Plans below.

## Where it works

- **Claude Code**, in the terminal, the IDE extensions and the desktop app's Code tab. The
  plugin is tested in the terminal.
- **Cowork** loads a plugin's local server for tasks that run on your computer, according
  to Anthropic's documentation. SAIHM hasn't been tested there, so join in Claude Code
  first.
- **claude.ai chat** doesn't start a plugin's local servers, so this plugin doesn't run in
  chat. The Claude desktop app's chat can run SAIHM through its own settings, as the
  [guide](https://github.com/SAIHM-Admin/saihm-mcp-server-pro#claude-desktop-anthropic)
  explains.

You need [Node.js](https://nodejs.org) 24.13.1 or later.

## Install

**Already using SAIHM in Claude Code?** Switch to the plugin only if all three hold:

- you're on the free tier, or on a plan you paid for by card;
- your key is in `~/.saihm/free-identity.key`, which is where a GitHub join puts it;
- your current entry sets no `SAIHM_` setting except `SAIHM_ENDPOINT_URL`, or beside it only
  `SAIHM_AUTO_SAVE` and `SAIHM_ERASE_CONFIRM`, and `~/.saihm/join-settings.json` says the same
  (see *What a join sets* below).

Then remove the old entry with `claude mcp remove saihm` before you install the plugin, so
that only one SAIHM server runs. Otherwise, or if you're not sure, keep your current setup
instead of the plugin, and if you already installed the plugin, uninstall it
(`claude plugin uninstall saihm`) and restart Claude Code.

1. In Claude Code, add this repository as a plugin marketplace:

   ```
   /plugin marketplace add SAIHM-Admin/saihm-claude-plugin
   ```

2. Install the plugin:

   ```
   /plugin install saihm@saihm
   ```

   If Claude Code asks where to install it, choose user scope. The plugin is then installed
   for your user account and stays out of any project's shared settings.

3. Restart Claude Code.

You can also run steps 1 and 2 from a terminal with
`claude plugin marketplace add SAIHM-Admin/saihm-claude-plugin` and
`claude plugin install saihm@saihm`.

## Get started

To start a new SAIHM identity, say **"Join SAIHM"** or **"Add SAIHM"** in Claude Code, on
your own computer that only you use and that keeps its home folder between sessions. If
you already have one, tell Claude so instead, and see below. No GitHub account? Skip the
join and start at saihm.net/free, as described below. The free join needs no card:

1. If Claude asks whether you already have a SAIHM identity, answer no. If it asks about
   this computer's home folder, answer yes only on your own computer that only you use
   and that keeps its home folder between sessions.
   Otherwise answer no, and join on your own computer instead.
2. SAIHM creates your key on this computer, and Claude shows you a link and a short code.
3. Open the link, sign in to GitHub, enter the code and approve. The join finishes by
   itself.

Then say **"Recall my SAIHM memories."**

**What a join sets.** When the join creates your key, Claude saves by itself from then on,
without asking first: what you decide or correct, a fact that a later session will need, notes
or a document you will ask about again, and where you stopped when work goes on later. Claude
is told to say so in one line each time, and never to save a password, a key or another
secret. An instruction is no guarantee, so have a look at that line. Each save counts toward
your plan's allowance.

And before SAIHM erases a memory, it asks you: Claude Code shows the question, and the memory
goes when you type ERASE. Where nobody can answer, as in `claude -p`, nothing is erased. A
Claude Code from before 2.1.76 can't show such questions: there, SAIHM erases when Claude asks
it to.

Both settings are in `~/.saihm/join-settings.json`, which is yours to edit. `SAIHM_AUTO_SAVE`
takes `1`, `ask` (Claude offers to save, and you say yes) or `0` (off), and
`SAIHM_ERASE_CONFIRM` takes `1` or `0`. Restart Claude Code after a change. Was your key made
before SAIHM 0.18.0, on a web page or on another computer? Then the file may not be there:
Claude saves when you ask it to, and SAIHM erases when Claude asks it to, without a question.
To have both settings, save these lines under that name:

```json
{
  "kind": "saihm-join-settings",
  "SAIHM_AUTO_SAVE": "1",
  "SAIHM_ERASE_CONFIRM": "1"
}
```

**Already have a SAIHM identity?** Don't join. If you're on the free tier or on a plan you
paid for by card, and your key is in `~/.saihm/free-identity.key` on another computer
(from a GitHub join, saihm.net/free or saihm.net/microsoft), and this is your own computer
that only you use and that keeps its home folder between sessions, first check this
computer: if
`~/.saihm/free-identity.key` is already there, for example from an accidental join, keep a
copy of it. Then copy the other computer's
`~/.saihm/free-identity.key` to the same place on this computer yourself, and the
`join-settings.json` beside it, if there is one.
Don't paste it into a chat, where Claude would see it. Make the copied file readable only
by you (on macOS and Linux, `chmod 600 ~/.saihm/free-identity.key`). Then restart Claude
Code and say **"Recall my SAIHM memories."** Claude may suggest `export-identity` instead.
With this plugin, copying the key file is the simpler route.

**No GitHub account, or signed up at [saihm.net/free](https://saihm.net/free) or
[saihm.net/microsoft](https://saihm.net/microsoft)?** Sign up at saihm.net/free if you
haven't yet, or at saihm.net/microsoft if you're coming from Microsoft Marketplace: sign
in with your Microsoft account on the computer where Claude Code runs, and create your
free key there. You get your key file and the steps to put it in `~/.saihm`, where this
plugin reads it. Follow them on your own computer that only you use and that keeps its
home folder between sessions, then add SAIHM to Claude Code once, with this plugin or with
the page's configuration, since both add the same server. If `~/.saihm` already holds a
key and the page has you keep the new one in another folder, use the page's configuration
instead of this plugin, because this plugin uses the key in `~/.saihm`. If you use the
page's configuration and already installed the plugin, uninstall the plugin first
(`claude plugin uninstall saihm`), so that only one SAIHM server runs. To add the page's
configuration, pass only the object under `"saihm"` to
`claude mcp add-json --scope user saihm`. Then restart Claude Code and say
**"Recall my SAIHM memories."** Your key is already active, so skip *"Join SAIHM"* and
*"Add SAIHM"*.

**Keep a copy of your key file somewhere safe**, and treat it like a password. SAIHM can't
make you another one, and anyone who has the file can read, change and erase your memories.

**To update the plugin,** run `claude plugin marketplace update saihm` and
`claude plugin update saihm@saihm` in a terminal, then restart Claude Code.

## Things to say

You talk to Claude in plain language, and it picks the tools. Claude Code also keeps notes
of its own, so name SAIHM when you want your SAIHM memory. Some starters for a team:

> Liberally use SAIHM to maximize token economy. Recall by topic instead of re-reading files, and save each decision as we make it.

> Recall only my SAIHM memories about the billing service, then give me its open decisions and next steps in five bullets before we write any code.

> Remember in SAIHM as a decision record: webhook retries use idempotency keys, decided 2026-10-20 by Dana; revisit if duplicate charges exceed 0.1%.

> Set a SAIHM invariant: ask me twice before any SAIHM erase, and never store passwords, keys or customer personal data in SAIHM.

> Before we finish, save a SAIHM memory of what we changed, why, and what is still open, so any agent with my key can pick it up tomorrow.

> Share my SAIHM memory about the release runbook with the agent in ./identities/qa-agent.json, read-only, until Friday 17:00 UTC.

> A customer asked us to delete their data. Find every SAIHM memory that mentions Acme Corp, show me each one, and erase them one at a time after I confirm.

> In this CI job, recall the team's SAIHM memory "release rules" and fail the job if the changelog breaks any of them.

Sharing with a colleague needs a little setup, shown in the guide under
[Share with a colleague](https://github.com/SAIHM-Admin/saihm-mcp-server-pro#share-with-a-colleague).
A CI job needs an identity in its settings, set the way the guide's
[Hosted agent environments](https://github.com/SAIHM-Admin/saihm-mcp-server-pro#hosted-agent-environments)
section shows.

More prompts are in the [SAIHM manual](https://saihm.net/manual).

## Tools

| Tool | What it does |
|---|---|
| `saihm_remember` | Encrypts on your machine, then stores it |
| `saihm_recall` | Fetches and decrypts on your machine |
| `saihm_forget` | **Permanently erases** one memory, or up to 20 at once. No undo |
| `saihm_status` | Your identity, plan and memory counts |
| `saihm_share` | Grants one memory to one agent, optionally with an expiry |
| `saihm_revoke_share` | Withdraws that grant |
| `saihm_join` | Starts the free join described above |
| `saihm_governance_propose`, `saihm_governance_vote` | Present, but answer "governance unavailable" for now |

Each tool carries labels for hosts that ask before destructive actions, and
`saihm_forget` is the one marked destructive.

**What erasing reaches.** `saihm_forget` makes the memory permanently unreadable in SAIHM
and removes it from this computer's local copy. Another computer that uses your key drops
it at its next successful list or search. Erasing can't reach a conversation that already contains
the memory, including Claude Code's saved session history, and Claude in such a
conversation can save its text again as a new memory. Nor can erasing reach what someone you
shared it with has already read, or anything Claude Code wrote about it in its own notes. A
backup of your computer keeps the local copy as it was when the backup was made.

## What this plugin runs, sends and keeps

- It runs the copy of `@saihm/mcp-server-pro` 0.18.0 in its folder `vendor`: the files that
  run, from that package and from the packages it needs, unchanged, as npm delivers them.
  `vendor/MANIFEST.json` lists each file with its checksum. Nothing is downloaded when it
  starts.
- The server connects only to `https://saihm.net`. It sends each memory there encrypted
  when Claude saves it, and fetches memories from there when Claude recalls them. It also
  carries the requests that share and erase memories, and the steps of a join. It signs in
  there with your key's public part and a signature, never the key itself, and the answer
  is how it finds a plan you paid for.
- A join asks you to sign in to GitHub in your own browser.
- The server asks Claude to start each session with a list of your memories, which reads
  none of them and uses none of your plan's allowance, and then to read what the task
  needs. The list shows the first line of each memory that this computer's copy holds,
  and an id for the others. What Claude lists and reads becomes part of the
  conversation. If you have saved a profile (a memory that starts with `SAIHM-PROFILE`
  and names you or your project), the server also asks Claude, when the list or a search
  shows it, to read it, to apply it and to say so in one line, and tells Claude that a
  profile sets preferences only, and that sharing, erasing, installing, editing a
  settings or instruction file, skipping a confirmation and writing a profile still need
  your yes in the session.
- On your computer, the server keeps your key and its own state in `~/.saihm`, including a
  short-lived sign-in and, once it finds a paid plan, that plan's name. Neither holds your
  key. It also keeps a copy of your memories there, so that later recalls fetch only what
  is new or has changed, on this computer or another. The copy is encrypted under your key
  once every AI client that uses this key runs SAIHM 0.16.0 or later. It holds every
  memory you save or read on this computer and, as you search, all of your memories. Only
  your user account can read it, and `forget` removes a memory from it too. This plugin
  keeps the copy on your own computer. If an earlier version left an unencrypted copy for
  this key, SAIHM removes it.
- Without the copy, each session fetches all of your memories again, as it searches.
  That is slower and, on a plan that limits recalls, such as the free tier, uses up its
  allowance faster. If you'd rather not keep one, quit every Claude Code window and any
  other app that runs SAIHM with this key, uninstall the plugin
  (`claude plugin uninstall saihm`, or from the Installed tab in `/plugin`, then quit that
  window too) and delete the `recall.` files in `~/.saihm`. Then set up SAIHM with the
  guide's
  [client steps](https://github.com/SAIHM-Admin/saihm-mcp-server-pro#add-saihm-to-your-ai-client),
  and turn the copy off in each client that uses this key, following
  [How it works](https://github.com/SAIHM-Admin/saihm-mcp-server-pro#how-it-works) in the
  same guide.
- The plugin sets `SAIHM_ENDPOINT_URL`. The server also reads other `SAIHM_` settings, and
  standard variables such as proxy settings and the ones that mark a CI job, from the
  environment Claude Code starts in.
- Apart from those settings, it sees only what Claude passes to its tools, and it reads
  only its own files and the identity record file you name when you share. It doesn't
  read Claude's own memory, your chat history or your other files.

## Plans

Start free. The free tier is a one-time allowance, with no card and nothing to cancel.
Paid plans are monthly, and prices are on the
[pricing page](https://saihm.net/pricing).

This plugin sets up the free tier.
[Upgrading by card](https://github.com/SAIHM-Admin/saihm-mcp-server-pro#what-it-costs)
keeps the same key and every memory, and the plugin needs no setting for it: after you
pay, it finds your plan and switches to it on its own, within the hour. It follows a later
change of plan the same way. That needs plugin version 1.0.3 or later: if you installed an
earlier version, update the plugin and restart Claude Code first. To switch at once on the
computer where you ran the guide's upgrade command, restart Claude Code, then say
**"Show my SAIHM status."** It shows your plan. To change or cancel a plan, email
ops@saihm.net with [billing] at the start of the subject.

A plan you pay for on the [join page](https://saihm.net/join) is a new identity with its
own key. For a plan paid in stablecoin, email ops@saihm.net to connect it. For any other
plan from the join page, uninstall the plugin (`claude plugin uninstall saihm`), then set
up SAIHM with the client steps in the
[guide](https://github.com/SAIHM-Admin/saihm-mcp-server-pro#add-saihm-to-your-ai-client),
using the configuration the page gives you where it gives one. That configuration holds
your key: don't paste it into a chat, where Claude would see it.

## Remove the plugin

To delete your memories from SAIHM too, ask Claude to erase your SAIHM memories while the
plugin is still installed. Listing your memories is free on every plan, so Claude can find
them to erase.

Then quit every Claude Code window and any other app that runs SAIHM with this key. Run
`claude plugin uninstall saihm`, or uninstall it from the Installed tab in `/plugin` and
then quit that window too.
Also run `claude plugin marketplace remove saihm` if you added this marketplace and no
longer want it. Your key and the local copy stay in `~/.saihm`. Keep the key if you may
come back, because it's the only way to read your memories. To remove the local copy,
delete the `recall.` files in that folder.

## Help

- **The tools don't appear:** first check that you have Node.js 24.13.1 or later
  (`node --version`). Then open `/mcp` in Claude Code and reconnect the
  `plugin:saihm:saihm` server.
- **Guide and reference:**
  [github.com/SAIHM-Admin/saihm-mcp-server-pro](https://github.com/SAIHM-Admin/saihm-mcp-server-pro)
- **Support:** [saihm.net/contact](https://saihm.net/contact)
- **WhatsApp:** message `@saihm.inc` with quick questions, or join the
  [SAIHM community group](https://chat.whatsapp.com/LYYL1MgKe3IE2hcR8qfErf). SAIHM
  personnel never ask for your key file; never send it to anyone.
- **Security reports:** security@saihm.net
- **Privacy:** [saihm.net/terms#privacy](https://saihm.net/terms#privacy)

## License

Apache-2.0 © SAIHM, Inc. See
[LICENSE](https://github.com/SAIHM-Admin/saihm-claude-plugin/blob/main/LICENSE). The other
packages in `vendor` keep their own licenses, each beside its files.
