---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.339

  - Added the `askWhenAutoModeCannotCheck` option: where auto mode's safety
  check isn't available, actions go to `canUseTool` instead of being refused.
  Set it only if a person answers

  - Fixed a reply's partly streamed text being lost when the connection broke
  off and no retry finished it; the text is now kept as an assistant message
  marked `aborted: true`

  - Fixed apps started inside a local Desktop Code session waiting on a
  background status request after each turn

  - Removed the unused `ClaudeDesignInput` and `ClaudeDesignOutput` types from
  `sdk-tools.d.ts`

  - Updated to parity with Claude Code v2.1.339

  ## 0.3.338

  - Updated to parity with Claude Code v2.1.338

  ## 0.3.337
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-08T19:12:54.776Z
content_sha256: f9f21aeda08a9a1ad9ef8600a09323671aa04474a06d97dc57bef1fb8bf60e32
---
