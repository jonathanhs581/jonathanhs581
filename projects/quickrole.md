[← Jonathan’s profile](https://github.com/jonathanhs581)　 / 　[Eventix →](eventix.md)

<img src="../assets/quickrole.svg" width="260" alt="QuickRole">

# QuickRole

**Recruitment platform · Purwadhika final project · Team of three · In development**

I built the skill assessment flow and integrated subscription payments with Midtrans.

## When should the new plan take effect?

Imagine a subscriber on Plan A who chooses Plan B. Starting checkout tells us which plan they want. The backend still needs to verify that they paid for it.

| What happens | Which plan should be active? |
| --- | --- |
| The subscriber chooses Plan B | Plan A |
| The payment is pending | Plan A |
| The subscriber leaves checkout without paying | Plan A |
| The backend verifies payment for Plan B | Plan B |

The key decision was to keep the current subscription in place while the new payment is pending. That lets someone leave checkout without losing their existing access.

## Skill assessments

I also implemented assessments from setup to results. One design question was **when to lock the assessment rules**. If the passing score changes after someone starts a test, two candidates can face different standards for the same assessment.

A useful test is to try editing the passing score before and after the first candidate starts. The second edit should leave the original score in place.

---

These are my contributions to a team project. The source repository is private.
