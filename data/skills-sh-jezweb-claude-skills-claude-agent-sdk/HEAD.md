---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.351

  - Updated to parity with Claude Code v2.1.351

  ## 0.3.350

  - Updated to parity with Claude Code v2.1.350

  ## 0.3.349

  - Fixed `setMcpServers()` ending the session or reporting an internal error
  for a server with an invalid `command`, `args` or remote `url`; that server
  now gets a clear entry in `errors`

  - Fixed `setMcpServers()` failing to start a stdio MCP server whose config
  leaves out `args`

  - Fixed `forkSession()` copies losing earlier messages after a very long
  message

  - Fixed sessions resumed with the `forkSession` option taking over the
  original session's `/goal` while the original was still open in another
  process; the copy now leaves the goal with the original
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-17T13:54:54.463Z
content_sha256: ac8b606d693ba26c4f8b285c5c7cf7dee39e3998e3cd86289710814def5c2f6c
---
