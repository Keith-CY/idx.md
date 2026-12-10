---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.345

  - Added `settingsDelivery: 'initialize'`, which sends inline `settings` and
  `sandbox` to Claude Code once it has started, and not on its command line;
  needs Claude Code 2.1.327 or newer

  - Added `@anthropic-ai/claude-agent-sdk/testing` (alpha), which exports
  `runSessionStoreConformance` for testing a `SessionStore` adapter in any test
  runner

  - Added optional `model` and `context_window` fields to `BaseHookInput`

  - Added `permissions.webFetchAllowRulesSkipAsk` and
  `sandbox.allowManagedExcludedCommandsOnly` to the `Settings` type

  - Fixed `setModel()` being ignored for a whole turn when it arrived just as
  the turn started

  - Fixed the browser SDK's event stream dropping background-task progress that
  the server sends without storing it

  - Changed tool calls written after `AskUserQuestion` in the same reply: those
  that have not started get a skipped result once it is answered, and only
  read-only tools start before

  - Changed the `sandbox` option: an inline `settings` `allowRead` inside the
  option's `denyRead` no longer applies; list it in the option's `allowRead`
  instead
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-10T23:40:26.536Z
content_sha256: c85417d19a1e337a9bcb3cf7bcabdf7b1bb52aa782331707b8f62c0904a3939f
---
