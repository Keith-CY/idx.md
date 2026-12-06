---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.337

  - Added `reason: "unfinished_at_resume"` and `task_type` to the
  `task_notification` message that closes a task left unfinished by an earlier
  process

  - Added `api-request-route` entries to transcripts and session stores, naming
  the API provider a conversation may have used; `forkSession` copies them

  - Added `auto_mode_unchecked` to `permission_denials` entries for actions auto
  mode could not check

  - Fixed `--replay-user-messages` never echoing a message whose turn was
  interrupted by a follow-up before any output

  - Changed the error of a failed `rewindFiles()` to hold the reason alone,
  without "Failed to rewind: " in front

  - Changed auto mode to read a message sent with `origin: { kind: 'human' }`
  together with the question from Claude that it answers; set it only on text
  that a person typed

  - Changed a run with an action that auto mode could not check to end with
  `is_error: true` and throw; `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`
  opts out

  - Updated to parity with Claude Code v2.1.337
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-06T16:03:12.870Z
content_sha256: c5a39f8431f4c964679a69250f86793a3e3c6c35cd81d9eedecf78d6a0037acd
---
