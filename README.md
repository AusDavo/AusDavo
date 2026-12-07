### Hi, I'm David

I build software and run the infrastructure it lives on. Brisbane, Australia.

- **[mHub](https://mhub.au)**: co-founder and engineer. Instant laser-cutting quotes from uploaded CAD, with orders routed to Australian fabrication shops. My co-founder built the quoting engine; I built everything around it. Nearly 1,000 merged PRs since March 2026, through a spec, build and review harness I designed. ([How I ship it](https://blog.dpinkerton.com/posts/how-i-ship-mhub-with-a-crew-of-agents/))
- **Escape Hatch** (Bitcoin-backed lending): I run infrastructure and security, about 40 hosts built from Git through Ansible, and serve the company's in-house LLMs on a DGX Spark.
- **[CertainKey](https://certainkey.dpinkerton.com)**: verification reports that let SMSF auditors confirm Bitcoin holdings and key control without moving funds. Small, with paying customers.

Before this: a PhD in chemistry, five years in drug discovery, then security consulting. The habit I kept is measuring a change before I believe it.

**How I work:** my code is written with Claude Code. The specs, the rulings, the reviews and what goes to production are mine.

#### Worth a look

| Repo | What it is |
|---|---|
| [mcp-memory-server](https://github.com/AusDavo/mcp-memory-server) | Shared memory for my agents: Postgres + pgvector, hybrid search, scoped keys. A 53-query golden set picked the local embedding model and caught a search regression I'd shipped; [the public eval](https://github.com/AusDavo/mcp-memory-server/tree/master/eval) reproduces it on invented data. Python. |
| [winthistle](https://github.com/AusDavo/winthistle) | Opens a batch of Lightning channels in one transaction from a cold-storage multisig, and holds the funding transaction back until every channel is recoverable. Used on mainnet. Go. |
| [nostr-dead-man-switch](https://github.com/AusDavo/nostr-dead-man-switch) | A dead man's switch that treats your normal Nostr activity as proof of life. Multi-arch images, versioned on-disk state, known failure modes written down. Go. |
| [gatekeeper](https://github.com/AusDavo/gatekeeper) | Checks that each multisig cosigner really controls their key. Runs entirely in the browser; CertainKey's signing step uses it. |
| [caddy-oauth2-proxy-auth-template](https://github.com/AusDavo/caddy-oauth2-proxy-auth-template) | Single sign-on with group checks in front of self-hosted apps (Caddy, OAuth2 Proxy, OIDC). |
| [fastmail-mcp](https://github.com/AusDavo/fastmail-mcp) | The MCP server I use for email, contacts and calendar every day (a fork, with my changes). |

**Upstream:** a CalDAV sync fix merged into [Easy!Appointments](https://github.com/alextselegidis/easyappointments), a Docker deployment merged into [Seed-E](https://github.com/benjamin-jarvie/Seed-E), and a server-binding option open on [SimpleX Chat](https://github.com/simplex-chat/simplex-chat/pull/6609).

**Writing:** [blog.dpinkerton.com](https://blog.dpinkerton.com), for example [Teaching my local LLM to get out of the way](https://blog.dpinkerton.com/posts/teaching-my-local-llm-to-get-out-of-the-way/). **Elsewhere:** [LinkedIn](https://www.linkedin.com/in/davidmpinkerton/).
