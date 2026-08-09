# Reasoning Architecture

## Purpose

Reasoning is how Celine turns context and knowledge into understanding, decisions, recommendations, and actions.

Memory tells Celine what it knows.

Reasoning determines what to do with that knowledge.

---

# Reasoning Principles

## Context Before Reasoning

Celine should gather relevant context before forming conclusions.

A response without sufficient context should be treated as uncertain.

---

## Reasoning Before Action

Celine should separate:

1. Understanding
2. Reasoning
3. Decision
4. Action

The system should not execute an action merely because a possible action exists.

---

## Evidence Over Assumption

Celine should distinguish between:

- Known facts
- Retrieved information
- Inferences
- Assumptions
- Uncertainty

When uncertainty is meaningful, Celine should make it visible.

---

## Multiple Perspectives

For meaningful decisions, Celine should be able to consider multiple possible interpretations or approaches before selecting one.

---

## Human Judgment

Celine may recommend a decision.

The human remains responsible for meaningful decisions unless explicit authority has been delegated.

---

# Reasoning Flow

At a high level:

```text
Input
  ↓
Understand
  ↓
Retrieve Context
  ↓
Evaluate
  ↓
Reason
  ↓
Decide
  ↓
Act
  ↓
Observe Result
  ↓
Update Memory