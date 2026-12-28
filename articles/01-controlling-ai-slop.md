# How to Control AI Slop Before Deployment

A pull request can look polished, pass the linter, and still break an everyday task. AI generated code speeds up writing, but it can also introduce assumptions nobody has checked. I use *AI slop* to describe output that looks finished while falling short of the clarity, precision, or behavior the project needs.

The goal is to require evidence that each change solves a specific problem and preserves expected behavior.

## 1. Review the purpose before the diff

Every PR should explain what changes, why, and how to observe the result. If the description says “improve orders,” ask for an example. What happens today, and what should happen after the change? That difference guides the review.

Look closely at changes that mix a small feature with sweeping renames, new abstractions, or unexplained dependencies. Split the work when possible. A small diff makes it easier to follow the data and spot unexpected behavior.

## 2. Review behavior

Read the main flow first, then examine its boundaries.

- Which inputs are valid? What happens with empty lists, missing values, and boundary dates?
- What state changes? What happens if an operation fails halfway through or runs twice?
- Do existing consumers remain compatible?
- Do names and comments describe what the code actually does?

A second model can suggest questions or edge cases. Treat its observations as hypotheses. Ask each finding to identify a line, a reproducible scenario, and the expected result. The reviewer makes the decision using evidence.

## 3. Turn suspicions into examples

Suppose a function applies a 10% discount to orders of at least €100. An implementation uses `total > 100` even though the requirement says “at least.” A typical €120 order works, while a €100 order fails.

Examples make the boundary explicit.

| Total | Expected discount |
| --- | --- |
| €99 | €0 |
| €100 | €10 |
| €101 | €10.10 |

The €100 case distinguishes the two interpretations. Add an automated test for that result and confirm it fails with the previous implementation. For monetary calculations, use the project's representation and rounding rules.

## 4. Prepare for deployment

Before deploying, check that relevant tests cover the change and that failures have been resolved or explicitly accounted for. Exercise the affected flow in a representative environment, including empty states and errors users can see.

If the change affects persistent data, agree on how to return to a compatible version and what to do with data already written. Define an observable success signal, such as the rate of completed orders, and who will monitor it after deployment. For changes with greater impact, limit initial exposure when the system supports it.

## A rule for the team

A PR is ready when someone can explain the change, show a case that justifies it, and describe how to detect a regression. If generated code is hard to explain, simplify it before merging. Measure useful speed partly by the time saved fixing errors later.
