---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.347

  - Added `skippedForFailedBackup` to the `rewindFiles()` result, also on dry
  runs: how many files it left alone because a backup had failed

  - Added `task_id` to the `get_task_output` control response, so that clients
  sharing a session can tell which task a reply is for

  - Added MCP tasks for subagents, and on Bedrock, Vertex and Foundry or with
  telemetry off, in sessions with `CLAUDE_AUTO_BACKGROUND_TASKS=1` and streaming
  input

  - Fixed `getSessionMessages()` leaving out a session's later turns after a
  question or permission prompt that was left unanswered

  - Fixed plugins in the user's `enabledPlugins` settings missing from
  pre-started sessions when they weren't installed on the machine

  - Fixed `renameSession()` and `tagSession()` on a running session being undone
  when a large message or tool result followed

  - Fixed a firewall's or proxy's 403 starting with "Failed to authenticate";
  `error` is still `authentication_failed`

  - Fixed `/model` not switching back to the session's first model after
  `setModel()` had changed it
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-15T03:00:45.226Z
content_sha256: d518b493ef70794bce84e7bcda453bf6b609b6a1dfffe24b5c754c1ff453ed00
---
