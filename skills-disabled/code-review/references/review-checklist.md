# Review Checklist

Condensed version of `SKILL.md`. Copy the relevant block into the PR description or the review body.

## Author, before requesting review
- [ ] Diff does one thing; description says the problem, the approach, and how it was tested
- [ ] Read my own diff end to end; removed debug output, commented code, stray files
- [ ] Under about 500 changed lines, or split into a stack with one PR per step
- [ ] Tests cover the unhappy path and the boundary, not only the happy path
- [ ] CI is green; lint and formatter ran
- [ ] Migrations are reversible and work with the currently deployed version
- [ ] Pointed the reviewer at the riskiest file first

## Reviewer, in order
1. **Intent**: I can state what this change must do in one sentence; every file serves it
2. **Tests**: read first; they fail if the feature is removed; no sleeps, network or order dependence
3. **Correctness**: null paths, off-by-one, inverted conditions, units, timezones, float money
4. **Error handling**: nothing swallowed; timeouts and retries; partial failure leaves consistent state
5. **Security**: boundary validation, authz on every new route, no secrets in code or logs, no injection
6. **Data**: indexes for new queries, nullable changes, backfills, compatibility during rollout
7. **Concurrency**: check-then-act races, idempotency on retries, shared mutable state
8. **Performance**: N+1, work inside loops, unbounded lists, sync IO on hot paths
9. **Maintainability**: understandable without the PR thread; no dead or duplicated code
10. **Skip**: formatting, import order, naming taste; those belong to tooling

## Comment prefixes
| Prefix | Meaning | Effect on review state |
|---|---|---|
| `blocker:` | bug, data loss, security or outage risk | Request changes |
| `suggestion:` | better approach, optional | Approve |
| `nit:` | trivial, take it or leave it | Approve |
| `question:` | need to understand before deciding | Comment, wait |
| `praise:` | good decision worth repeating | none |

Every `blocker` names the triggering condition and a concrete fix. Submit as one batch with a
summary listing the blockers.
