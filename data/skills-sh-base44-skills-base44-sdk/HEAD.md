---
stable_id: skills/skills-sh-base44-skills-base44-sdk
type: skills
title: skills-sh-base44-skills-base44-sdk
summary: >-
  # Base44 SDK Quick Reference

  Compact method signatures for all SDK modules. **Verify against this before
  writing code.**

  ---

  ## Auth (`base44.auth.*`)

  ```

  loginViaEmailPassword(email, password, turnstileToken?) →
  Promise<{access_token, user}>

  loginWithProvider('google' | 'microsoft' | 'facebook' | 'apple' | 'sso',
  fromUrl?) → void

  me() → Promise<User | null>

  updateMe(data) → Promise<User>               // Record<string, any>;
  id/email/full_name/created_by/collaborator_role immutable; role needs editor
  access

  isAuthenticated() → Promise<boolean>
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/base44/skills/HEAD/skills/base44-sdk/references/QUICK_REFERENCE.md
license: ""
upstream_ref: https://skills.sh/base44/skills/base44-sdk
github_stars: null
github_forks: null
github_is_organization: null
retrieved_at: 2026-12-31T14:59:35.558Z
content_sha256: df9d832232464fd08a7a59dde37d35220b7b1b62485cfbcf22ee730f2461ed9c
---
