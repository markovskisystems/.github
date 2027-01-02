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

### [Tripwr](https://github.com/markovskisystems/tripwr) — detection & auto-revoke
The referee's eyes: detects scope probing, denial bursts, and
post-revocation credential use in agent telemetry — and can revoke a rogue
agent automatically, no human in the loop.
Python · SQL · Linux scripting

### [Witnesr](https://github.com/markovskisystems/witnesr) — evidence
The referee's witness: hash-chained, Ed25519-signed verdict ledger,
replay, and evidence packs anyone can verify offline with the public
key only. *Scopr authorizes. Tripwr detects. Witnesr proves.*
Python · SQLite · Ed25519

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
- **Sabotage signals** (Tripwr): claim-conflict bursts,
  false-done patterns, contract abuse, duplicate sessions, root-claim
  grabs → auto-revoke
- **Signed verdict receipts** (v0.3.6): tamper-evident proof per job

## Validated on real data

Shadow replay of 17,241 real edit sessions (AgentLogs, CC BY 4.0):
98.51% granted, 65 cross-owner hard stops, 186 duplicate
sessions caught. Tripwr false-positive revocation rate on clean
traffic: 0.045%. Adversarially tested daily, break-fix-break.
Verdicts auto-seal into Witnesr. 564 tests across the suite. **Suite v4.8**: Scopr (257 tests) ·
Tripwr (176 tests) · Witnesr (131 tests) · Demo — one version across
the whole suite.

## Next

Show HN (January 2027), buyer conversations, one pilot.

## Connect

- X: [@Markovskisys](https://x.com/Markovskisys)
- LinkedIn: [Aleksandar Markovski](https://www.linkedin.com/in/aleksandar-markovski-2b9ab6348)
