---
title: What project are you most proud of?
sidebar_position: 2
---

# What project are you most proud of?

**Also asked as:** "Tell me about a technically challenging project." "Walk me through something you built end to end."

## What they're really asking

Can I explain a real system clearly, own the decisions in it, and talk about the trade-offs I made?

## My answer

> **Situation:** When I moved from senior engineer to technical lead at an AI medical imaging company, one of my first big pieces of work was a central configuration engine. It controlled how our medical devices and AI models behaved for every customer.
>
> It had three main requirements. Settings had to cascade down a tree, from global to region to organisation, with any level able to override its parent. Settings could also change depending on context. In an emergency workflow, for example, we might only show critical findings. And reads had to be fast, because settings were resolved on every request in a clinical workflow.
>
> **Action:** The key decision was to resolve inheritance when settings are written, not when they're read. When a setting changes, the engine works out the final value for every affected node and stores it. A read is then a single lookup with no tree walking. Settings change rarely, so the extra work on writes didn't matter.
>
> I also replaced the original storage design, which gave every node its own MongoDB collection. That caused index sprawl, made auditing hard, and meant every migration ran against every collection. We moved to a single collection, and each setting recorded which node its value came from.
>
> **Result:** Reads stayed fast however deep the tree grew, and it became easy to answer "why does this customer have this value?", which matters a lot in a regulated medical setting.
>
> **Lesson:** Look at the read/write ratio before choosing where to do the work. Moving the cost to the rare operation made everything else simple.

## Key points to hit

- Inheritance is resolved **on write**, so reads are a plain lookup.
- Read-heavy, write-rare workload: that's what justifies the design.
- Storing `derived_from` made every value traceable.
- I inherited a design and improved it. This also covers the [improving an existing design](./improving-an-existing-design.md) question.

## Follow-ups to expect

- **What happens when a parent setting changes?** Every descendant that doesn't override it is recalculated and rewritten. That's more expensive, but it's rare.
- **Why not cache the resolved values instead?** Caching brings invalidation problems. Writing the resolved value means the database is the single source of truth.
- **How would this scale to many more nodes?** Write fan-out grows with the size of the subtree. If writes got hot, I'd batch or queue the recalculation.

## Related

- Blog post: [Settings Engine](/blog/settings-engine)
