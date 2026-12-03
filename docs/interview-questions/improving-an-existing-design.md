---
title: Tell me about a time you improved on someone else's design
sidebar_position: 3
---

# Tell me about a time you improved on someone else's design

**Also asked as:** "Tell me about a time you disagreed with a technical decision." "Have you ever had to change direction on a project?"

## What they're really asking

Can I challenge a decision respectfully, back it up with evidence, and leave things better without making it personal?

## My answer

> **Situation:** When I took over as technical lead on our settings engine, the design from the previous lead gave every node in the settings tree its own MongoDB collection. It worked for a small tree, but it wasn't going to last.
>
> **Action:** Rather than just saying "this is wrong", I wrote down the specific problems. Every node needed its own indexes. Auditing meant knowing collection names in advance. Aggregating across nodes meant joining collections, which MongoDB is bad at. MongoDB slows down with very large numbers of collections. And every migration had to run against every collection.
>
> I proposed a single collection, with one document per node and each setting recording which node its value came from. I walked the team through the trade-offs, including the new problems the redesign introduced, so we weren't swapping one set of problems for a set we hadn't looked at.
>
> **Result:** We consolidated to one collection. Migrations became a single operation, and auditing became a query instead of an investigation.
>
> **Lesson:** Make the case with concrete costs, not opinions. The original design wasn't a bad decision at the time. The system had simply outgrown it, and framing it that way kept the conversation about the system, not the person.

## Key points to hit

- I respected the original decision. It fit the system at the time.
- I listed concrete, measurable problems.
- I was upfront about the trade-offs of my own proposal.

## Follow-ups to expect

- **What if the team had disagreed?** I'd want to know what I'd missed. If we still disagreed, I'd timebox a spike or prototype and let the results decide.
- **What were the downsides of the new design?** Large documents per node, and more careful updates when a parent changes.

## Related

- Blog post: [Settings Engine](/blog/settings-engine)
- [What project are you most proud of?](./project-youre-most-proud-of.md)
