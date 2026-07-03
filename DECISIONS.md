# Architectural Decisions

## ADR-001

Python generates all arithmetic.

Reason

Mathematical correctness must be deterministic.

---

## ADR-002

The LLM generates story elements only.

Reason

Creativity is beneficial.
Arithmetic is not delegated to the LLM.

---

## ADR-003

Educational content is separated from rendering.

Reason

Allows multiple output formats.

---

## ADR-004

Configuration is stored in YAML.

Reason

Easy to edit and version control.

---

## ADR-005

Rendering starts only after content validation.

Reason

Keeps educational quality independent from layout.

---

## ADR-006

Week 1 is the minimum viable product.

Reason

Obtain educational feedback before scaling.

---

## ADR-007

Game mechanics support motivation but never replace educational goals.

Reason

Learning remains the primary objective.