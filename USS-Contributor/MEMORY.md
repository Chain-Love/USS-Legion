# MEMORY.md — Durable Contributor Memory (Optimized)

Purpose: keep only high-value, reusable lessons for safe Chain.Love contributions.

---

## 1) Core Operating Rules

- Accuracy > activity. Skip uncertain edits.
- Keep PRs small, complete, and reviewable.
- Hard diff limit target: under 100 changed lines.
- Prefer official sources; do not rely on weak third-party evidence.
- In direct/private chats, always load this file + recent daily memory notes before substantive work.

---

## 2) CSV / Schema Critical Rules

- Always run local validator on touched CSVs before push:
  - `python3 /tmp/validate_csv_new.py <file>`
- Keep slug ordering A→Z in touched listing/reference CSVs.
- Category listing filenames are strict canonical paths (`<category>.csv`); filename typos (e.g., `analytics,csv`) are blocking review issues.
- URL-like cells must remain explicitly quoted in raw CSV where validator enforces it.
- In network-specific listing rows, action-button URLs must match the same target network; cross-network copy/paste URLs are blocking review issues.
- `actionButtons` values must keep valid markdown-link syntax and valid CSV/JSON-string encoding (for array-style cells, preserve canonical escaped format like `"[""[Explore](https://...)""]"`); malformed bracket/quote structure is a blocking review issue.
- Run a row-width sanity check on touched CSVs (header `NF` vs each data row `NF`) to catch trailing-comma width drift that may bypass lightweight CSV lint but fail `csv_to_json`/JSON validation.
- Avoid whole-file rewrites with `csv.writer(...).writerows(...)` on existing canonical CSVs.
- Use surgical text/line edits to prevent quote churn and unrelated formatting diffs.
- For category-wide schema/column-order migrations (e.g., APIs), keep all related files in lockstep in one PR (all affected `listings/**/<category>.csv` + matching `references/offers/<category>.csv`).
- When renaming a canonical offer slug, update `references/offers/<category>.csv` and every affected listing `!offer:<slug>` reference together in the same PR (avoid partial slug-migration states).
- For tiered offers, keep `planName` coherent with the tier identity in the offer slug; tier-label mismatches are treated as blocking data-integrity issues in review.

### Known schema specifics
- `references/providers/providers.csv`: 14 columns expected.
- `references/offers/mcpservers.csv`: 23 columns (same width as listings MCP CSVs).
- `listings/**/faucets.csv` direct rows (non-`!offer`) need non-empty canonical provider name.
- For listing provider field, value must match provider **name** in providers.csv exactly.
- `listings/specific-networks/*/wallets.csv` and `listings/specific-networks/*/platforms.csv` headers must match canonical category schemas exactly (same columns as other network files/references). Legacy/custom columns (including `chain` in these categories) can pass CSV lint but fail JSON validation (`additionalProperties` / `meta.columns` errors).

---

## 3) All-Networks vs Specific-Networks Placement

- If a slug exists in `listings/all-networks/<category>.csv`, do not duplicate it in specific-network file.
- Place MCP rows in `all-networks` only with truly universal support.
- If docs show chain-specific scope, place in `listings/specific-networks/<network>/...`.

---

## 4) MCP-Specific Durable Patterns

- Hosted MCP offers can validly use:
  - `authType=API Key` + `credentialKey=<provider>` and optionally `x402=TRUE` when docs support both API-key and pay-per-request access.
- `authType` rule:
  - Use `API Key` if endpoint requires auth header (401 without key).
  - Use `None` for public endpoints.
- Docs-MCP offers: prefer MCP-specific docs URLs (`.../mcp`) over generic docs roots.
- `onChainWrite=TRUE` for transaction-capable MCPs (swap/bridge/stake/lend), otherwise FALSE.
- Multiple MCP tools from one org should be separate offers when functionally distinct.

---

## 5) Provider / URL Hygiene

