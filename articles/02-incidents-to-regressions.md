# Turning Incidents into Regression Tests and Reusable Knowledge

An incident ends when the service recovers, but the lessons can disappear into a document nobody opens again. To reduce repeat failures, turn each relevant incident into an executable check, a searchable rule, or both. Preserve the condition that caused the failure and make it visible where decisions are made.

## 1. Reconstruct the smallest case

After recovery, record the observed behavior, expected behavior, impact, and sequence of events. Separate facts from hypotheses. Identify the inputs, prior state, and order of operations needed to reproduce the problem.

For example, a reservation is canceled twice and inventory increases twice. The minimal case is an active reservation, a cancellation, and a second cancellation request. Inventory should be restored once.

## 2. Choose where to keep the lesson

| Finding | Primary record | What it protects |
| --- | --- | --- |
| Reproducible business rule | Unit test | The rule in isolation |
| Failure between components | Integration test | The contract and shared state |
| User visible flow | End to end test | The complete journey |
| Operational decision or limitation | Knowledge base | Human action and its context |

Choose the smallest test that reliably reproduces the failure. If the problem depends on communication between services, a unit test alone may miss it. If the issue is not yet reproducible, retain the evidence and document what is needed to automate it.

## 3. Write a useful regression test

For the reservation example, start with 10 units and reserve 2. After reserving, 8 remain. After cancellation, 10 remain. After repeating the cancellation, the count should still be 10. Check the final state and, where relevant, the response to the second request.

When feasible, verify that the test fails on the defective version and passes with the fix. Use controlled data and avoid arbitrary waits. Add the test to the suite that runs when the affected component changes.

## 4. Build a searchable knowledge base

Each entry should include a symptom based title, date, component, impact, confirmed cause, resolution, and links to the change and test. Add signals that help identify a recurrence and recovery steps the team has validated. Name the owner and specify when to review the entry.

“Inventory increases when a reservation is canceled twice” is easier to search for than “Incident 42.” Link the entry to the test from the PR and the operational procedure. A new teammate can then find both the explanation and the check.

## 5. Close the loop

In the incident review, assign owners and dates to pending actions. Check that the regression test is integrated and the entry's links still work. If a test becomes flaky, investigate the cause before removing it. An ignored test no longer protects the behavior.

Some incidents do not warrant a new test. If the failure came from an operational decision or an external condition that is difficult to reproduce, document the decision criteria and improve the relevant procedure. Review entries as the system changes.

Progress means that, after a future change, the team can automatically detect a known failure or quickly find how to recognize and recover from it. Each incident should leave a concrete, traceable safeguard.
