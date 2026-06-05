# Intelligence Driven Design

**Preserve intent and test; loosen expression.**

Intelligence Driven Design is the practice of finding and removing overspecification from human and AI processes.

Overspecification occurs when a current or inherited expression unnecessarily limits the scope of expressions that might satisfy the defining tests.

Intelligence Driven Design is designed for systems that should improve as human and artificial intelligence improve.

## Why this exists

Many systems are built around the limitations of current actors.

A human process may be built around what a person can reliably remember, classify, route, approve, or enter into a form.

An AI process may be built around what today’s model can reliably do.

Those constraints may be reasonable at the time, but they can become obstacles as intelligence improves.

Intelligence Driven Design asks:

> Are we building around yesterday’s limitations of intelligence?

## Core idea

An intent opens a space of possible expressions.

Tests determine which expressions count as satisfactory.

Overspecification collapses the expression space too early.

The goal is not to remove all constraints. Tests are necessary. Constraints are necessary. The problem is unnecessary constraints that are mistaken for requirements.

## Central definition

**Overspecification** is any constraint that unnecessarily limits the scope of expressions that might pass the defining tests.

In other words:

> Overspecification happens when one current expression is mistaken for the intent itself.

## Key maxim

> Specify what must be true, not how intelligence must make it true.

Or, more compactly:

> Preserve intent and test; loosen expression.

## What Intelligence Driven Design is not

Intelligence Driven Design is not a method for building artifacts.

It does not prescribe how to write, code, meet, prompt, automate, or produce workflows.

It operates on existing or proposed artifacts, processes, prompts, workflows, and systems, asking whether they unnecessarily narrow the possibility space.

It is a discipline of loosening, not production.

## LLMs as primary participants

Intelligence Driven Design is meant for a world in which LLMs are primary participants.

A system that is overbuilt around today’s model limitations may prevent tomorrow’s models from finding better expressions.

For example, an AI workflow may require:

1. classify document
2. extract metadata
3. summarize
4. route to queue
5. generate response

That may be useful today. But the real intent may be:

> Ensure incoming documents are understood, routed, and acted on with traceable justification.

The defining tests may be:

- document type is identified
- relevant obligations are extracted
- responsible actor is identified
- proposed action cites evidence
- uncertain cases are escalated
- decision trace is preserved

If a future LLM can satisfy those tests differently, the fixed workflow should not prevent it.

## Degrees of freedom

Intelligence Driven Design explicitly protects degrees of freedom in the possibility space.

It does this by distinguishing:

- intent
- test
- current expression
- necessary constraint
- unnecessary constraint
- inherited method
- obsolete workaround

The expression space should remain as open as possible while the tests remain strong enough to evaluate success.

## Categories of overspecification

### Sequence overspecification

A process requires steps in a fixed order when the tests do not require that order.

### Form overspecification

A process requires a specific form or template when the tests only require certain evidence.

### Role overspecification

A process requires a named person or role when the tests only require qualified review or approval.

### Tool overspecification

A process requires a specific tool when the tests only require traceability, correctness, or communication.

### Workflow overspecification

A workflow is hard-coded when it could be dynamically composed from intent, context, and tests.

### Prompt overspecification

An AI process specifies exact wording, sequence, or intermediate reasoning when only the final tested result matters.

### Data overspecification

The system demands structured data entry when intelligence could extract structure from less formal artifacts.

### Artifact overspecification

The system requires a particular artifact type when multiple expressions could satisfy the same intent.

## Example: reimbursement

Overspecified process:

> Fill out this exact form, attach receipts in this exact format, choose a category manually, route to this manager, wait for approval, submit to accounting.

Intent:

> Reimburse legitimate expenses quickly while preserving auditability and budget control.

Tests:

- evidence of expense exists
- business purpose is stated
- policy is satisfied or exception approved
- budget/account is correct
- approval is recorded where required
- audit trace exists

Once the tests are separated from the current expression, many expressions become possible:

- email receipt ingestion
- natural-language explanation
- automatic category suggestion
- exception-only approval
- agent-generated audit record
- dynamic routing based on policy

The goal is not to make reimbursement vague. The goal is to make the tests precise while leaving expression open.

## Example: AI workflow

Overspecified agent process:

> Always classify, then summarize, then extract fields, then produce a draft.

Better framing:

Intent:

> Produce a reliable, evidence-backed response or action recommendation.

Tests:

- relevant facts are identified
- evidence is cited
- uncertainty is marked
- unsafe actions are escalated
- output matches policy
- trace is preserved

The model should be free to find better expressions as it improves, as long as the tests are satisfied.

## Relation to Affordance Driven Design

Affordance Driven Design reveals possible moves.

Intelligence Driven Design asks what overspecifications prevent those moves from being explored.

In short:

> ADD reveals blocked possibility. IDD removes unnecessary narrowing.

## Relation to Graph Driven Design

Graph Driven Design gives Intelligence Driven Design a durable substrate.

Without a graph, Intelligence Driven Design can be practiced as an analytic method.

With a graph, overspecification claims can be represented explicitly:

- this expression contains constraint C
- constraint C is not required by test T
- constraint C unnecessarily narrows expression space
- a relaxed expression should be tested

## Relation to the other design layers

Intelligence Driven Design is part of the broader Substrate Driven Design framework.

- [SubstrateDrivenDesign](https://github.com/kentyler/SubstrateDrivenDesign) defines the umbrella framework.
- [GraphDrivenDesign](https://github.com/kentyler/GraphDrivenDesign) makes artifacts legible as expressions of intent.
- [AffordanceDrivenDesign](https://github.com/kentyler/AffordanceDrivenDesign) interprets artifact constellations for possible moves.

Graph Driven Design makes artifacts legible.

Affordance Driven Design discovers possible moves.

Intelligence Driven Design keeps the expression space open so current and future intelligence can discover better expressions.

## Design maxim

> Do not specify the path unless the path is part of the test.

## Status

This repository is part of an emerging artifact-centered design framework for AI-native work. It is intended to support future examples, overspecification checklists, graph operations, agent design patterns, and test-centered practices.

## License

TBD.
