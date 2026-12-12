---
name: clean-code
description: "Use when writing or reviewing code for readability and clean code practices — function size and cohesion, parameters and flag arguments, guard clauses, comments that explain why, error handling that does not swallow failures, duplication vs the wrong abstraction, and small behaviour-preserving cleanups — applied pragmatically, without dogma."
license: MIT
---

# Clean Code

Make code easy for the next reader to understand and change: clear intent, small honest
functions, visible failure paths — judged by how the code reads, not by rule counts.

## When to Use This Skill
- Writing new code that others (or agents) will maintain
- Reviewing a pull request for readability rather than correctness
- A function is hard to name, test or explain in one sentence
- Comments, nested conditionals or boolean flags hide what code does
- Tidying code you are about to change ("make the change easy, then make the easy change")

Names are covered in depth by `naming-conventions`; multi-step restructuring with
characterization tests is `refactoring`; error-type design is `error-handling`; review process
is `code-review`; class-level design principles are `solid-principles`.

## Principles, Read Pragmatically
| Common rule | Pragmatic reading |
|---|---|
| "Functions must be < N lines" | A function does one thing at one level of abstraction; length follows. A 40-line linear parser can be clearer than eight 5-line hops. |
| "Never comment" | Don't narrate *what*; do explain *why*, constraints, links to tickets/specs, and non-obvious trade-offs. |
| "DRY everything" | Remove duplicated *knowledge*. Two similar-looking lines that change for different reasons are not duplication. Wait for the third case. |
| "Max 3 parameters" | More than ~3 related values usually wants a parameter object; unrelated ones mean the function does too much. |
| "No early returns" | Guard clauses with early returns usually flatten logic and are preferred. |
| "Everything behind an interface" | Abstract at real seams (I/O, volatile vendors); otherwise call concrete code. |

Prefer duplication over the wrong abstraction: if a shared helper grows boolean switches for
each caller, inline it back and re-extract what is truly common.

## Workflow (for a function you touch)
1. Say what the function does in one sentence without "and". If you can't, split it.
2. Rename until the call site reads like the sentence (see `naming-conventions`).
3. Flatten nesting with guard clauses; handle invalid input first, the happy path last.
4. Replace flag arguments with two functions or an options object with named fields.
5. Pull out magic numbers and strings into named constants or config.
6. Make failures explicit: return a typed error or raise a specific exception; never return
   `null`/`-1` meaning "something went wrong".
7. Delete dead code and commented-out blocks (git has history).
8. Run tests after each step; keep cleanup commits separate from behaviour changes.

## Before / After (TypeScript)
```ts
// Before: flag argument, nesting, magic numbers, swallowed error
async function process(o: any, notify: boolean) {
  if (o) {
    if (o.items.length > 0) {
      try {
        const t = o.items.reduce((s: number, i: any) => s + i.p * i.q, 0);
        if (t > 10000) o.status = 3; else o.status = 2;
        await save(o);
        if (notify) await mail(o.email, "ok");
      } catch (e) { console.log(e); }
    }
  }
}
```
```ts
// After: one job per function, guard clauses, named rules, failures propagate
const MANUAL_REVIEW_THRESHOLD_CENTS = 10_000;

function orderTotalCents(order: Order): number {
  return order.items.reduce((sum, item) => sum + item.priceCents * item.quantity, 0);
}

export async function submitOrder(order: Order): Promise<Order> {
  if (order.items.length === 0) throw new EmptyOrderError(order.id);

  const status = orderTotalCents(order) > MANUAL_REVIEW_THRESHOLD_CENTS ? "needs_review" : "accepted";
  return saveOrder({ ...order, status });
}

// Caller decides about notification — no boolean flag inside submitOrder
const saved = await submitOrder(order);
await sendOrderConfirmation(saved);
```

## Comments That Earn Their Place
```python
# Bad: restates the code
i += 1  # increment i

# Good: explains a constraint the code cannot show
# Stripe retries webhooks for up to 3 days; keep processed ids at least that long.
PROCESSED_EVENT_TTL = timedelta(days=4)

# Good: documents a deliberate oddity
# Sorting is stable here on purpose: finance exports rely on insertion order for ties.
rows.sort(key=lambda r: r.posted_at)
```
- Public APIs get docstrings/JSDoc describing contract, units and errors raised.
- A `# HACK`/`// NOTE` must say why and when it can be removed, with a ticket link.

## Error Handling at Small Scale
- Catch only what you can handle here; let the rest propagate to a boundary that logs once.
- Never `catch (e) {}` or `except Exception: pass`. If ignoring is correct, say why in a comment and narrow the type.
- Add context when re-raising (`raise PaymentFailed(order_id) from err`), don't log-and-rethrow at every layer.
- Validate at the boundary (parse, don't validate repeatedly); inside, trust typed values.

## Rules
- One function, one job, one level of abstraction.
- Prefer pure functions and immutable data; isolate I/O at the edges.
- No boolean flag parameters that switch behaviour; no output parameters.
- Keep cleanups and behaviour changes in separate commits.
- Follow the project's formatter and linter instead of personal style (`prettier`, `biome-toolchain`, `eslint-config`).
- Optimise for the reader; clever one-liners that need a comment to decode are not clean.

## Common Mistakes
- **Extracting into dozens of one-line functions**: the reader jumps around to follow a trivial flow. Inline helpers that don't name a concept.
- **Premature DRY**: merging two flows that later diverge, then adding flags. Duplicate until the pattern is clear.
- **Comment rot**: comments describing old behaviour. Update or delete them in the same change.
- **Cleaning code you are not changing** in a feature PR: noisy diffs and risky reviews. Clean the code on your path.
- **Rewriting instead of refactoring**: big-bang rewrites lose edge-case behaviour; take small, tested steps (`refactoring`).
- **Treating rules as metrics**: chasing line counts or cyclomatic thresholds instead of readability.

## Verify
- Tests pass before and after each cleanup step, with no test changes for pure refactors.
- Linter/formatter clean (`npx eslint .`, `ruff check`, `go vet`, or the project's command).
- The function can be described in one sentence and tested without mocking unrelated concerns.
- A reviewer unfamiliar with the code can explain each changed function after one read.
- Diff check: cleanup commits contain no behaviour change; behaviour commits are small.
