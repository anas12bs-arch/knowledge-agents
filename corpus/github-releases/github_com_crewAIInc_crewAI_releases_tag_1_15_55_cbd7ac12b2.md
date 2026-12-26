---
title: "crewAIInc/crewAI 1.15.55 released"
url: "https://github.com/crewAIInc/crewAI/releases/tag/1.15.55"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "crewAI"]
date: "2026-12-26T22:41:44Z"
metadata:
  repo: "crewAIInc/crewAI"
  version: "1.15.55"
---

# crewAIInc/crewAI 1.15.55 released

> Source: github-releases | Category: changelog | 2026-12-26T22:41:44Z

## crewAIInc/crewAI — 1.15.55

## What's Changed

### Features
- Add XLSXSearchTool for semantic search over Excel files
- Implement reasoning_effort for GPT-6 Luna when it uses tools
- Strengthen the standalone kickoff loop for agents
- Allow agents to read the files of an always-on skill
- Export spans with CrewAI's own OTLP encoder
- Replace the MCP SDK with CrewAI's own client
- Send older tool results as outlines the agent can reread
- Show how long a chat turn has been waiting in the TUI

### Bug Fixes
- Fix restored memory to retain its model
- Resolve issues with resuming credentials by default in checkpoints
- Hide credentials in traces for crews, agents, and tasks
- Block private URLs in SeleniumScrapingTool
- Ensure only repository-loaded agents build tools
- Keep the database for NL2SQLTool read-only
- Fetch FileUrl and spreadsheet URLs through the SSRF guard
- Maintain keys of tools and MCP servers out of checkpoints
- Check audience and issuer when introspecting OAuth2 tokens
- Prevent double-counting turns in telemetry and close attribution gaps
- Ensure restored crews keep agents' settings, such as tool approvals
- Log no second error when a timed-out kickoff stops
- Validate timeout/retry/token limits in OpenAICompletion
- Keep tool calls that ran before an approval pause
- Resume a turn after a tool approval without repeating the action
- Make Esc cancel arrow-key pickers on Windows

### Documentation
- Update login, telemetry, and install documentation to reflect recent changes
- Add AG-UI on CrewAI AMP

### Performance
- Optimize agent's model connection opening when a chat starts
- Improve chat TUI by only redrawing what has changed
- Optimize memory by building the storage backend on first use
- Load numpy on first use
- List an agent's MCP servers at once instead of one by one
- Summarize a long chat once instead of on every turn

### Refactoring
- Move the SSRF guard to crewai-core and refuse hidden hosts

## Contributors

@RaghavChamadiya, @Vidit-Ostwal, @alexmarchenko-crewai, @gangjig, @github-actions[bot], @joaomdmoura, @kunal8164705, @lorenzejay, @surlymochan
