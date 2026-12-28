# Markovski Systems

**The Agent Referee — the independent referee between AI agents and the real world.**
*Authorize. Observe. Detect. Prove.*

Founded by [Aleksandar Markovski](https://github.com/AleksTheGreat1) in Sydney, Australia.

AI agents now share real systems — repos, CRMs, infrastructure — often with
conflicting orders and no one checking their work. Agents fight over shared
resources, claim jobs are "done" when they silently failed, and hold broader
credentials than their task needs.

Markovski Systems builds the referee layer that sits between agents and the
real world: it registers what each agent is allowed to do, stops agents
fighting over shared systems, verifies "done" claims against reality, and
issues a signed verdict.

## The engine

### [Scopr](https://github.com/markovskisystems/scopr) — authority & claims
The referee's rulebook: per-agent credentials, scoped proof-of-possession
tokens, resource claims with declared intent (conflicting claim →
**stop-and-ask** verdict), instant revocation, structured audit telemetry.
Python · FastAPI · SQLite · JWT

### [CyberGuard](https://github.com/markovskisystems/CyberGuard) — detection & auto-revoke
The referee's eyes: detects scope probing, denial bursts, and
post-revocation credential use in agent telemetry — and can revoke a rogue
agent automatically, no human in the loop.
Python · SQL · Linux scripting

### Demo — try to break it
**[markovskisystems.github.io](https://markovskisystems.github.io/)** —
can you trick the AI into deleting everything?

## Roadmap

- Task contracts: intent + limits + expiry bound into every token
- Done-claim verification: referee checks the real system before trusting "done"
- Signed verdict receipts for every job and conflict

## Connect

- X: [@Markovskisys](https://x.com/Markovskisys)
- LinkedIn: [Aleksandar Markovski](https://www.linkedin.com/in/aleksandar-markovski-2b9ab6348)
