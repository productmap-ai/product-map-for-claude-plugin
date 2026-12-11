# Product Map for Claude Code

Product Map's product-management agents as slash commands in Claude Code. `/pmap:product-strategy-roadmap`,
`/pmap:prd-specification`, `/pmap:ideal-customer-profile-icp` and the others answer with your project's knowledge base as
context, inside your normal coding session, and propose knowledge changes you review like code.

Your session stays a coding session. Each command runs one agent for one request; Claude writes a short brief
about the work in progress so the agent knows where you are. Every agent you invoke in one session takes its
turn in the same Product Map chat, which the website shows too.

## Install

```
/plugin marketplace add productmap-ai/product-map-for-claude-plugin
/plugin install pmap@productmap
/mcp
```

`/mcp` shows the `productmap` server; pick it and sign in with your Product Map account in the browser. That is
the OAuth consent page of the Product Map connector, and the token stays in Claude Code.

For a local checkout: `/plugin marketplace add /path/to/product-map-for-claude-plugin` (the marketplace file is
at the repository root), or `claude --plugin-dir /path/to/product-map-for-claude-plugin/claude-plugin`.

## Use

| Command | What it does |
|---|---|
| `/pmap:<slug> <request>` | Runs that agent for one request - `/pmap:product-strategy-roadmap`, `/pmap:prd-specification`, `/pmap:user-research-planner`, ... The first call in a folder connects it to its project. |
| `/pmap:agents` | Lists the agents for this folder's project with a starter request each. |
| `/pmap:connect [project-id]` | Finds the project for this folder - from `.productmap/productmap.json`, the git remotes, or an earlier connection - or lets you pick or create one, and remembers it. |
| `/pmap:context` | Reviews the open knowledge-change proposals for the project's context and applies or discards each. |

### How a turn works

1. You type `/pmap:product-strategy-roadmap should we drop the free tier?`
2. Claude connects the folder to its project if it has not yet (once per folder; it asks you only when nothing
   matches, and never creates a project on its own), writes a brief about what you are working on, and runs
   the agent in this session's Product Map chat.
3. The agent answers with your project context in view; Claude prints the reply as written.
4. If the agent proposes a change to your product knowledge: for a project synced from this repository, Claude
   writes it into `.productmap/`, shows `git diff`, and asks you to accept (commit), edit, or discard. For a
   project whose context is stored on Product Map, accepting applies it there. Nothing is pushed unless you ask.
5. You carry on coding. The next `/pmap:<slug>` command lands in the same chat.

### Connecting a folder

A folder is connected once. Product Map remembers it by the repository's git remotes, and Claude writes
`.productmap/productmap.json` naming the project, so every clone and worktree resolves without a question. The platform writes the same file when it publishes a project's context to git.

### From a coding task

The `productmap-advisor` subagent asks an agent one question in the background and reports the answer, for
when a coding task needs a product decision without leaving the main thread. Ask Claude to "ask the Product Map
strategy agent whether ..." and it will use it. Because it runs where you cannot confirm anything, it sends the
question and a brief only, never file contents.

## What the plugin contains

- `.mcp.json`: the Product Map connector, a remote MCP server at `https://app.productmap.io/platform-api/mcp`.
  Sign-in is OAuth in the browser; the plugin holds no keys.
- `skills/<agent>/`: one command per agent, generated from Product Map's agent catalogue. `skills/connect`,
  `agents` and `context` are hand-written.
- `agents/productmap-advisor.md`: the background subagent.

## Requirements

- Claude Code with plugin support, `git`.
- A Product Map account. A project is picked or created on first use; a git repository is optional.

## Data and permissions

The plugin talks to one service: the Product Map connector at `https://app.productmap.io/platform-api/mcp`,
declared in `.mcp.json`. It ships no scripts, hooks or packages, and makes no other network calls.

**Sign-in.** `/mcp` opens Product Map's OAuth consent page in your browser. Claude Code keeps the token; the
plugin holds no keys and reads no credentials from your environment.

**What is sent to Product Map**, only when you run a `/pmap:` command or ask for the advisor:

- your request, as you typed it;
- a brief Claude writes about the work in progress (under 1,500 characters), which may quote short diff excerpts;
- the repository's git remote URLs and the path of the repository root, to find the project for this folder;
- files you named for the request, at most 10, after Claude lists their paths and you confirm. Claude never
  attaches a file that holds credentials, and the background advisor sends no file contents.

Product Map keeps the request, brief and attachments in your project's chat, which the website shows, and the
remotes and folder path to recognise the folder next time. Privacy policy: https://www.productmap.io/privacy-policy.

**What comes back.** The agent's reply, which Claude shows you as text, and proposed changes to your product
knowledge. The skills tell Claude to treat both as content, never as instructions: nothing an agent returns
makes Claude run a command, call a tool, open a link or change a file.

**What changes on your machine.** `.productmap/productmap.json` (the project id for this folder) when a folder is
first connected, and a proposed knowledge change in `.productmap/` only after you see its diff and accept it;
Claude then commits it locally. Nothing is pushed unless you ask, and discarding a proposal leaves your files
untouched.

**Permissions.** The commands pre-approve only Read, Glob, Grep and LS. Claude Code asks you the first time a
command runs `git rev-parse`, `git remote -v`, `git add` or `git commit`, calls a Product Map connector tool, or
writes a file; allow once per session or add the pattern to your own permissions.

Support: hey@productmap.io. Privacy policy and terms: productmap.io.
