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

## Shipped

- **Resource claims** (Scopr v0.3.3+): path-level claims, conflict →
  stop-and-ask, duplicate-session detection, heartbeat expiry
- **Task contracts** (v0.3.4): intent + scopes + limits + budget + expiry
  hashed into every token
- **Done-claim verification** (v0.3.5): probes check reality — including
  "done means the PR merged" — VERIFIED / PARTIAL / FALSE
- **Sabotage signals** (CyberGuard v0.2.3): claim-conflict bursts,
  false-done patterns, contract abuse → auto-revoke
- **Signed verdict receipts** (v0.3.6): tamper-evident proof per job

## Validated on real data

Shadow replay of 250,000 real agent sessions (AgentLogs, CC BY 4.0):
18,100 cross-owner overlaps; 64 same-file conflicts in the file-level
sample. After fixes: 947/953 sessions granted, duplicates caught, only
true collisions stopped.

## Next

Show HN (January 2027), buyer conversations, one pilot.

## Connect

- X: [@Markovskisys](https://x.com/Markovskisys)
- LinkedIn: [Aleksandar Markovski](https://www.linkedin.com/in/aleksandar-markovski-2b9ab6348)
