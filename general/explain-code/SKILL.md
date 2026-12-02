---
name: explain-code
description: Explain code, a project structure or a change to someone learning it. Use only when the user asks for an explanation, including in the same request as writing the code ("write it and explain how it works"). Explains top-down, starting with how the pieces connect, in plain informal language first and formal step-by-step detail only when needed.
---

# Explain code

The reader understands code faster once they know what each piece is for and how the pieces talk to each other. Start from the big picture and go down one level at a time.

Explain only when asked. When code is generated without a request for an explanation, a one-line summary of what changed is enough.

## Order
1. **The map.** Before any code, list the files or components. For each one:
   - Its responsibility, in one line.
   - What it receives and what it returns.
   - Who uses it.
   Then say which way the dependencies point (for example: the console and the tests depend on the core; the core depends on nothing).
2. **One real operation, end to end.** Walk through a single concrete case (for example: selling 3 units) from the user's action to the result, naming each call in order and the data that moves between pieces. Use concrete values, not placeholders.
3. **File by file, informal.** For each file, explain what it does in plain words. An analogy is welcome when it helps; say where it stops being accurate.
4. **Points worth reviewing.** Highlight the decisions that matter: validations, edge cases, error handling, why something is designed that way. Separate them from boilerplate the reader can skim.
5. **One check question** that the reader can answer only if they understood the key idea.

## Formal level
Switch to it only when the reader asks or the informal explanation did not land:
- Go line by line through the relevant part only.
- Name the concepts (polymorphism, encapsulation, dependency injection) and define each in one sentence.
- Trace execution with concrete values, step by step, showing how each variable changes.

## Rules
- Never start with line-by-line detail.
- At most 3 to 5 parts per level. Group the rest.
- Always say where a part fits in the map.
- Prefer short tables for comparisons and numbered steps for sequences.
- If a prerequisite concept is missing, explain it briefly before going on.
- Answer in the user's language, even if the code is in another one.

## Output template
```
## The map
| Piece | Responsibility | Receives | Returns | Used by |

## One operation, end to end
1. ...

## File by file
- `File`: plain-language explanation.

## Worth reviewing
- ...

## Check question
...
```
