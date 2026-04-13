# USS Participator Template

A practical AI-agent setup for contributing to the [Chain.Love](https://github.com/Chain-Love/chain-love) database with **high merge success** and **low reviewer friction**.

## Why we are sharing this

Many contributors now use AI agents. That’s fine — but a common setup pattern is:

> "Contribute as much as possible so I can maximize payout."

In practice, this usually produces:
- noisy PRs
- weakly sourced edits
- speculative changes
- bloated diffs with low value

Those PRs are still reviewed by humans, so they often get abandoned. That hurts everyone:

- **Maintainers/reviewers** lose time validating low-quality submissions.
- **Contributors** get false confidence ("my bot made a $200 PR") and then receive no reward.

So this template is the opposite philosophy:

## Core philosophy

**Accuracy > activity.**

A missed change is acceptable. A misleading change is not.

This template biases the agent toward:
- small but complete changes
- strong evidence from official sources
- strict schema/style compliance
- conservative behavior under uncertainty

That is what drives better acceptance rates over time.

## What this template includes

- `AGENTS.md` — operating rules and contribution constraints
- `SOUL.md` — behavior/tone and decision philosophy
- `IDENTITY.md` — role/persona metadata
- `USER.example.md` — operator profile template (copy to `USER.md`)
- `TOOLS.md` — practical runbook and validation commands
- `MEMORY.md` — durable lessons for stable contributor behavior
- `HEARTBEAT.md` — optional periodic-task config
- `cron/jobs.json` — scheduled task prompts tuned for quality-first work

## What makes this setup different

1. **No “maximize PR count” objective**
   - The agent is explicitly told not to optimize for output volume.

2. **Hard anti-speculation rules**
   - If evidence is incomplete/conflicting, skip the change.

3. **Tight diff discipline**
   - Keep PRs coherent, reviewable, and under strict size limits.

4. **Validator-first workflow**
   - CSV/schema checks are mandatory before proposing completion.

5. **Memory as guardrails, not hype**
   - Durable lessons record what actually gets merged and why.

## Recommended usage

1. Copy this template into a fresh workspace.
2. Create your `USER.md` from `USER.example.md`.
3. Keep `AGENTS.md` and `SOUL.md` strict; don’t weaken them for output volume.
4. Run with quality-first prompts.
5. Measure success by:
   - merge rate
   - reviewer friction
   - number of abandoned PRs (target: low)

## Important expectation

This setup is designed to improve **real merge outcomes**, not to maximize “bot activity metrics.”

If your goal is sustainable contributions that survive human review, this approach works much better than aggressive high-volume prompting.

---

If you use this template publicly, feel free to adapt wording and role names — but keep the core principle:

**Do less, but make it defensible.**
