# [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) (Extends Chapter 10)

In Chapter 10, we bring everything together and turn our `TinyAgent` into a working Coding Agent with a command-line interface. Along the way, we build the core loop, memory, tools, and planning that converts an LLM into an agent.

But `TinyAgent` is only the starting point! How do open-source agent harnesses scale some of these ideas? And why does putting the exact same LLM inside different harnesses create different agents?

[A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) dives into the source code of four open-source harnesses through more than 30 custom visuals. We start from `TinyAgent` and explore four different harnesses:

* Pi -- minimal terminal coding
* OpenCode -- client-server architecture and subagents
* Hermes -- self-learning skills and persistent memory
* OpenClaw -- always-on multi-channel gateway and scheduled heartbeats

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"><img src="images/agent-harnesses-comparison.png" width="50%" alt="Comparing four open-source agent harnesses: pi, OpenCode, Hermes, and OpenClaw"></a>

We also compare how these frameworks handle things like context compaction, session storage, tool design, planning modes, multi-agent delegation, and more! Then, we map the complete anatomy of an agent harness back onto the concepts from the book.

<a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"><img src="images/agent-harnesses-anatomy.png" width="50%" alt="Complete anatomy of an agent harness mapping Interfaces, Multi-Agent, Memory, Tools, and Planning back onto the book"></a>

The book walks through building an educational harness from scratch in Python. This visual guide complements Chapter 10 by showing how those same foundations evolve in production coding agents and personal assistant harnesses.
