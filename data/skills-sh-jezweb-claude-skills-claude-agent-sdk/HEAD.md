---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.341

  - Added the `customHeadersHelper` setting: a command that prints HTTP headers
  as JSON, which are added to model requests and to requests to a Claude apps
  gateway

  - Added a warning when the sandbox is turned on but can't start on Linux or
  WSL: a message in the conversation with `stream-json` output, and a line on
  stderr otherwise

  - Added a line on stderr when a marketplace or plugin from managed settings
  can't be installed; apps that merge stderr into stdout will see it

  - Fixed one invalid definition in the `agents` option silently dropping every
  agent; valid agents now load, and a warning lists the problems

  - Fixed `resumeSessionAt` with `forkSession` failing for a message from before
  a compaction

  - Changed `plugin_errors` in the init message to also list managed plugins
  that are missing because they or their marketplace weren't installed, so a
  check on it can newly fail

  - Updated to parity with Claude Code v2.1.341

  ## 0.3.340
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-09T21:55:23.879Z
content_sha256: 1efe2c0e3e83fe9f132574818da5dc2b0736ab552c0747b6d5ce1f1f0dd13a90
---
