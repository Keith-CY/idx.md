---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.353

  - Added an optional `openBlockers` field to the TaskUpdate tool's
  `tool_use_result`: with agent teams on, the IDs of unfinished tasks that block
  the task it assigned or started

  - Added `tool_use_result` to the result of a subagent that another subagent
  started

  - Fixed `result` being empty when a reply switched to a fallback model partway
  through

  - Fixed every turn failing with a 400 error when `systemPrompt` or the main
  agent's `prompt` was only whitespace

  - Fixed MCP tool calls to HTTP servers failing when only the server's
  notification stream had dropped

  - Fixed `setMcpServers()` leaving an SDK MCP server's old tools after it was
  removed and added again while servers were still connecting, and an
  `alwaysLoad` server's tools after it was removed

  - Fixed Claude being told that the user refused its tool calls when a
  `PreToolUse` callback couldn't run because the app had closed Claude Code's
  input

  - Fixed a prompt sent after a `PreToolUse` hook deferred a new tool call
  telling Claude that the result was missing; the call now gets a `tool_result`
  saying it wasn't run
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-19T12:52:46.626Z
content_sha256: 906fb4c8e014efdef769a981625427e3676ad0d8fa2b8d8054bea578f26e5690
---
