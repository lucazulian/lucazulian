### 👋 Ciao!

I'm Luca Zulian, a Senior Backend Engineer with over 20 years of experience building scalable, reliable, and high-availability distributed systems. I specialise in Elixir, Phoenix, PostgreSQL, and TypeScript, working across the backend stack to deliver clean, maintainable solutions. Lately I've also been integrating AI and large language models (LLMs) into production applications, building intelligent features and agentic systems.

I also build my own developer tools from scratch in C: [**Wye**](https://github.com/lucazulian/wye), a code editor, [**Rev**](https://github.com/lucazulian/rev), a GitHub inbox and code review app, and [**Nex**](https://github.com/lucazulian/nex), a network traffic monitor.

I'm passionate about functional programming, distributed systems, and exploring the foundations of computation through compilers, type theory, and formal methods.


### 🛠️ Featured Projects

Three handmade, open-source tools (GPL-3.0) I use every day. All are written in C, with no framework underneath; Wye and Rev share the same engine.

#### <a href="https://github.com/lucazulian/wye"><img src="https://github.com/lucazulian/wye/raw/main/documentation/logo/fiume.svg" alt="Wye logo" height="28" align="top"></a> [Wye](https://github.com/lucazulian/wye) · a fast, handmade code editor in C

A code editor written from scratch in C11, with real-time collaboration designed in from the first line: the text buffer is a CRDT, and every edit is a serializable operation.

- **Editor:** multiple cursors, split panes and tabs, project search and replace in one editable tab
- **Languages:** tree-sitter highlighting for 60+ languages, plus language servers that Wye downloads by itself
- **Workspace:** terminal, git, debugger (DAP), PostgreSQL data sources with query plans, HTTP client, Docker containers
- **AI:** an agent that follows the project's rules file and proposes multi-file changes reviewed hunk by hunk, with MCP servers and edit predictions from a local model

#### <a href="https://github.com/lucazulian/rev"><img src="https://github.com/lucazulian/rev/raw/main/assets/logo.svg" alt="Rev logo" height="28" align="top"></a> [Rev](https://github.com/lucazulian/rev) · a fast, handmade GitHub inbox and code review app in C

A desktop app for working through GitHub notifications, pull requests and issues, and for reviewing local changes before they become a pull request.

- **Inbox:** notifications kept locally and grouped by rules, with Done and Later actions
- **Code review:** per-hunk "reviewed" marking, draft line comments, full-file view with blame and history
- **Local review:** `rev review` shows a branch against any base, with comments kept on your machine
- **AI:** coding agents can wait for your comments, reply, and request a review; the agent panel works with Anthropic, a local Ollama server, or external agents, and posts nothing until you submit

Try it without a GitHub account: `make demo`.

#### <a href="https://github.com/lucazulian/nex"><img src="https://github.com/lucazulian/nex/raw/main/documentation/logo/nex.svg" alt="Nex logo" height="28" align="top"></a> [Nex](https://github.com/lucazulian/nex) · a fast, handmade network traffic monitor in C

A network traffic monitor written from scratch in C11: what goes in and out of the machine, who it talks to and over which services, as it happens.

- **Sources:** live capture on an adapter (BPF on macOS, packet sockets on Linux, no capture library), pcap and pcapng files, with pcap-style filters checked as you type
- **Overview and Inspect:** totals and charts in and out, the busiest hosts and services, every connection sortable and searchable, with its packets as they pass
- **Payloads:** hex dumps, DNS, HTTP, TLS and QUIC read in clear, TCP and UDP conversations put back together
- **Hosts and alerts:** reverse DNS, countries and networks from MaxMind DB files, favorites, a blacklist, and notifications over rate thresholds
- **Telemetry:** Nex measures its own input latency, frame times, CPU and memory, and nothing leaves the machine

Try it without capture privileges: `nex --demo`.


### 💖 Sponsor

Wye, Rev and Nex are free software, built and maintained in my spare time. If they save you time, consider [sponsoring their development](https://github.com/sponsors/lucazulian).

Sponsorship goes toward prebuilt releases, wider platform support and faster fixes.


### 💼 Technical Focus

**Current Stack:** Elixir, Phoenix, PostgreSQL, TypeScript

**Systems & Tooling:** C11, CRDTs, tree-sitter, Language Server Protocol, Debug Adapter Protocol, packet capture (BPF, pcap)

**AI & LLM:** Anthropic Claude, LangChain, OpenClaw, OpenCode, RAG (Retrieval-Augmented Generation), Prompt Engineering, Agentic AI Systems, MCP

**Also Experienced With:** C#, Python, Haskell, Rust

**Exploring:** Haskell, Erlang, OCaml, Racket, Agda, Elm


### 🤖 AI & Agentic Systems

I've been working hands-on with large language models and agentic AI — integrating LLMs into production backends, designing multi-step autonomous agents, and building AI-powered product features. Key areas of focus:

- **Agentic AI:** designing systems where LLMs autonomously plan, reason, and execute multi-step workflows
- **LLM Integration:** embedding Anthropic Claude and other models directly into backend services via API
- **RAG (Retrieval-Augmented Generation):** building knowledge-grounded pipelines for accurate, context-aware responses
- **Prompt Engineering:** crafting structured prompts and chains for reliable, production-grade LLM behaviour
- **AI-powered features:** using AI to automate complex business logic and enhance user experiences
- **Human-in-the-loop tooling:** agent workflows in [Wye](https://github.com/lucazulian/wye) and [Rev](https://github.com/lucazulian/rev) where every change a model proposes is reviewed before it lands


### 🔬 What Excites Me

- Large Language Models (LLMs) & Agentic AI Systems
- Developer Tools & Handmade Software
- Programming Language Theory & Implementation
- Distributed Systems & Concurrency
- Formal Methods & Theorem Proving
- Robotics & Autonomous Systems
- Cryptography & Security
- Functional Programming Paradigms
- Machine Learning & AI Fundamentals


### 🌱 Currently Learning

Agentic AI systems, prompt engineering, RAG pipelines, cryptography, Racket, and diving deeper into AI/ML and linear algebra fundamentals.


### 🌍 Beyond Code

Based in Milan, Italy, I'm active in tech communities and meetups. When I'm not programming, you'll find me:
- Reading (philosophy, history, tech)
- Outdoors (walking, running, climbing, sailing)
- In the kitchen (making fresh pasta or baking bread)
- Practising meditation and yoga


### 📚 Books

Currently reading:
- [Introduction to Linear Algebra](https://math.mit.edu/~gs/linearalgebra/ila6/indexila6.html)
- [Mathematics for Machine Learning](https://mml-book.github.io/)
- [Python for Data Analysis](https://wesmckinney.com/book/)
- [Understanding Cryptography, Second Edition](https://www.cryptography-textbook.com/)
- [The Little Learner](https://www.thelittlelearner.com/)
- [How to Design Programs](https://htdp.org/)
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Programming in Lua](https://www.lua.org/pil/#4ed)
- [The Erlang Run-Time System](https://blog.stenmans.org/theBeamBook/)

Tech books I have read lately:
- [Programming Elixir 1.6](https://pragprog.com/titles/elixir16/programming-elixir-1-6/)
- [Programming Phoenix LiveView](https://pragprog.com/titles/liveview/programming-phoenix-liveview/)
- [Programming Phoenix 1.4](https://pragprog.com/titles/phoenix14/programming-phoenix-1-4/)
- [Designing Elixir Systems with OTP](https://pragprog.com/titles/jgotp/designing-elixir-systems-with-otp/)
- [Concurrent Data Processing in Elixir](https://pragprog.com/titles/sgdpelixir/concurrent-data-processing-in-elixir/)
- [Metaprogramming Elixir](https://pragprog.com/titles/cmelixir/metaprogramming-elixir/)

Books I plan to read next:
- [Network Programming in Elixir and Erlang](https://pragprog.com/titles/alnpee/network-programming-in-elixir-and-erlang/)
- [Engineering Elixir Applications](https://pragprog.com/titles/beamops/engineering-elixir-applications/)
- [Machine Learning in Elixir](https://pragprog.com/titles/smelixir/machine-learning-in-elixir/)

You can find more on my [Goodreads](https://www.goodreads.com/user/show/75913668-luca) profile.


### 📰 Find me on

[Bluesky](https://bsky.app/profile/lucazulian.bsky.social) · [LinkedIn](https://www.linkedin.com/in/zulianluca/) · [Mastodon](https://mastodon.online/@luca_julian)
