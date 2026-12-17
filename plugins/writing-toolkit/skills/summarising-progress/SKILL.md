---
name: summarising-progress
description: "Use when the user asks where a project, roadmap or long run stands so they can understand it at a glance - \"give me a summary\", \"where are we\", \"what's done and what's not\", \"progress on the roadmap\", \"help me understand what we're building\", \"catch me up\" - especially when they come back after autonomous or multi-session work. Not for release notes, changelogs or reports written for other people."
---

# Summarising progress at a glance

## Overview

The reader wants to understand, in one screen, what is being built, why, how far it has got, and what needs them. Anything that does not help them decide or understand stays out, however true it is.

The shape below is the default that has worked. Adapt it to the work: drop a part that has nothing to say, merge parts, or use a better picture when the work has a different form (a bug hunt, a single task, research). The two rules that always hold are the live state and the one-screen length.

## The default reply, in this order

1. **Headline:** one or two sentences: where it stands, in plain words.
2. **Needs you:** only when something waits on the reader. Each item is a numbered question, with its options and your recommendation first. Put it here, before the charts, when it blocks work; otherwise put it last.
3. **What and why:** one or two lines on what is being built and the problem it solves. Then one picture: either a list of features, each mapped to the question it answers for its user ("feature -> question"), or a small box diagram of the parts and who uses them. Never mix data flow and build order in one diagram.
4. **Progress:** one chart in a code block, with at most eight rows. First find the level above the current work: the list of phases or items in the design, roadmap or plan the current work belongs to. Chart that list, done rows included, and put the tasks of the current phase in the indented lines below its row, even when the reader asked about that phase alone. Work with no level above it (one bug, one task) charts its own steps. Each row gets a bar and one status word: done, pushed, in progress, waiting, or shut. A row that is not done says why in a few words. Below the active row, at most four indented lines may list what is left in it. "Pushed" applies only to work that git shows on the remote.
5. **Fit:** two to four bullets on whether the work follows the repository's rules and the roadmap's goal. Each bullet is a checked fact, with the check that shows it ("all 70 models give identical results", "the engine tests pass with the product removed").
6. **Serves which user:** include this only if the repository names its users and their workflows (Naga Studio: `docs/USERS.md`, "walks"). Read that whole file. Give one line per feature: user -> the step of their walk it serves, named as the file names it. A feature that serves no named user is flagged, not hidden.
7. **Done / next:** at most three bullets each, written as outcomes ("the engine writes the animated file"), not activities. What is still open is already in the progress chart.

## Rules for every part

- **Length:** at most 40 lines in all, code blocks included. When it runs over, shorten "done / next" first and the fit bullets second.
- **Labels:** commit hashes, task numbers, review codes (I1, M3) and decision or bug IDs appear only where the reader acts on them. Everywhere else, say what the thing is.
- **Live state:** take the state from a fresh check (git log, running agents, the last test output), not from memory or an old log. Anything not yet verified is written "running" or "not checked yet", never "done".
- **Charts:** plain text in a code block (block bars `██░░`, box lines), so a terminal shows them.
- **Leave out:** incidents, housekeeping and process notes, unless one changes a decision.

## Common mistakes

| Mistake | Fix |
|---|---|
| A progress chart per task | One row per roadmap phase; the active one gets up to four indented lines |
| A 50-line reply | Count the lines; cut "done / next", then the fit bullets |
| "What and why" last, or missing | It comes right after the headline, with its picture |
| Decisions mixed with FYI items | Questions only, with options and a recommendation |
| Fixes still running called "done" | Check the live state; write "running" |
| A list of IDs and internal names | Plain words; an ID only where the reader acts |
