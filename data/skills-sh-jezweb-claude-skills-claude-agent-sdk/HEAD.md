---
stable_id: skills/skills-sh-jezweb-claude-skills-claude-agent-sdk
type: skills
title: skills-sh-jezweb-claude-skills-claude-agent-sdk
summary: >-
  # Changelog

  ## 0.3.348

  - Added `attachments` to `UserPromptSubmitHookInput`: the images and documents
  sent with the prompt, with a file path for each image

  - Added a `usage_limit` field (`rate_limit_type`, `resets_at`) to
  `SDKAPIRetryMessage`, sent while unattended retry mode
  (`CLAUDE_CODE_RETRY_WATCHDOG`) waits for a usage limit to reset

  - Fixed `includePartialMessages` sending an interrupted reply's `message_stop`
  only after the interrupt notice

  - Fixed the `anthropic-user-profile-id` custom header having no effect on
  Amazon Bedrock: the ID now goes in the request body, for models that accept it

  - Changed auto mode to check an MCP tool that `toolAliases` puts in place of
  `Bash` in the same way as it checks `Bash`

  - Changed AskUserQuestion answers marked `replied_in_chat` to wait up to 10
  seconds for the user's message before Claude responds

  - Updated to parity with Claude Code v2.1.348

  ## 0.3.347
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md
license: ""
upstream_ref: https://skills.sh/jezweb/claude-skills/claude-agent-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-16T02:43:31.789Z
content_sha256: 9d7f850a371c07f4d151b7db541c46afe8f6aa52e930fc3bbfbdc865a3839423
---
