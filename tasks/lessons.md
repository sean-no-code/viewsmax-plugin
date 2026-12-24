# Lessons

## 2026-10-06: onboarding plan for the ViewsMax plugin

- **Confirm the real objective before designing around the example.** The request named an outliers query; the goal was a cross-posting habit. Ask "what behaviour are we optimising for?" first, then treat the example as one entry point.
- **Don't turn one remark into a product rule.** "Drafts aren't value" became "not customer value" in the plan; the owner meant drafting is a valid first move, just explain the post can be reviewed in the app. Quote the owner's words back and ask before encoding a judgement.
- **Verify platform UX claims against the docs before they reach the plan.** "Connector users sign in twice" was an overstatement: on claude.ai, Desktop and Cowork there is no second sign-in; in Claude Code the bundled server shows a notice while the skills keep working through the connector. Check observed behaviour plus the docs, then state exactly what the user sees.
- **Size multi-agent workflows to the account's session limit.** 47 agents hit the limit mid-verification; 10 to 15 would have finished. Prefer fewer, sharper verifiers and read the journal before assuming results.

## 2026-12-24: the plugin directory refused the update four times in a row

- **Compare with the live listing, not with the last commit.** The directory checks an update against the live version (0.2.0, c9d70e1), so every file added or edited since then counts as changed text. Before a push, run `git diff --stat c9d70e1` and look at the whole list.
- **Fix the class of problem, not the one message.** Each push fixed only what the last refusal named (changed images, then images present, then flagged text) and met the next rule. Read the refusal for the rule behind it and clear everything that rule could match in one push.
- **When the rule can't be met, appeal early.** A real update to this plugin changes text in files that hold commands and links, which the automated check refuses by design. Stripping the branch to plugin-only files (0.2.7) was refused as well. After the second refusal for the same rule, stop pushing workarounds and appeal with the full plugin.
