---
title: "Abolish Abstractions"
slug: "abstractions"
date: 2026-12-19
---

Rewriting your app in Rust doesn’t magically make it fast. Try removing abstractions instead.

I have a side project. It grew organically over the years, but there was one part that was always really annoying. The indexer. It pulls billions of events from a public live data source and applies some function that produces my system’s state. The events are mostly immutable, except in a rare but important edge case where they can actually change. From the beginning, I used a framework that abstracted that complexity nicely, and I only needed to write a simple layer of business logic. Great developer experience, clean abstractions.

But it was slow. Not so slow that it required dramatic changes, but annoying enough to make operations harder than needed. Full reindexing took 35 minutes (with events already cached), and that’s after many rounds of optimizations. This meant that with every change to the indexer, the site became stale and felt broken. I added a sophisticated zero-downtime deployment setup that always felt like overkill for a side project.

When coding agents got good, I tried throwing tokens at the problem. “Rewrite it all in Rust.” But that barely moved the needle. The agents rewrote the business logic and then the framework, but the end-to-end runtime was in the same ballpark.

Then I reframed my ask. Instead of asking Codex to optimize the framework, I asked it to find the upper bound on performance, limited only by the laws of computer physics. `mmap` the data into RAM, [line it up](https://en.wikipedia.org/wiki/AoS_and_SoA) to make the most of the CPU cache, and use SIMD and other modern tricks.

The result? 4 seconds. 4 seconds instead of 35 minutes. That changed everything. I could drop the complexity of zero-downtime deployments and many layers of application caches. The cost? I no longer had a neat three-layer framework. All of it got compressed into a single pipeline, and when I need to change my logic, that pipeline has to change too. Conveniently, I’m no longer the one making those changes. Codex is perfectly content with the lack of elegant abstractions.

Abstractions make systems easier to understand. They come at a real cost. You can’t design a framework that’s database-agnostic and also lays out your data in RAM in a way that’s insanely fast.

Next time you are trying to optimize a system, start from first principles. What’s the theoretical upper limit? And walk back from that.

P.S. This also raises a question. What’s the future for [abstractions](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/)? We used abstractions to fit complex systems in our heads, but if AI can maintain them, is the cost still worth paying?