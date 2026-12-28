---
stable_id: skills/skills-sh-inferen-sh-skills-python-sdk
type: skills
title: skills-sh-inferen-sh-skills-python-sdk
summary: |-
  # Agent Patterns
  Common patterns for building agents with the Python SDK.
  ## Multi-Agent Orchestration
  Delegate tasks to specialized sub-agents:
  ```python
  from maku import inference, agent_tool, string
  client = inference(api_key="inf_...")
  # Define sub-agents as tools
  researcher = (
      agent_tool("research", "my-org/researcher@latest")
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/inferen-sh/skills/HEAD/sdk/python-sdk/references/agent-patterns.md
license: ""
upstream_ref: https://skills.sh/inferen-sh/skills/python-sdk
github_stars: 169
github_forks: 24
github_is_organization: true
retrieved_at: 2026-12-28T17:23:51.025Z
content_sha256: eda6caa38bcd0cc5236c2c4eb0ea12d59ebcca5bd75cce40873795002b4125d1
---
