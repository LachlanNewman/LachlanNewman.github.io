---
title: Describe a trade-off you made
sidebar_position: 5
---

# Describe a trade-off you made

**Also asked as:** "Tell me about a time you chose the simpler option." "Why didn't you use a message queue?"

## What they're really asking

Do I choose tools based on the constraints I actually have, or on what's fashionable? Can I explain what I gave up?

## My answer

> **Situation:** I built a service that ran on servers inside hospital networks. It received medical images and processed them with a pool of workers. The obvious design was a message broker like RabbitMQ between the listener and the workers.
>
> **Action:** But we didn't control those servers. Hospital IT teams had to install, patch and support everything we shipped, so every extra component was a real cost. Instead, we used the database as the queue. Each incoming image became a row, and workers claimed jobs with a single atomic operation that selected a pending job and marked it in progress, so two workers could never take the same one.
>
> For the same reason we wrote the service in C# on .NET. Hospital servers were almost always Windows with .NET already installed, so IT teams already knew how to run it.
>
> **Result:** We got durability for free, because jobs survived restarts. We also got visibility, because we could query exactly what state every image was in. And there was one fewer thing to deploy.
>
> **What we gave up:** Polling a database doesn't scale like a real broker, and you have to get the claim logic exactly right. At the volume of a single hospital that was never a problem.
>
> **Lesson:** The right architecture depends on where it runs and who has to operate it.

## Key points to hit

- The deciding constraint was the **operating environment**, not technology preference.
- The atomic claim is what makes the database-as-queue pattern safe.
- Name what was given up, and why it didn't matter at this scale.

## Follow-ups to expect

- **How did you make the claim atomic?** One statement that both selects a pending job and marks it in progress, so a second worker polling at the same moment skips it. _(Check which database and locking approach we used before the interview.)_
- **When would you switch to a broker?** If volume outgrew polling, or if we needed fan-out to multiple consumers.

## Related

- Blog post: [Building an On-Premise Medical Image Processing Pipeline](/blog/on-premise-image-processing-pipeline)
