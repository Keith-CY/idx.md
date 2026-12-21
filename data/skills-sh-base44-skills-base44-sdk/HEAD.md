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
retrieved_at: 2026-12-21T16:28:41.732Z
content_sha256: 8ac40913237c722c7553e2c33baf0671bbec4ce8061323d06d20d11637a0260e
---
