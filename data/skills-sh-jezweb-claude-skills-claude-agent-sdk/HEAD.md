---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.352

  - Added `code: 'SESSION_NOT_FOUND'` to the errors that `renameSession()`,
  `tagSession()` and `deleteSession()` throw for a session that was not found

  - Added `id` to each category in `/context`'s structured usage, so a host can
  find a row without matching its display name

  - Added fast mode on Claude Models on Google Cloud (Anthropic managed):
  sessions that pass `fastMode` in `settings` now run fast at the fast mode
  price; on Fable, only if they start or resume on it

  - Fixed `result` holding only the last text block of Claude's final reply, or
  nothing when the reply ended in thinking

  - Fixed resumed sessions losing their earlier conversation, for example after
  an empty message or a background job's report

  - Fixed turns failing with "This model does not support assistant message
  prefill" when a user message with `content: []` followed a reply; it is now
  sent as "(no content)", like an empty string

  - Fixed background subagents not resuming after their command or Monitor
  finished until the main conversation's first turn ended

  - Fixed subagents being told the user refused their tool calls when Claude
  stopped them with `TaskStop` or the system stopped them, such as when the
  `maxBudgetUsd` limit was reached
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-18T13:31:47.628Z
content_sha256: 0eb22d3f1e9892cab26eca2faa6d60f2068ad79b7eff17e84b39f15c57355465
---
