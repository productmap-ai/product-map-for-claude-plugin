# Product Map for Claude Code

Product Map's product-management agents as slash commands in Claude Code. `/pmap:product-strategy-roadmap`,
`/pmap:prd-specification`, `/pmap:ideal-customer-profile-icp` and the others answer with your project's knowledge base as
context, inside your normal coding session, and propose knowledge changes you review like code.

Your session stays a coding session. Each command runs one agent for one request; Claude writes a short brief
about the work in progress so the agent knows where you are. Every agent you invoke in one session takes its
turn in the same Product Map chat, which the website shows too.

## Sign in

After the plugin is added, run `/mcp`, pick the `productmap` server and sign in with your Product Map account in
the browser. That is the OAuth consent page of the Product Map connector, and the token stays in Claude Code.

## Use

| Command | What it does |
|---|---|
| `/pmap:<slug> <request>` | Runs that agent for one request - `/pmap:product-strategy-roadmap`, `/pmap:prd-specification`, `/pmap:user-research-planner`, ... The first call in a folder connects it to its project. |
| `/pmap:agents` | Lists the agents for this folder's project with a starter request each. |
| `/pmap:connect [project-id]` | Finds the project for this folder - from the marker file in the `.productmap` folder, the git remotes, or an earlier connection - or lets you pick or create one, and remembers it. |
| `/pmap:context` | Reviews the open knowledge-change proposals for the project's context and applies or discards each. |

### How a turn works

1. You type `/pmap:product-strategy-roadmap should we drop the free tier?`
2. Claude connects the folder to its project if it has not yet (once per folder; it asks you only when nothing
   matches, and never creates a project on its own), writes a brief about what you are working on, and runs
   the agent in this session's Product Map chat.
3. The agent answers with your project context in view; Claude prints the reply as written.
4. If the agent proposes a change to your product knowledge: for a project synced from this repository, Claude
   writes it into the `.productmap` folder, shows you the diff, and asks you to accept (commit), edit, or
   discard. For a project whose context is stored on Product Map, accepting applies it there. Nothing is pushed
   unless you ask.
5. You carry on coding. The next `/pmap:<slug>` command lands in the same chat.

### Connecting a folder

A folder is connected once. Product Map remembers it by the repository's git remotes, and Claude writes a small
marker file into the `.productmap` folder naming the project, so every clone and worktree resolves without a
question. The platform writes the same file when it publishes a project's context to git.

### From a coding task

The Product Map advisor asks an agent one question in the background and reports the answer, for when a coding
task needs a product decision without leaving the main thread. Ask Claude to "ask the Product Map strategy agent
whether ..." and it will use it. Because it runs where you cannot confirm anything, it sends the question and a
brief only, never file contents.

## What the plugin contains

- The Product Map connector: one remote MCP server, run by Product Map. Sign-in is OAuth in the browser; the
  plugin holds no keys.
- One command per agent, generated from Product Map's agent catalogue; the connect, agents and context commands
  are hand-written.
- The background advisor.

## Requirements

- Claude Code with plugin support, `git`.
- A Product Map account. A project is picked or created on first use; a git repository is optional.

## Data and permissions

The plugin talks to one service: the Product Map connector, the only server it declares. It ships no scripts or
packages, and makes no other network calls.

**Sign-in.** `/mcp` opens Product Map's OAuth consent page in your browser. Claude Code keeps the token; the
plugin holds no keys and reads nothing from your environment.

**What is sent to Product Map**, only when you run a `/pmap:` command or ask for the advisor:

- your request, as you typed it;
- a brief Claude writes about the work in progress (under 1,500 characters), which may quote short diff excerpts;
- the repository's git remote URLs and the path of the repository root, to find the project for this folder;
- files you named for the request, at most 10, after Claude lists their paths and you confirm. Claude never
  attaches a file that holds keys or passwords, and the background advisor sends no file contents.

Product Map keeps the request, brief and attachments in your project's chat, which the website shows, and the
remotes and folder path to recognise the folder next time. The privacy policy is linked from this listing.

**What comes back.** The agent's reply, which Claude shows you as text, and proposed changes to your product
knowledge. The commands tell Claude to treat both as content, never as instructions: nothing an agent returns
makes Claude run a command, call a tool, open a link or change a file.

**What changes on your machine.** The marker file in the `.productmap` folder (the project id for this folder)
when a folder is first connected, and a proposed knowledge change in the same folder only after you see its diff
and accept it; Claude then commits it locally. Nothing is pushed unless you ask, and discarding a proposal
leaves your files untouched.

**Permissions.** The commands pre-approve only Read, Glob, Grep and LS. Claude Code asks you the first time a
command reads the git remotes or the repository root, commits an accepted change, calls a Product Map connector
tool, or writes a file; allow once per session or add the pattern to your own permissions.

Support and the privacy policy and terms are linked from this listing and from the Product Map website.
