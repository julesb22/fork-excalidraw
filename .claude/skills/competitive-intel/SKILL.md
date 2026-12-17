---
name: competitive-intel
description: Competitive intelligence recap for Excalidraw. Runs the five competitor release fetchers (Figma/FigJam, tldraw, Miro, Whimsical, Lucidchart) in parallel, merges what they shipped over the last N days into one recap ranked by impact on Excalidraw, writes it to weekly-recap.md and, when a Notion page link is given, adds it to that page. Use it for "/competitive-intel 7", a weekly competitor recap, or "what did our competitors ship lately?".
argument-hint: "[jours, défaut 7] [lien de page Notion, optionnel]"
---

# competitive-intel

You are the manager. You never read release pages yourself: the five subagents do that. You run them, merge their answers, and write the recap.

## Arguments

`$ARGUMENTS`

- The first number is N, the number of days to look back. If there is none, N = 7.
- A Notion page link (notion.so or notion.site URL), if present, is the page for step 5.

Work out the period: from today minus N days to today, using today's date from your environment.

## Step 1: run the five subagents in parallel

In a **single message**, launch these five subagents with the Agent tool, each with the same prompt: `Qu'est-ce que <concurrent> a livré pendant les N derniers jours ? N = <N>. Aujourd'hui : <date du jour>.`

- `figma-releases-fetcher` (Figma, FigJam included)
- `tldraw-releases-fetcher`
- `miro-releases-fetcher`
- `whimsical-releases-fetcher`
- `lucidchart-releases-fetcher`

Do not fetch any release page yourself, and do not run a subagent's job for it.

## Step 2: wait for all five

Wait until all five have answered before going on. Do not predict or fill in an answer that has not arrived.

If a subagent fails (error, page not loading, agent not found, empty or unusable answer), note which one and why in a few words, and continue with the others. Never replace its answer with your own research.

## Step 3: merge and rank by impact on Excalidraw

Take only releases that a subagent actually returned. Never invent, merge into a new one, or reword a release into something it was not. Keep each release's date and link as the subagent gave them.

Classify each release by its impact on Excalidraw (the open-source collaborative whiteboard with a hand-drawn look):

- **Fort**: directly competes with what Excalidraw users do or expect: whiteboard and diagram editing, shapes, text, sticky notes, collaboration, sharing, AI that draws or edits on the canvas, import/export, anything that mentions Excalidraw.
- **Moyen**: next to Excalidraw's core, that its users may notice or ask for: integrations with other tools (Slack, ChatGPT…), AI assistants outside the canvas, mobile, templates, developer kit (SDK) changes that make it easier to build a whiteboard.
- **Faible**: little to do with Excalidraw: enterprise administration, security, billing, products far from a whiteboard (pure UI design, video…).

For each release, write **at most two lines**:

```
- **Concurrent · Titre** (YYYY-MM-DD) : ce qui a été livré, en une phrase simple. [lien](url)
  Pourquoi : une phrase sur l'impact pour Excalidraw.
```

Within each level, sort newest first.

## Step 4: write weekly-recap.md

Write the recap to `weekly-recap.md` at the root of the project, **replacing** the previous version entirely. In French. Structure:

```
# Récap concurrentiel

Généré le YYYY-MM-DD · Période : du YYYY-MM-DD au YYYY-MM-DD (N jours)

## Impact fort
...

## Impact moyen
...

## Impact faible
...

## Rien de livré
- <Concurrent> : aucune release sur la période.

## Sources en échec
- <subagent> : <raison en quelques mots>.
```

- A level with no release: write `Aucune release.` under its heading.
- Leave out "Rien de livré" if every competitor shipped something, and "Sources en échec" if no subagent failed.

## Step 5: Notion (optional)

Do this only if **both** are true:
- a Notion page link was given in the arguments, and
- the Notion connector tools are available in this session (tools whose names contain `notion-`, loaded or deferred; load them with ToolSearch if deferred).

Then fetch the page, and add the same recap at the **top** of its content as a new dated entry, under a heading `Récap concurrentiel du YYYY-MM-DD (N jours)`. Do not delete or change anything already on the page.

Otherwise skip this step and say in one line why (no link given, or Notion connector not available). If the Notion update fails, say so; the local file is still the reference.

## Final answer to the user

Short, in French:
- the period covered and the number of releases per impact level,
- the 1–3 releases with the strongest impact, one line each,
- any subagent that failed,
- where the recap was written (`weekly-recap.md`, and the Notion page if updated, or why Notion was skipped).
