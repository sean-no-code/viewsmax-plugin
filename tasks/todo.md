# ViewsMax plugin: from install to a cross-posting habit

Plan: ~/.claude/plans/we-want-to-try-fluffy-curry.md (approved 2026-10-06).
Goal: (1) try any tool and get value fast, (2) post across multiple platforms, (3) build a weekly posting habit.

## P0 (this repo, release 0.2.0)
- [x] skills/start/SKILL.md (new: adaptive first run)
- [x] skills/publish-post/SKILL.md (fast path, connect handling, approval preference, drafts reviewable in app, next step)
- [x] skills/plan-content-calendar/SKILL.md (week from one idea, weekly habit, approval rule)
- [x] skills/research-outliers/SKILL.md (rewrite; next step 2 hands off to publish-post)
- [x] README.md (top half rewrite, troubleshooting, what it sends)
- [x] .claude-plugin/plugin.json, .claude-plugin/marketplace.json, plugin.json (0.2.0, descriptions, keywords, defaultPrompt)
- [x] Static verification: JSON validity, frontmatter fields, description lengths, `claude plugin validate .`
- [x] Live verification: plan section "Verification", steps 2 to 7 and 9 (step 8 needs an interactive session)
- [x] Pre-commit structural check (`scripts/check.sh`, `.githooks/pre-commit`), pre-push smoke evals (`.githooks/pre-push`), CI workflow, eval suite with mocked ViewsMax server (10 cases)
- [ ] Commit, push, re-submit the directory listing (reviewed commit must advance)

## P1 (this repo, after P0)
- [ ] track-offer and report-offer-performance: end with one posting next step
- [ ] State the trial length once known (README "Try it in 60 seconds", start skill sign-in line)
- [ ] Re-test the directory install on claude.ai and Cowork after the listing updates

## P2 (outside this repo)
- [ ] viewsmax.com/ai: Claude plugin block, first prompt "Start with ViewsMax", research flow beside posting flow, weekly routine prompt, "already added the connector?" note, link to this repo; replace the `claude mcp add --scope user` advice for Claude Code (plugin or claude.ai connector instead; `claude mcp add` only for API-key users)
- [ ] MCP server `instructions`: adaptive first move first (check accounts; if none, offer outliers or a draft plus the Connections link), then posting, then outliers
- [ ] Connections page: after connect, show "Back in Claude, say connected"; list text platforms first
- [ ] Onboarding emails: install steps plus "Start with ViewsMax"; day 3: "plan the rest of the week"
- [ ] Trial terms on the pricing page and in the server instructions
- [ ] `create_post`: a draft with caption and media but no `platforms`/`brand_id` is rejected ("The platforms field is required when brand id is not present", seen 2026-10-07). Either accept untargeted drafts (assign platforms on publish) or mark `platforms`/`brand_id` as required-one-of in the schema and say so in the description, including for drafts.
- [ ] Outliers server fixes: auto-start the YouTube search on `queued`; pre-seed common niches weekly; no-query default sorted by score with quality floors; honour `min_score`; `outlier_score: null` when no baseline; compact payload; corrected `list_outliers` and `search_outliers` descriptions
- [x] Decision: no hooks in this plugin

## Review (2026-10-06)
- Static: all five JSON files parse; `claude plugin validate .` passes (Claude Code 2.1.289); every SKILL.md uses only name, description, allowed-tools; longest description 719 chars.
- Headless `claude -p --plugin-dir`: all six skills load, including `viewsmax:start`.
- `/viewsmax:start` (accounts connected): one line naming accounts, asks for one idea, no feature list.
- `/viewsmax:research-outliers home workouts`: one `list_outliers` call, no search, two tables with channel averages, one caveat line, patterns labelled observed/inferred, three numbered next steps (option 2 hands off to publish-post).
- "show me some outliers": asks for the niche with examples and the "anything" browse option; no bare `list_outliers` call.
- Fast path API check: one `create_post` draft to x, linkedin, threads with an X override saved as a draft (post 116), then deleted.
- Unconnected branch (headless, accounts treated as empty): one reply offering both options (outliers for the niche, or a first draft reviewable in the app before it goes live) plus the Connections link and the *connected* hand-off.
- Week from one idea (headless): proposed five days of posts with X/Threads and LinkedIn versions, waited for "Schedule it" / "Drafts" / edits, offered the weekly routine without setting it up.
- Platforms-on-draft fix (2026-10-07): after the "platforms field is required" report, every draft path now passes `platforms`. Headless re-run of the unconnected first-post path saved draft 117 targeting x, linkedin, threads, bluesky (then deleted).
- Eval suite (2026-10-07): 10 smoke cases under evals/ against a mocked ViewsMax server (create_post mock aborts without `platforms`). First run: 8/8 loaded cases passed; the regression case exposed a real gap (fast path saved the draft but made the user ask for the connect link), fixed in publish-post; all 10 pass. Hooks: pre-commit runs scripts/check.sh, pre-push runs the smoke suite.
- Not yet tested: multi-turn approval-preference memory (needs an interactive session).
- Root `plugin.json`: long description made agent-neutral (Claude, ChatGPT, Grok, Muse) per owner and committed.

## Directory update refused for changed text (2026-12-24)

Baseline for the directory's comparison is the live 0.2.0 (c9d70e1). Four refusals in one day: changed images, images present with changed text, then changed text in files holding commands, links or settings names (twice).

- [x] 0.2.7 tried a plugin-only branch (no CI, evals, task notes, other manifests; README without commands or links). Refused again.
- [x] 0.2.8 restores the full plugin as of 0.2.5 (41a389f): offers removed, tools described, new logo and `.claude-plugin/icon.png`, CI, evals, all manifests
- [x] `claude plugin validate --profile directory .` and the workflow's structure check pass locally
- [ ] Owner pushes `claude_plugin` and appeals in the developer portal
- [ ] After the appeal: re-test the directory install on claude.ai and Cowork
