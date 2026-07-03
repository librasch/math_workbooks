# Architecture

The project separates educational logic from rendering.

                YAML specifications

                        │

                        ▼

            Python Exercise Generator

                        │

                        ▼

             Internal Validation Engine

                        │

                        ▼

                 Structured JSON

                        │

          ┌─────────────┴─────────────┐

          ▼                           ▼

     DOCX Renderer               PDF Renderer


## Educational Layer

Defines:

- curriculum
- progression
- skills
- repetition
- learner profile

No rendering.

---

## Generation Layer

Creates:

- arithmetic
- word problems
- puzzles

Everything deterministic.

---

## Validation Layer

Ensures:

- arithmetic correctness
- no duplicate exercises
- whole-number divisions
- difficulty limits

---

## Rendering Layer

Responsible only for presentation.

No educational logic.

---

## LLM Responsibilities

The LLM assists with:

- stories
- missions
- rewards
- educational review
- wording

The LLM does not generate trusted arithmetic.