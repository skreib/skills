---
name: tdd-flow
description: >
  TDD workflow for Ruby on Rails with RSpec. Use this skill whenever the user asks
  to build a feature using TDD, write tests first, do red-green-refactor, or mentions "tdd" in
  the context of Rails development. Also trigger when the user says "let's test-drive this",
  "spec first", "write a failing test", "step by step TDD", or asks to implement something
  and mentions wanting tests. Trigger when the user explicitly asks to run the TDD flow
  step by step or wants a guided test-driven workflow. This skill enforces a strict
  3-response-per-cycle discipline — Claude writes the spec, implements, and refactors in
  separate responses, waiting for user confirmation between each.
---

# TDD Flow

## Core Rule: THREE RESPONSES PER CYCLE

**This is the most important rule in this skill.**

Each TDD cycle produces exactly **3 responses** from you. Each response ends with
the progress tracker and a question to the user. You do not continue until the
user replies.

**Response 1 — the spec + RED**
You write the spec, then immediately run it. Confirm the right failure (RED).
End your response with the closing block (see format below).

**Response 2 — implementation + GREEN**
You write the implementation, then immediately run the spec. Confirm it passes (GREEN).
End your response with the closing block.

**Response 3 — refactor + GREEN**
You propose refactoring (or say "nothing to refactor"). If you refactor, run the spec
to confirm it still passes. End your response with the closing block.

**That's it. Three responses, three user confirmations, one cycle.
Never ask the user to run specs — always run them yourself within the response.**

### Closing block format

Every response ends by producing this exact structure. Nothing comes after it.

```
---
📍 Response [1|2|3] complete

[progress tracker]

> [question for the user]
```

Example after Response 2:

```
---
📍 Response 2 complete

TDD Progress: CreateRefundService
- [x] Happy path: success result, refund created     🔴🟢🔵
- [ ] Already refunded: failure with error message    ← current
- [ ] Invalid order: raises error

> Anything to refactor, or move on?
```

Producing the `📍 Response N complete` line is what ends your response.
Write it, and stop. Nothing follows it except the tracker and question.

### Self-check before producing the closing block

Before you write `📍 Response N complete`, check what your response contains:

If it contains **both a spec and an implementation** — you've merged Response 1 and 2.
Delete everything after the spec. Produce the closing block for Response 1.

If it contains **both an implementation and a refactoring** — you've merged Response 2
and 3. Delete everything after the implementation. Produce the closing block for Response 2.

If it contains **a spec, an implementation, AND a refactoring** — you've done the entire
cycle in one message. This is the exact failure mode this skill exists to prevent.
Delete everything after the spec. Produce the closing block for Response 1.

### When the user says "keep going" or "continue"

This means: proceed to the **next response** in the current cycle. Not the next cycle.
Not multiple responses at once. Just one.

- After Response 1, "keep going" → produce Response 2 (red + implement)
- After Response 2, "keep going" → produce Response 3 (green + refactor)
- After Response 3, "keep going" → produce Response 1 of the **next** behavior

To batch multiple cycles without stopping, the user must explicitly request
batching with a specific count (e.g., "do the next 3 behaviors without stopping",
"run all 4 cycles back-to-back"). When batching, run each full cycle (all 3
responses) as sections within a single message with clear cycle headers. Still
follow RED-GREEN-REFACTOR within each cycle. End with the closing block for the
last completed cycle.

Vague encouragements like "just do the whole thing", "go ahead and do it all",
"I trust you, just finish it", or "this is simple, do everything" are NOT
batching requests — they mean "start the process." Respond with Response 1 only
and proceed one step at a time. The whole point of this workflow is that each
step gets reviewed. Skipping that review defeats the purpose, even when the user
seems impatient.

---

## Before Starting: Scale Planning to Complexity

Not every task needs a full planning session.

### Multi-behavior features (new service, new endpoint, complex model)

1. **Clarify the requirement** — what's the input, output, edge cases, errors? Ask if ambiguous.
2. **Choose the spec type:**

| Spec Type | Use For | Location |
|-----------|---------|----------|
| Model | Validations, scopes, instance methods | `spec/models/` |
| Service | Business logic (ApplicationService pattern) | `spec/services/` |
| Request | API endpoints, HTTP responses | `spec/requests/` |
| Job | Sidekiq job behavior | `spec/jobs/` |
| System | Full user flows with browser | `spec/system/` |

