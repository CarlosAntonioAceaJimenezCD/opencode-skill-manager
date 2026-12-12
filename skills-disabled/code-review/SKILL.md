---
name: code-review
description: "Use when reviewing a pull request, diff or recent commits — reading the PR description and tests before the code, reviewing in passes (intent, correctness, security, data and migrations, concurrency, error handling, tests, maintainability), severity-prefixed comments (blocker, suggestion, nit, question), GitHub review states and suggested-change blocks, keeping reviews under 400 changed lines, reviewing generated or AI-written code, stacked PRs, self-review before requesting review, and the condensed checklist in references/review-checklist.md."
license: MIT
---

# Code Review

Makes the agent review a change the way a strong senior engineer does: understand what it is
supposed to do, hunt for the bugs that will page someone at 3 a.m., say exactly what is wrong and
how to fix it, mark each comment by severity so the author knows what blocks the merge, and stay
silent on anything a formatter or linter should own.

## When to Use This Skill
- Reviewing a pull request, merge request or patch before it merges
- Checking a diff an AI agent or teammate just produced for correctness and safety
- Deciding which findings block a merge and which are optional
- Writing review comments that get applied instead of argued with
- Preparing your own PR for review (self-review and description)
- Reviewing a large or risky change: migrations, auth, payments, concurrency

Security-focused diffs: `differential-review`, `owasp-top-10`; commit hygiene: `git-commits`,
`git-workflow`; test quality: `testing-handbook`; refactors: `refactoring`, `clean-code`;
hidden-footgun catalogue: `sharp-edges`.

## Workflow
1. Read the PR title, description and linked issue; write down in one sentence what the change must do. If you cannot, ask before reading code.
2. Read the tests first: they state the author's intended behaviour and show what is not covered.
3. Read the diff top-down once for shape (new files, moved code, deleted code), then file by file for correctness.
4. Run the passes in the order below; note findings with file, line, severity and a concrete fix.
5. Prefer running it: check out the branch, run the tests, try the unhappy path the tests skip.
6. Submit one review (not a trickle of comments) with a summary, an explicit decision, and no more than a handful of nits.

## Review Passes
| Pass | Questions |
|---|---|
| Intent | Does the diff do what the description says, nothing more? Scope creep and drive-by refactors go in their own PR |
| Correctness | Off-by-one, null/undefined, wrong comparison, inverted boolean, wrong unit (ms vs s), timezone, float money |
| Error handling | Swallowed exceptions, `catch` that logs and continues, missing timeouts and retries, partial failure leaving state half-written |
| Security | Input validation at the boundary, authz on every new route, secrets in code or logs, injection (SQL, shell, HTML), SSRF, mass assignment |
| Data | Migrations reversible and backward compatible with the running version, indexes for new queries, nullable changes, backfills |
| Concurrency | Shared mutable state, check-then-act races, missing idempotency on retries, lock ordering, unbounded parallelism |
| Performance | N+1 queries, work inside loops that belongs outside, unbounded lists, missing pagination, sync IO on hot paths |
| Tests | Do they fail if the feature is removed? Unhappy paths, boundaries, no sleeps, no network, no order dependence |
| Maintainability | Will a reader in a year understand this without the PR thread? Dead code, misleading names, duplicated logic |

Do not spend review energy on formatting, import order, brace style or naming taste: those belong to
Prettier, ESLint, Ruff or an agreed style guide. If the project lacks one, open a separate PR for it.

## Severity Prefixes
```text
blocker:    merge would ship a bug, data loss, security hole or outage risk; must fix
suggestion: better approach, not required for this merge; author decides
nit:        trivial, take it or leave it; never more than a few per review
question:   I do not understand this; answer may dissolve the comment or become a blocker
praise:     call out a good decision so it gets repeated
```
The GitHub review state follows the worst comment: any `blocker` means Request changes; only
suggestions and nits means Approve (with "approve, non-blocking comments inline"); open questions
that could become blockers means Comment and wait.

## Writing Comments That Get Applied
State the failure, the condition that triggers it, and the fix. Use a suggestion block when the fix
is a few lines so the author can apply it in one click:

````markdown
blocker: `user` is null when the session expired (see `getSession` returning `null` on 401),
so this throws before the redirect runs.

```suggestion
  if (!user) return redirect('/login');
  const name = user.profile.name;
```
````

- Point at code, not people: "this branch returns stale data" rather than "you forgot".
- One finding per comment; put the summary and the decision in the review body.
- Ask real questions ("what happens if the webhook arrives twice?") not rhetorical ones.
- If you would have written it differently but the author's version is correct and clear, say nothing or mark it `nit`.
- When you request changes, list the blockers in the summary so the author has a checklist.

