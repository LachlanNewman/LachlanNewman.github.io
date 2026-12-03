---
title: How do you handle changing requirements?
sidebar_position: 6
---

# How do you handle changing requirements?

**Also asked as:** "Tell me about a time the requirements kept moving." "How do you design for change?"

## What they're really asking

Do I get frustrated by change, or do I design so that change is cheap?

## My answer

> I try to work out which parts are going to change and design so those changes don't break anything.
>
> **Situation:** I worked on a step-by-step wizard that generated documents. While it was being built, content moved between steps almost every week. We'd named steps after their content, like `document_header_step`, and each step only sent and validated its own fields. So every time content moved, the names became wrong, and we had to ship a breaking backend change. Anyone with an old version of the front end open got stuck.
>
> **Action:** We changed three things. Steps became plain integers, so the step number said nothing about content. Every step sent all of the wizard's content, not just its own part, so old and new clients sent the same payload. And every step became skippable, with validation moved to a single review step at the end. For removed steps, the backend clamps the step number, so an old client asking for step 5 of a 4-step wizard lands on review.
>
> **Result:** Moving content between steps became a front-end-only change. We stopped shipping coordinated breaking changes, and old clients kept working.
>
> **Lesson:** When something is going to keep changing, don't encode it in names or contracts. Push the knowledge that changes into one place.

## Key points to hit

- I found the root cause: content was coupled to steps.
- Backwards compatibility with old clients was the real problem.
- Be upfront about the trade-offs: bigger payloads, errors shown later, and the review step has to know where each field lives.

## Follow-ups to expect

- **How did you handle users who were part way through when a step was removed?** We migrate on write in SQL or migrate on read in MongoDB, clamping the stored step. For a removed middle step, version the layout.
- **Wouldn't users prefer errors on each step?** Yes, so we show client-side hints on each step without blocking progress.

## Related

- Blog post: [Designing Wizard Steps That Survive Change](/blog/wizard-step-design)
