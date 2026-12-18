---
title: "crewAIInc/crewAI 1.15.53 released"
url: "https://github.com/crewAIInc/crewAI/releases/tag/1.15.53"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "crewAI"]
date: "2026-12-18T18:27:19Z"
metadata:
  repo: "crewAIInc/crewAI"
  version: "1.15.53"
---

# crewAIInc/crewAI 1.15.53 released

> Source: github-releases | Category: changelog | 2026-12-18T18:27:19Z

## crewAIInc/crewAI — 1.15.53

## What's Changed

### Features
- Add optional `openpyxl` support for CrewAI.
- Add optional `pdfplumber` support for CrewAI.
- Move `instructor` into the CrewAI `litellm` extra.
- Resume conversational checkpoints as conversations.

### Bug Fixes
- Fix loading of checkout CrewAI-core in project runner.
- Fix kickoff tools offering to the planner and scope step events.
- Clear signed-out eval messages and adjust report link lifetime hint.
- Reject non-finite values in flow JSON output.
- Replace pickle artifacts with JSON in training.
- Accept Shorts and live URLs in `YoutubeVideoLoader`.
- Preserve exception cause on SDK errors in Gemini.
- Use explicit embedding batch emptiness check in memory handling.
- Reject negative `max_files` in `DirectoryLoader`.
- Strip UTF-8 BOM in `TextFileLoader`.
- Preserve signed and decimal values in markdown list recovery for Bedrock.
- Validate YouTube host in `YoutubeChannelLoader`.
- Exclude hidden content in `WebPageLoader`.
- Preserve exception causes in `OpenAICompletion` and `AnthropicCompletion`.
- Ensure proper handling of UnicodeDecodeError in project ID functions.
- Treat non-UTF-8 token and cache files as unreadable.
- Send stop sequences on Chat Completions requests.

### Documentation
- Clarify per-call connections for MCPs.
- Correct concepts pages to match the code.
- Describe current behavior discrepancies in tool and SDK documentation.

## Contributors

@3nity-g, @Jyotiraditya21-bug, @Kelvin-Waititu, @Kiko0301, @MaiAditya, @RionHwang0, @Vidit-Ostwal, @abhishekacharya200, @alexmarchenko-crewai, @askhanatgithub, @corner123, @dhruvmakhija2006-tech, @hemv-857, @jimmyallinai, @jjhong011001, @joaomdmoura, @kapilrc, @lorenzejay, @lyx516, @rahulpurohit789, @sallyw02, @suhasagg, @surlymochan, @wangentong50-cmyk
