---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.334

  - Added `duration_ms` to `task_notification` for shell commands: how long the
  command ran

  - Added `consumer_terms_review_in_terminal` and `consumer_terms_accept_on_web`
  to `startup_failure_reason`, for a start that ends because the updated
  Consumer Terms wait for an answer

  - Added `old_cell_type` to `NotebookEdit` tool results for `replace` and
  `delete` operations

  - Added `tool_use_result` to a subagent's PushNotification result message, and
  to its WebFetch result message when the fetch got no page

  - Added `resume_target_not_found` to `startup_failure_reason`, for the result
  Claude Code writes when `--resume` finds no conversation to load

  - Fixed `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` being ignored on Bedrock, Agent
  Platform, Foundry, gateways or with experimental betas off: the text above it
  gets a cache breakpoint. The text sent is unchanged

  - Fixed the browser SDK's WebSocket transport leaving a pending write and a
  connection behind when closed or aborted before it connected

  - Fixed a tool call to an in-process MCP server ending early when the server
  sent a request of its own with the same id
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-02T03:48:01.983Z
content_sha256: ffaa7e2d1a0c4f6b302e9713550ed1f6e3efa21b6dbf6b89561727c2c716f220
---
