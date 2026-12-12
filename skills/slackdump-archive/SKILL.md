---
name: slackdump-archive
description: Authenticates Slackdump through the user's browser, lists visible conversations, lets the user select conversations, and creates one SQLite archive per selected conversation without downloading attachments.
metadata:
  audience: general
  workflow: archive
---

# Slackdump Archive

Use this skill when a user wants to log Slackdump into a workspace, see their
available conversations, select specific conversations, and create local
SQLite archives.

## Safety boundaries

- Authenticate only through Slackdump's interactive browser login. The user
  enters credentials and completes MFA in their own browser session.
- Never request, print, store, or put in a command a Slack password, browser
  cookie, session value, or token.
- Archive only conversation IDs or URLs the user explicitly selects.
- Do not download attachments. Archives may contain sensitive data; write them
  only to a user-approved local path.
- The Slackdump MCP is read-only. Use the Slackdump CLI to authenticate and
  create archives, then use the MCP only to read an existing archive.

## Prerequisite

Confirm Slackdump is installed:

```bash
slackdump version
```

If the command fails, stop and tell the user that Slackdump must be installed.

## 1. Authenticate a workspace

Ask for the Slack workspace URL or short name, then run:

```bash
slackdump workspace new "<workspace-url-or-name>"
```

Slackdump opens a browser. The user completes login and any MFA themselves.
Do not proceed until the command reports success. If the system browser cannot
start, retry only with the user's approval:

```bash
slackdump workspace new -bundled-browser "<workspace-url-or-name>"
```

## 2. List available conversations

Display all conversations visible to the authenticated user without writing a
listing file:

```bash
slackdump list channels -no-json
```

Present the returned IDs and names to the user. Ask them to select the channel
IDs or Slack conversation URLs to archive. The user must explicitly select
each conversation.

## 3. Create one database per selected channel

Ask for an approved parent output directory. For every selected channel, derive
a unique, filesystem-safe directory name from its ID and run one command:

```bash
slackdump archive -files=false -o "<parent-output-directory>/<channel-id>" "<channel-id-or-url>"
```

Run these commands separately, not as one multi-channel archive. Each successful
archive must produce:

```text
<parent-output-directory>/<channel-id>/slackdump.sqlite
```

Do not use `-legacy`: it produces chunk files instead of a SQLite database.

## 4. Verify and load an archive

After each archive completes, verify its database:

```bash
test -f "<parent-output-directory>/<channel-id>/slackdump.sqlite"
```

Use the Slackdump MCP `load_source` tool with the database path only after
verification. Treat every archive as read-only.

## Completion criteria

- Browser login completed without sharing credentials with the agent.
- The user saw the channel list and explicitly selected each archived channel.
- A separate `slackdump.sqlite` exists for each selected channel.
- Attachments were not downloaded.
