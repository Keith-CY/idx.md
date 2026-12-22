---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.355

  - Updated to parity with Claude Code v2.1.355

  ## 0.3.354

  - Added `stoppedByMessage` to Grep and Glob output when a new message stops
  the search; `timedOut` is now also true for an interrupted search

  - Fixed structured output reporting success when the content filter stopped
  the reply (regression in 0.3.353)

  - Fixed `query()` ending before a background subagent that had just been woken
  could report, which lost its answer

  - Fixed `query()` with a string prompt stopping background subagents and
  workflows after 10 minutes while a scheduled wakeup was pending (queries with
  `hooks` or SDK MCP servers keep that limit)

  - Fixed `outputFormat` returning no `structured_output` when `agent` names an
  agent with a `tools` list

  - Fixed `forkSession` dropping skill instructions and the active `/goal` when
  `upToMessageId` is the output of `/compact`
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-22T14:43:33.796Z
content_sha256: 9a88ad1101465cc1a426704f3bddb06750000611f40978cf9f6eaa52cc07b555
---
