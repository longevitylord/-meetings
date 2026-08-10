# Meetings

A repo-as-agent setup for turning call transcripts into finished work: proposals, client progress notes, and team action lists.

## How to use

1. Fill in the "About me" section at the top of `CLAUDE.md` (name, business, offer/price, clients, voice).
2. Open this repo in Claude Code (or Claude Code on the web) and paste a transcript, or ask Claude to grab your last call if you have a meeting tool connected.
3. Claude follows the instructions in `CLAUDE.md` to detect the call type and produce the right output.

## Folder layout

- `clients/` - one file per client (`<name>.md`), updated after every client call. This is the agent's memory of each client across calls.
- `prospects/` - generated proposals from prospect calls (`<name>-<date>.md`).
- `team/` - action lists from internal team meetings (`<meeting-name>-<date>.md`).

These folders start empty and fill in as you process calls.