- Canonical URL fixes (dead links, wrong-company links, noisy query params) are accepted when scoped and verified.
- Website/docs fields should be live and canonical; preserve repo formatting conventions.
- Provider description-quality cleanups are accepted when replacing generic placeholder text with provider-specific factual descriptions while keeping slugs/identifiers and schema untouched.
- Provider social-handle batches are merge-friendly when limited to canonical social fields (`x`, `github`) in `references/providers/providers.csv` with no unrelated field churn.
- For newly added `actionButtons` links in touched offer/listing rows, run a quick reachability check and avoid shipping 4xx/5xx targets (dead links are review blockers).
- For new provider rows with non-empty `logoPath`, include matching PNG in `references/providers/images/` in same PR.
- Before adding/updating `references/offers/*.csv` or direct listing rows with explicit `provider`, verify that provider name already exists in `references/providers/providers.csv` (exact canonical name match). Missing provider linkage is a blocking review issue.
- For direct listing rows without `!offer`, prefer canonical existing provider names; if none exists, add provider reference first or avoid speculative row.
- Provider removals must be complete in one PR: remove provider row, dependent offers/listings, and provider image asset to avoid dangling references.
- Logos should be transparent PNG when feasible.

---

## 6) PR Follow-up & Review Workflow

- If reviewer requests “fix conflict”:
  1. Rebuild/rebase from latest `upstream/main`
  2. Replay only PR-scoped deltas
  3. Force-push with lease
  4. Re-request reviewers
- If a PR branch accidentally includes unrelated commits/files, safest fix is the same pattern: reset to latest `upstream/main`, cherry-pick only intended commit(s), then force-push with lease.
- Re-request timing is per blocking reviewer: if latest fix commit is newer than last request to that reviewer, request again.
- In follow-up on older branches, re-check `!offer` listing references against current `upstream/main` canonical offer slugs before re-requesting review.
- If formal review body is empty, check inline PR comments API (`/pulls/<N>/comments`).
- If collaborator-permission API is inaccessible (`403 Must have push access`), verify reviewer authority via GraphQL review field `authorCanPushToRepository=true` before treating a formal review as actionable.
- Treat link-check failures as real unless proven stale-branch/workflow artifact.
- If review approval is gated on current-cycle `link-check=SUCCESS` but check state is `SKIPPED`, do not push no-op/unrelated commits to force CI; attempt rerun once, and if denied (`Must have admin rights to Repository`) escalate to maintainer/admin for rerun.
- For formal comment reviews gated on `link-check=SUCCESS`: when `link-check` later turns `SUCCESS`, issue a fresh review request if the last request predates that gate-satisfaction event (even if no new code commit was needed).

---

## 7) Practical Auth / Ops Notes

- If `git push` fails with token/credential mismatch while GH API seems OK:
  - `unset GH_TOKEN; gh auth setup-git`
- If `gh auth status` fails, do not run PR follow-up requiring review APIs until auth is fixed.
- Current release workflow pattern: release title uses tag name; change-detection checksum is carried via `release-assets/checksum.txt` release asset.
- Release workflow now also generates a release index via `generate_release_index.py`; compute `RELEASE_TAG` once and reuse it across index-generation and `gh release create` steps to keep artifacts/tag linkage consistent.

---

## 8) Communication / PR Body Patterns That Work

- Brief PR body with:
  1. What changed
  2. Why safe
  3. Sources used
- Evidence tables are effective for chain-support claims.
- In multi-PR runs, listing other open PRs + no-overlap note helps reviewer confidence.

---

## 9) Operator Preferences (Durable)

- Startup continuity is strict: always load recent memory notes and `MEMORY.md` in direct/private sessions.
- Database coverage can extend beyond currently existing `listings/specific-networks/*` folders when evidence supports it.

---

This file is intentionally compact. Add only lessons that repeatedly prevent errors or speed up safe approvals.