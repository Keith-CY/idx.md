---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.336

  - Added `config` to `PermissionDecisionClassification`, so a host can report a
  permission answer that it made without asking anyone

  - Fixed SDK-hosted Remote Control sessions losing messages and tool results
  when an upload was rejected: it is now sent again in smaller parts, leaving
  out oversized content

  - Fixed `query()` throwing only an exit code, without the error's text, when a
  background agent reported back after a failed turn

  - Updated to parity with Claude Code v2.1.336

  ## 0.3.335

  - Added the `Interrupt` hook event and `InterruptHookInput` type

  - Added `utilization_precise` to the `get_usage` response's rate-limit windows
  and `model_scoped` rows: the same percentage to one decimal place, when the
  server sends it

  - Changed the Agent tool's `tool_use_result` so `content` no longer opens with
  the list of tools a subagent called
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-04T15:32:57.909Z
content_sha256: c4af9fa829ac3f50d8379ec7e8dc962e8674d804f7dcf231d0869b61a5e1a557
---
