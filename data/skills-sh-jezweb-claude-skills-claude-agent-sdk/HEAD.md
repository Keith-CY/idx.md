---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.346

  - Added `sandbox.allowNewRepositories` to the `Settings` type: on macOS, it
  lets sandboxed commands clone or create git repositories in the working
  directory

  - Added an optional `part` field (`firstCell`, `totalCells`) to the Read
  tool's notebook output, set when `cells` holds only some of the notebook

  - Added an optional `notText` field to the Read tool's file output, which says
  why Edit and Write would refuse the file

  - Fixed shell commands with a `timeout` over `BASH_MAX_TIMEOUT_MS` being
  stopped early after they moved to the background

  - Fixed skills with `context: fork` reporting only success when their agent
  hit `maxTurns` or wasn't loaded

  - Fixed MCP tools not updating when a server sends `tools/list_changed`
  without declaring `tools.listChanged`

  - Fixed `sessionStore` resume failing on macOS and Linux once the login
  expired, and on macOS not finding a Keychain login when `CLAUDE_CONFIG_DIR` is
  set

  - Fixed `SpareProcess.claim()` failing as busy when another session had sent a
  message to the `prewarm()` process
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-12T00:01:20.207Z
content_sha256: 719bcb056e0c7c38a524a79024997267ab724240e2deddd636cd12d7d8c17d59
---
