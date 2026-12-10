---
name: clean-code
description: >-
  Write, modify, refactor, or review code for readability and maintainability. Use for implementation work involving
  business logic, control flow, dependencies, or module boundaries, including new features, and for focused refactors
  or code-quality reviews. Skip formatting-only changes and simple explanations.
---

# Clean Code

Apply these rules from the start when implementing new features or modifying code, as well as during refactors and
code-quality reviews. An existing maintenance problem is not required.
Follow the user's requested scope: a review does not authorize edits. Preserve required behavior, public interfaces,
and the repository's established conventions unless the requested change calls for an adjustment.

## Approach

- Inspect relevant implementation, nearby tests, and established patterns before writing code. For new code, inspect
  its intended callers and integration points where they exist. Read more only when the result depends on it.
- Compare with the closest existing implementation before adding structure. Reuse its simpler patterns where they
  fit, but justify differences through actual behavior rather than copying every field or helper.
- Identify the behavior that must remain stable, including return values, ordering, mutation, failure contracts, and
  externally visible side effects where relevant. Inspect callers when those contracts are unclear.
- Make the smallest coherent implementation that satisfies the requested behavior. Do not refactor adjacent code
  without a present benefit.
- Prefer clear names, straightforward control flow, local code, and explicit side effects over cleverness or speculative
  abstractions.
- Treat principles as heuristics, not quotas. Avoid arbitrary limits on lines, parameters, functions, or classes.

## Simplicity (KISS)

Extra fields, state machines, configuration, abstractions and recovery paths need a current requirement, a concrete need
in the agreed plan, or a demonstrated maintenance problem; possible future usefulness is not enough. Prefer the smallest
coherent solution, not merely the fewest changed lines.

- Before adding persistent state, identify the requirement it serves, its current or planned writers and readers,
  and why existing data cannot supply it. Fields and contracts required by the agreed plan may be added before
  their consumers are implemented, including when those consumers belong to a later phase. This preparation does not
  authorize implementing behavior outside the requested scope.
- Keep one authoritative representation of each fact. Derive counts and summaries from retained records by default;
  store aggregates only for a demonstrated performance need or when the source records will be deleted. Avoid
  duplicating settings or tracking the same operational state in multiple places.
- Store original and normalized values separately only when preserving the original serves an explicit requirement.
- Add abstractions and configuration when current or planned callers or required variation need them. Avoid generic
  frameworks and speculative extension points outside the agreed plan.
- Keep recovery state needed to resolve real failure cases, such as a saved payload needed to reconcile an uncertain
  external write, even when a separate status field already exists.

## Code quality

- Keep each function or class focused on one coherent responsibility and keep related behavior together.
- Keep business rules with the code that owns them. Make dependencies explicit and avoid coupling unrelated policies.
- Share code when it represents the same rule and should change together. Keep similar code separate when it represents
  different policies. Prefer small duplication over an abstraction with unrelated modes or flags.
- Extract a helper when it clarifies a meaningful concept, centralizes a shared rule, or separates logic from I/O for
  useful testing. Keep abstractions at a consistent level.
- Make mutation, state changes, and I/O apparent at the appropriate boundary. Avoid hidden side effects.
- Follow the established error contract. Catch failures where meaningful recovery or useful context is possible. Avoid
  silent fallback, broad catches that hide defects, and changes to public failure behavior during a refactor.
- Use comments for non-obvious intent, constraints, or trade-offs. Improve the code instead of commenting on obvious
  mechanics.

## Naming

Names should have a clear, logical connection to their meaning. Name business operations by purpose and technical
components by responsibility. Readers familiar with the domain should understand names without reading the
implementation.

- Name workflow stages after the work performed. In an invoice workflow, `EXTRACT_INVOICE_DETAILS` explains the work;
  `MODEL` identifies only the tool used to do it.
- Name states after the condition that actually holds. After a payment request has been sent but its outcome is unknown,
  `UNCONFIRMED` describes it; `PAID` asserts an unverified outcome and `SENDING` implies ongoing transmission.
- Make counters identify what they count. In a report with several totals, `approved_invoice_count` is clearer than
  `complete`; a local `count` may suffice when only one collection is in scope.
- Make function names reflect their action and side effects. `save_customer` implies persistence; for a function that
  only mutates an in-memory customer, `update_customer_details` may be more accurate. Do not add I/O to justify a name.
- Make predicates describe the condition they actually test. If `is_cancelled` also matches expired and completed jobs,
  a name such as `should_stop_processing` may fit its callers. Do not narrow the condition merely to fit the old name.
- Preserve meaningful technical terminology: `model_id` identifies a model and `cache_key` identifies a cache key.
- Same responsibility, same module name; different names require a meaningful responsibility difference. Apply this
  within the project's conventions, not as a universal file layout across unrelated projects.

These examples illustrate reasoning, not mandatory replacements. Assess names using their domain, scope, callers, and
actual behavior. Prefer enough detail to distinguish the concept, not maximum verbosity, rigid templates, synonym churn,
or renaming already-clear identifiers. If meaning is uncertain, inspect the owning code and requirements rather than
guessing from the existing name.

For naming refactors, check affected callers, imports, tests, documentation, and external or persisted contracts. Handle
compatibility explicitly with the smallest appropriate migration or compatibility measure when needed; changing an
internal name need not change a serialized value or public field. Historical records may legitimately retain old names.
Preserve behavior unless a behavior change is separately authorized. Verify affected behavior and compatibility, not
just that the old spelling is absent.

## Python module docstrings

- Lead with a clear explanation for someone unfamiliar with the module: what it does and why it exists. Use familiar
  words and concrete actions; a compressed list of technical responsibilities is not enough.
- When useful, explain the flow in a short opening paragraph: what comes in, what the module does with it, and what
  comes out. For example: "Handle invoice submission requests. Validate the submitted data, call the invoice service,
  and return the result."
- When technical details are useful, put them after the introduction in a separate paragraph. Explain execution models,
  dependencies, boundaries or constraints only when they help readers understand how the module works.
- Keep simple modules brief. Do not repeat imports, list every function, restate obvious code, include temporary
  implementation-phase notes, or force the same template onto every file.
- Apply this guidance to new modules and modules substantially changed by the task. Keep docstrings accurate when
  behavior changes; do not rewrite unrelated files solely to update their docstrings.

## Verification

Test the main observable behavior and changed edge cases, not implementation details or incidental formatting. Preserve
or extend focused regression coverage when it directly protects the change. Run the narrowest useful verification and
required repository checks. Repeat or broaden checks only when changes, failures, or unresolved risks justify it, and
report material gaps.

Review the final diff for unnecessary indirection, duplicated policy, hidden side effects, and unrelated edits. Check
additions for fields with no current or planned use, derivable values, duplicate state and unnecessary layers. During
implementation, remove unnecessary additions within the authorized scope; tests alone do not justify added machinery.

For reviews, lead with the highest-impact evidence-based finding. Separate concrete correctness, compatibility, security,
performance, or maintenance risks from style preferences.
