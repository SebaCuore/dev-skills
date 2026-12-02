---
name: write-tests
description: Write or review unit tests in any language. Use when adding tests, building a feature test-first, reviewing tests written by someone else or by an agent, or when a failing test tempts you to change it. Enforces Arrange-Act-Assert, one rule per test, edge cases, deterministic tests, exact expected values and never weakening a test to make it pass.
---

# Write tests

Tests are the specification of the code. A test is only useful if it can fail when the code is wrong.

## Workflow
1. **List the rules** the code must follow, in plain words, before writing any test. Example: "selling more than the stock is rejected and the stock does not change".
2. **Write one test per rule**, including the edge cases below.
3. **Run the tests before the implementation exists** and confirm they fail for the expected reason.
4. **Implement** the smallest code that makes them pass.
5. **Run all tests** again. Report the results to the user.

## Naming
Use `Method_Scenario_ExpectedResult`, so a failing test names the broken rule:
- `Sell_MoreThanStock_ThrowsAndKeepsStock`
- `Remove_UnknownName_ReturnsFalse`

Never use names like `Test1` or `SellTest`.

## Structure
Every test has three blocks, separated by a blank line:
1. **Arrange:** create the objects and data.
2. **Act:** call the one behavior under test.
3. **Assert:** check the result.

Use a parameterized test when the same rule must hold for several inputs (0 and -1, empty and whitespace).

## Edge cases to cover
For every input and rule, consider:
- Zero, negative numbers and the exact boundary value (`<` versus `<=`).
- Empty strings, whitespace-only strings and `null`.
- Empty collections, one element and many elements.
- Duplicates, including different letter case.
- Dates exactly on the limit, one day before and one day after.
- **State after a failure:** when an operation is rejected, assert that nothing changed.

## Assertions
- Assert **exact values computed by hand**: `Equal(15, stock)`, not `True(stock > 0)`.
- Avoid assertions that are always true for a created object: `NotNull(product)`, `Count > 0`, `NotEmpty`.
- When an exception is expected, assert its **exact type**, then assert the state did not change.
- If the test name promises two things ("returns false and keeps the item"), assert both.

## Determinism
A test must give the same result every time, on any machine:
- Never read the real clock, random numbers, the network or the file system inside a rule. Pass the date or value as a parameter and use a fixed value in tests.
- Each test creates its own data. Tests never depend on order or on each other.

## When a test fails
1. Decide which one is wrong: **the code or the test**. Re-read the rule.
2. If the code is wrong, fix the code.
3. **Never change an expected value, delete an assertion or skip a test just to make it pass.** If the test itself is wrong, stop, tell the user which rule the test misread and why, and change it only after explaining.

## Reviewing tests
For each test, ask: **"Can this test fail?"**
Break the code mentally: remove the line the test claims to verify. If the test would still pass, it tests nothing. Also check:
- There is at least one assertion, and it checks the behavior in the name.
- Edge cases are covered, not only the happy path.
- No dependency on the clock, randomness or test order.
- No `catch` blocks that swallow exceptions inside a test.

## Report to the user
After writing or reviewing tests, list:
- The rules covered, one line each.
- The edge cases covered.
- What is deliberately not tested, and why.
