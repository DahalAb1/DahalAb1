# Abhinesh Dahal

CS & Applied Mathematics at Texas State University. I like getting underneath the abstractions: how servers agree, where latency comes from, and how software recovers when things break.

Seeking a **Summer 2027 software engineering internship**.

[LinkedIn](https://linkedin.com/in/abhinesh-dahal) · [Email](mailto:ab.dahal85@gmail.com)

## Projects

**[raft-kv](https://github.com/DahalAb1/raft-kv)** · Go<br>
A replicated key/value store that keeps working when servers crash, with leader election, crash persistence, and snapshots. Replacing timer-based waits with event-driven replication cut sequential write latency from **222 ms to about 30 ms**.

**[Try the interactive Raft demo →](https://dahalab1.github.io/raft-demo/)** · [How I built and debugged it](https://github.com/DahalAb1/raft-kv/blob/main/docs/build-story.md)

<p>
<a href="https://dahalab1.github.io/raft-demo/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/consensus-static-dark.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/consensus-static-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/consensus-dark.svg">
    <img src="assets/consensus-light.svg" width="400" alt="Illustrated four-server Raft election: A goes offline, B receives votes from C and D, and B becomes leader with three of four votes. Open the interactive demo.">
  </picture>
</a>
</p>

**[Redis-style server](https://github.com/DahalAb1/Redis)** · C++<br>
An in-memory key-value server on raw TCP sockets that sustains about **110,000 requests/sec across 5,000 connections on one thread**, using non-blocking I/O and a `poll()` event loop.

Its hash table resizes a little at a time, which kept the slowest insert under 1 ms at 4 million keys. [Benchmarks, methodology, and limits →](https://github.com/DahalAb1/Redis/tree/main/bench)

<p>
<a href="https://github.com/DahalAb1/Redis">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/resize-static-dark.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/resize-static-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/resize-dark.svg">
    <img src="assets/resize-light.svg" width="400" alt="Redis-style server: GET city passes through the event loop, finds Austin in memory, and returns it to the client.">
  </picture>
</a>
</p>

**[SansCue](https://github.com/DahalAb1/SansCue)** · Rust / TypeScript<br>
Co-built a communication platform that turns live conversational context into audience check-ins and private Q&A, with moderator review. **[Watch demo →](https://youtu.be/OSyNFKMg9XY?si=keWO3_wHtXzelL29)**

<p>
<a href="https://github.com/DahalAb1/SansCue">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/sanscue-static-dark.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/sanscue-static-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/sanscue-dark.svg">
    <img src="assets/sanscue-light.svg" width="400" alt="SansCue feedback loop: speaker context informs an AI check-in draft, a moderator reviews and publishes it, and audience clarity feedback returns to the speaker.">
  </picture>
</a>
</p>

[All repositories →](https://github.com/DahalAb1?tab=repositories)

## What I'm working on

Undergraduate research on high-performance data compression in C++, where I'm adding half-precision (FP16) support to a lossy quantizer.

I'm most interested in distributed systems, database internals, and making code run fast. I learn by building the pieces, testing edge cases, and explaining what I find.

Recent work spans **C++, Go, Rust, Python, and TypeScript**.
