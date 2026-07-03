# Math Adventure Workbook Generator

Generate high-quality printable mathematics workbooks for primary school children.

## Vision

This project creates engaging, game-inspired mathematics workbooks that combine:

- deterministic arithmetic generation
- adaptive skill progression
- educational best practices
- AI-assisted storytelling
- professional printable layouts

The first target is a six-week summer workbook for an 8-year-old child transitioning from the end of Dutch Groep 4 towards Groep 5.

The workbook is inspired by exploration games (Minecraft-like atmosphere) while remaining completely original.

---

## Goals

The generator should:

- generate mathematically correct exercises
- progressively increase difficulty
- reinforce weak skills through repetition
- remain enjoyable through story progression
- export printable DOCX and PDF workbooks

---

## Version 1

Scope:

- Week 1
- DOCX export
- 2 worksheet days per A4 page
- no printed answer key
- internally validated arithmetic

---

## Repository Structure

specs/
Educational specifications

src/
Python source code

tests/
Unit tests

outputs/
Generated workbooks

assets/
Images, icons and visual resources

---

## Development Philosophy

Python generates and validates all mathematics.

The LLM supports:

- story generation
- missions
- puzzles
- educational design
- workbook review

The LLM never becomes the source of truth for arithmetic.