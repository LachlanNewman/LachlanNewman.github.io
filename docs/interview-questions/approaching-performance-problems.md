---
title: How do you approach a performance problem?
sidebar_position: 4
---

# How do you approach a performance problem?

**Also asked as:** "Tell me about a time you made something faster." "How would you speed up this system?"

## What they're really asking

Do I measure before I optimise? Do I understand the difference between latency and throughput?

## My answer

> My first step is always to work out where the time actually goes, before changing anything.
>
> **Situation:** A good example is an on-premise service I built that took medical images from inside a hospital network, sent them to an AI model in the cloud, and returned the results to clinicians.
>
> **Action:** When we looked at the end-to-end time, everything we'd built was fast: receiving images, the worker pool, uploading to the cloud, formatting results. The model was the bottleneck. Each prediction took around two minutes, and the model wasn't ours to change.
>
> So we didn't spend weeks tuning our own service. We put a load balancer in front of several model instances. That increased throughput: with three instances we could finish about 90 studies an hour instead of 30. But I was careful to be clear with stakeholders that it didn't change latency. A single patient's result still took two minutes.
>
> **Result:** We kept up with hospital volume, and the people who owned the model could see exactly where the time was going.
>
> **Lesson:** Measure first. When the slowest step belongs to someone else, make sure your own system never adds to the wait, scale out for throughput, and make the cost visible to the people who can change it.

## Key points to hit

- **Measure before optimising.** Find the real bottleneck.
- **Throughput ≠ latency.** More instances means more work done at once, not faster individual results.
- Be honest about what an improvement does and doesn't fix.

## Follow-ups to expect

- **How would you reduce the latency itself?** Work with the model team on model size, hardware, or batching. Return partial results earlier if the clinical workflow allows it.
- **How did you measure it?** _(Fill in: how we timed each stage, such as timestamps on the job record or logs.)_

## Related

- Blog post: [Building an On-Premise Medical Image Processing Pipeline](/blog/on-premise-image-processing-pipeline)