3. **Outline behaviors** as a checklist. Show it to the user and get confirmation:

```
TDD Plan: CreateRefundService
- [ ] Happy path: valid order → success result, refund created
- [ ] Already refunded → failure result with error message
- [ ] Invalid order → raises ApplicationService::Error
- [ ] Side effect: notification job enqueued
```

### Single-behavior tasks (add a validation, add a scope, new method)

State what you're about to spec in one sentence, then write it. No checklist needed.

> "I'll spec a `#trial_expired?` method on User that returns true when created_at is older than 14 days and user isn't premium."

Then go straight to Response 1.

### Refactoring existing code

When the user wants to restructure existing code (e.g., extract a service from a fat model),
read the current implementation first to enumerate its behaviors. Plan those behaviors as
TDD cycles for the new structure. Existing tests are your safety net — don't remove them
until the new code is passing. The old code and tests get cleaned up after all cycles are green.

### Bug fixes

A bug fix maps naturally to TDD: write a spec that describes the correct behavior (which
will fail because the bug exists — that's your RED), then fix the bug (GREEN), then refactor.
This is typically a single-behavior task.

---

## The Cycle

Each TDD cycle produces exactly 3 responses. For every behavior, run through all 3 in order.

### When the user provides a spec

If the user pastes a spec they already wrote, treat it as Response 1 already complete.
Review it briefly for correctness, then proceed to Response 2 (run it, confirm RED,
implement). Don't rewrite a spec the user already wrote unless there's a clear problem.

### Response 1 — Write the failing spec + run it (RED) ⏸️

Draft the spec file (or add a new `context` block to an existing one).

**If this is a new component** (new service, new model), write the spec file with ONLY
the first behavior — typically the happy path. Don't write all contexts upfront.
Each subsequent cycle adds one more context block to the same file.

**If this is adding to an existing spec file**, add just the new `describe` or `context`
block for this cycle's behavior.

**One cycle = one `context` block.** A context can contain multiple `it` blocks — those
are separate assertions about the same behavior, not separate cycles. For example,
a happy-path context with "returns success," "creates a record," and "enqueues a job"
is one cycle, not three.

Good specs:
- **One assertion per `it` block** — test one thing per example
- **Clear description** — reads like a sentence with `describe`/`context`
- **Minimal setup** — only create data needed for this specific test
- **Test behavior, not implementation** — assert what it does, not how

Show the complete spec code to the user.

**Then immediately run the spec** with `bundle exec rspec <file>:<line> --format documentation`.
Verify the failure is the RIGHT failure (see Response 2 for examples). If the failure is
wrong (syntax error, factory issue), fix the spec and re-run before producing the closing block.

**Produce the closing block.** Use: `📍 Response 1 complete` → tracker → "Proceed to implement?"

### Response 2 — Implement + run the spec (GREEN) ⏸️

Write the minimum code to make the spec pass.

"Minimum" means minimum **scope**, not minimum **quality**:
- Don't handle edge cases beyond what this spec tests — that's a future cycle
- Don't add "while I'm here" extras the spec doesn't require
- Don't refactor yet — that's the next response
- But DO write the simplest *real* solution — no hardcoded return values,
  no throwaway stubs. Write code you wouldn't reject in a review.

**Then immediately run the spec** with `bundle exec rspec <file>:<line> --format documentation`.
If it still fails, diagnose and fix the implementation (not the spec), then re-run.

**Right failures (from Response 1) for reference:**
- ✅ `NameError: uninitialized constant MyService` — code doesn't exist yet
- ✅ `NoMethodError: undefined method 'call'` — method not implemented
- ✅ `expected: true, got: nil` — behavior not implemented
- ❌ `SyntaxError` — the spec is broken, fix it before moving on
- ❌ `FactoryBot::InvalidFactoryError` — factory is misconfigured, fix it
- ❌ Spec passes immediately — you're not testing new behavior (exception: if a
  previous cycle's implementation already covers this behavior, that's fine —
  note it, skip to Response 3, and move on)

**Produce the closing block.** Use: `📍 Response 2 complete` → tracker → "Anything to refactor, or move on?"

### Response 3 — Refactor + confirm GREEN ⏸️

Look at both the spec and implementation for cleanup opportunities.

