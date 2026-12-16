Non-Human Identity (NHI) & Zero-Standing Privilege Baseline

Control Domain: Runtime Layer L2 (Cryptographic Identity) & Layer L8 (Containment & Kill Switch)
Compliance Alignment: NIST AI RMF 1.0 (GOVERN 1.2, MANAGE 2.2) • ISO/IEC 42001 (A.6.1.2) • WEF Systemic Risk Baseline
Principal Architect: Widly J. Timoleon III (© 2026 Widly J. Timoleon III. All Rights Reserved.)

1. Prohibition of Shared Credentials

AI agents must never authenticate using shared human OAuth sessions, static long-lived API keys, or broad service-account tokens. Every autonomous agent instance must be distinguishable from human employees in enterprise SIEM and audit logs.

2. Core Identity & Token Controls

• Named Human Accountability: Every registered Non-Human Identity (NHI) must be bound in the enterprise identity directory to a specific, active human owner (Executive Sponsor or Technical Lead). If the human owner separates from the organization, the associated NHI suspends automatically.
• Ephemeral, Task-Scoped Tokens: Agents receive short-lived cryptographic tokens (Time-to-Live <= 15 minutes) scoped strictly to the exact resource IDs required for the active user session.
• Zero-Standing Privilege (ZSP): Agents hold zero default write privileges between tasks. Elevated write permissions are minted just-in-time (JIT) only after passing deterministic policy evaluation (L3) or Human-in-the-Loop approval (L4).
• Loop & TTL Ceilings (Plane 4): Background reasoning loops are capped at a maximum execution window (TTL <= 120 seconds) and step count (<= 8 turns) to prevent runaway recursion and compute exhaustion.
• Millisecond Revocation (L8): Security Operations and AI Governance administrators maintain an out-of-band circuit breaker capable of revoking all active NHI tokens for a compromised agent class within milliseconds.
