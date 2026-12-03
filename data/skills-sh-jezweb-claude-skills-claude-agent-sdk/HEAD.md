---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.335

  - Added the `Interrupt` hook event and `InterruptHookInput` type

  - Added `utilization_precise` to the `get_usage` response's rate-limit windows
  and `model_scoped` rows: the same percentage to one decimal place, when the
  server sends it

  - Changed the Agent tool's `tool_use_result` so `content` no longer opens with
  the list of tools a subagent called

  - Changed Read's PDF page results: read the images from `tool_result`, or in a
  `PostToolUse` hook the call waits for, not from `file.outputDir` afterwards

  - Updated to parity with Claude Code v2.1.335

  ## 0.3.334

  - Added `duration_ms` to `task_notification` for shell commands: how long the
  command ran

  - Added `consumer_terms_review_in_terminal` and `consumer_terms_accept_on_web`
  to `startup_failure_reason`, for a start that ends because the updated
  Consumer Terms wait for an answer
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-03T08:31:22.082Z
content_sha256: 09dceb1ba864773ac1aad0bde3e85f89a64d6d9498ec09ccc2fd529c479bc382
---
