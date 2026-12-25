---
stable_id: skills/skills-sh-assistant-ui-skills-assistant-ui
type: skills
title: skills-sh-assistant-ui-skills-assistant-ui
summary: >-
  # How assistant-ui fits together

  ## The layers

  | Layer | Owns | Where it lives |

  | --- | --- | --- |

  | Elements | Styling and layout | Your project,
  `components/assistant-ui/elements/` |

  | Primitives | Behavior, accessibility, keyboard support; no styles |
  `@assistant-ui/react` |

  | The `aui` client | One way to read state and call actions for every scope |
  `@assistant-ui/store`, re-exported by `@assistant-ui/react` |

  | Runtime | Messages, composer, the current run, branches, threads |
  `@assistant-ui/core`, plus an adapter package for the backend |

  | Backend | The model call, server tools, keys, authorization | Your server or
  an agent platform |

  | Assistant Cloud, optional | Stored threads, files, run reports, scores | A
  hosted service |
tags:
  - skills-sh
  - skills-sh-all-time
source_url: https://raw.githubusercontent.com/assistant-ui/skills/HEAD/assistant-ui/skills/assistant-ui/references/architecture.md
license: ""
upstream_ref: https://skills.sh/assistant-ui/skills/assistant-ui
github_stars: 5
github_forks: 2
github_is_organization: true
retrieved_at: 2026-12-25T14:26:16.408Z
content_sha256: f79bc736f739e546657a34c1ba850009bd505489236920784445b4268ea99d13
---