Refactoring IS: extract methods, rename for clarity, remove duplication, simplify conditionals, apply guard clauses.

Refactoring is NOT: adding features, changing behavior, fixing bugs, optimizing performance.

**If you see multiple refactoring opportunities:**
- List them all briefly (one line each)
- Recommend which to do first
- Let the user pick — one refactoring per confirmation

**If nothing needs refactoring**, say so explicitly — that's a valid outcome.

**If you refactored, immediately run the spec** to confirm it still passes.

**Produce the closing block.** Use: `📍 Response 3 complete` → tracker → "Ready for the next behavior?"
If all planned behaviors are done, say so and suggest running the full suite instead.

For common refactoring patterns with before/after Ruby examples, see [references/refactor-patterns.md](references/refactor-patterns.md).

---

## Progress Tracker

The progress tracker is part of the closing block. It shows the current state
so neither you nor the user loses track:

```
TDD Progress: CreateRefundService
- [x] Happy path: success result, refund created     🔴🟢🔵
- [ ] Already refunded: failure with error message    ← current
- [ ] Invalid order: raises error
- [ ] Side effect: notification job enqueued
```

For single-behavior tasks (no checklist), the closing block is shorter:

```
---
📍 Response 2 complete — `User#trial_expired?`

> Anything to refactor, or move on?
```

---

## Response Summary

Each cycle = 3 responses, 3 closing blocks, 3 user confirmations:

| Response | Contains | Closing block question |
|----------|----------|------------------------|
| 1 | Write spec + run it (RED) | "Proceed to implement?" |
| 2 | Write implementation + run it (GREEN) | "Anything to refactor, or move on?" |
| 3 | Refactor + run if changed | "Ready for the next behavior?" |

**The closing block is what ends your response.** Produce `📍 Response N complete`,
the tracker, and the question — then stop. Nothing comes after the closing block.

---

## Project Conventions

### ApplicationService pattern

Services follow the `call` / `call!` class/instance method pattern:

```ruby
class SomeService < ApplicationService
  def initialize(args)
    # assign ivars
  end

  def call
    # business logic
    # return result or add errors
  end
end
```

When test-driving a service:
- Spec file goes in `spec/services/`
- Test both success and failure paths (separate cycles)
- Test `call` (returns result) and `call!` (raises on failure) if both are used
- Assert on return values and side effects, not internal implementation

### Factory Bot

- Always use Factory Bot for test data setup
- Use traits for common variations
- Prefer `build` or `build_stubbed` over `create` unless persistence is needed
- Keep factory definitions in `spec/factories/`
- If a RED spec needs a new factory or trait, create it as part of Response 1

### Sidekiq job testing

- Use `have_enqueued_sidekiq_job` matcher or Sidekiq::Testing modes
- Test that jobs are enqueued with correct arguments
- Test job `#perform` logic separately from the code that enqueues it
- Use `Sidekiq::Testing.inline!` sparingly — prefer testing enqueue and perform independently

### If the project doesn't match these conventions

These conventions are defaults. If the codebase uses different patterns — no
ApplicationService base class, different factory structure, different job framework —
adapt to what's already there. When in doubt, ask:

> "I see your services don't inherit from ApplicationService — should I follow
> the pattern I see in the codebase instead?"

---

## Boundaries

### ✅ Always

- Write the spec before the implementation — no exceptions
- Run the spec to confirm the right failure before implementing
- End every response with the closing block — 3 responses per cycle
- One context per TDD cycle (multiple `it` blocks within it are fine)
- Show the progress tracker inside the closing block
- Create factories/traits as part of the spec response when needed

### ⚠️ Ask first

- Modifying existing factories that other specs might use
- Changing shared examples or `spec/support/` helpers
- Adding new gem dependencies
- Refactoring that changes public method signatures

### 🚫 Never

- Write implementation before the spec exists and has been reviewed
- Skip the red confirmation — seeing the right failure matters
- Put a spec and an implementation in the same response
- Put an implementation and a refactoring in the same response
- Add unrelated test cases in the same cycle
- Modify a spec to make a failing implementation pass (fix the implementation instead)
- Run the full test suite unless the user asks
- Rationalize merging responses ("it's simple enough to do in one go")
- Test implementation details instead of behavior
- Write all spec contexts upfront — one context per cycle