## Reviewing Generated and AI-Written Code
- Treat confidence as zero signal: check every API call against the real library version in the lockfile; hallucinated options and methods compile in dynamic languages and fail at runtime.
- Look for plausible-but-wrong defaults: hard-coded regions, `localhost` URLs, placeholder keys, `any` casts, `# type: ignore`, broad `except Exception`.
- Verify tests assert behaviour and are not tautologies (`expect(mock).toHaveBeenCalled()` on a mock the test itself set up).
- Check for duplicated helpers that already exist in the codebase; generated code rarely searches first.
- Diff size is not effort: a 1,500-line generated PR still gets split before review.

## Size, Stacking and Pace
- Review at most about 400 changed lines per sitting; defect detection falls off sharply after that. Ask for a split rather than skimming.
- Stacked PRs: review each against its base, in order, and merge bottom-up; comment on the stack's base PR when a design issue affects all layers.
- Turnaround matters more than perfection: a thorough review within a working day beats a perfect one in three. Say when you will get to it.
- Large mechanical changes (rename, formatter run, codemod) go in their own PR with the command that produced them in the description, so the reviewer verifies the command rather than the lines.

## Depth by Risk
Not every file deserves the same attention. Decide the depth from what the change touches, then
spend the review budget there and skim the rest.

| Change touches | Depth | Extra steps |
|---|---|---|
| Auth, sessions, permissions, payments, PII | Line by line, run it | Trace every new path to its authz check; try the request as another user |
| Schema migrations, data backfills | Line by line | Dry-run against a production-shaped copy; check lock duration and rollback |
| Concurrency, queues, retries, cron | Line by line | Ask what happens on duplicate delivery and on a crash mid-step |
| Public API shape, SDK, serialised formats | Careful | Backward compatibility, versioning, docs updated |
| Business logic with tests | Normal | Read the tests first; check boundaries |
| UI copy, styling, logs, internal tooling | Skim | Correct and consistent; nothing else |
| Generated files, lockfiles, formatter output | Verify the command | Reproduce the generation locally rather than reading the lines |

## Review Summary Template
```markdown
**Decision:** Request changes (2 blockers) / Approve / Comment

**What this does:** Adds idempotency keys to the payment webhook handler so retried deliveries do not double-charge.

**Blockers**
1. `webhooks/stripe.ts:48` key lookup and insert are not atomic; two concurrent deliveries both pass the check.
2. `migrations/0042.sql` adds a NOT NULL column without a default; deploy will fail on existing rows.

**Suggestions:** extract `isDuplicate()` so the Paddle handler can reuse it.
**Checked:** ran the suite, replayed a webhook twice locally, read the migration against staging schema.
**Not checked:** behaviour under Stripe's 72-hour retry window.
```
Saying what you did not check is as useful as what you did: it tells the author and the next reviewer
where the remaining risk is.

## Self-Review Before Requesting
```bash
git fetch origin && git diff origin/main...HEAD --stat         # is anything in here by accident?
git diff origin/main...HEAD | grep -nE 'console\.log|debugger|print\(|pdb|XXX'   # leftovers
npm test && npm run lint                                        # or the project's equivalents
```
Then write the description: the problem, the approach, what you considered and rejected, how you
tested it, and anything the reviewer should look at first. Keep the diff under about 500 lines or
split it. The condensed checklist for both authors and reviewers is in `references/review-checklist.md`.

## Common Mistakes
- **Reviewing line by line without knowing the intent**: you approve code that works and does the wrong thing.
- **Blocking on style**: friction with no defect caught; delegate to tooling.
- **Comments without a fix**: "this is confusing" gives the author nothing to do; say what would be clear.
- **Approving with unresolved blockers "to unblock"**: the blocker ships. Use Comment or Request changes.
- **Trickling comments over hours**: the author context-switches repeatedly; batch into one review.
- **Trusting the test name**: read the assertion; many tests only prove the code ran.
- **Ignoring migrations and config diffs**: the riskiest lines in most PRs are outside the application code.
- **Rubber-stamping big generated diffs**: generated code has the same bug rate and less context.

## Verify
- You can state the PR's intent in one sentence and every file in the diff serves it.
- Every `blocker` names the triggering condition and a concrete fix; nits are few.
- The review state matches the worst comment (any blocker means Request changes).
- Tests were read, and at least one unhappy path was checked by running or reasoning through it.
- New routes, queries and migrations were checked for authz, indexes and backward compatibility.
- The review was submitted as a single batch with a summary the author can use as a checklist.
