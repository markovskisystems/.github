# Markovski Systems

**Security tooling for autonomous systems.**
*Authorize. Observe. Detect.*

Founded by [Aleksandar Markovski](https://github.com/AleksTheGreat1) in Sydney, Australia.
We build open-source tools that let AI agents act safely inside real systems —
least-privilege authorization, structured audit telemetry, and detection of
anomalous behaviour.

## Projects

### [Scopr](https://github.com/markovskisystems/scopr) — authorization
Self-hosted authorization gateway for autonomous AI agents. No permanent API keys:
agents request short-lived, scope-limited tokens for specific actions, every tool
call is verified at runtime, and a compromised agent can be revoked instantly.
Per-agent credentials, structured JSON audit telemetry, prompt-injection honeypot.
Python · FastAPI · SQLite · JWT

### [CyberGuard](https://github.com/markovskisystems/CyberGuard) — detection
Lightweight threat-detection prototype: log parsing, SQLite event correlation,
and SIEM-style alerts on brute-force patterns. Python · SQL · Linux scripting

## Roadmap

- Connect Scopr audit telemetry into CyberGuard detection
- Scopr guard for MCP tool servers
- Prompt-injection scanner for agent endpoints

## Connect

- LinkedIn: [Aleksandar Markovski](https://www.linkedin.com/in/aleksandar-markovski-2b9ab6348)
