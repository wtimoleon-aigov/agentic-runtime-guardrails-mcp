Model Context Protocol (MCP) Server Vetting & Pinning Specification

Control Domain: Runtime Layer L3 (Deterministic Authorization) & Governance Plane 2 (CI/CD Assurance)
Threat Mitigation: Supply-Chain Tool Poisoning • Unvetted Third-Party MCP Endpoints • Schema Drift
Principal Architect: Widly J. Timoleon III (© 2026 Widly J. Timoleon III. All Rights Reserved.)

1. Purpose

Model Context Protocol (MCP) servers allow AI agents to discover and invoke external tools dynamically. Allowing an agent to connect to unverified public MCP servers or unpinned tool definitions exposes the enterprise to supply-chain hijacking and silent privilege escalation.

2. Mandatory Pre-Deployment Vetting Controls

• Cryptographic Version & Hash Pinning: Production agents may only invoke MCP servers registered in the enterprise's internal allowlist, pinned to immutable release hashes (SHA-256). Floating latest tags are blocked in CI/CD.
• Instruction & Manifest Signing: Workspace configuration files (such as Agents.md, .cursorrules, and MCP tool manifests) must be cryptographically signed and scanned for hidden prompt-injection directives prior to build promotion.
• Least-Privilege Schema Enforcement: Every exposed MCP tool endpoint must enforce strict JSON schema parameter validation at the gateway—preventing the LLM from passing wildcard queries or overriding authenticated session scopes.
• Read/Write Segregation: Read-only lookup tools (GET) and state-mutating write tools (POST/PUT/DELETE) must be isolated on separate MCP server endpoints with distinct authorization policies.
• Third-Party Vendor Attestation: External vendor MCP servers are prohibited from accessing Confidential or Regulated (PII/PHI/PCI) data unless the vendor holds verified SOC 2 Type II / ISO 27001 attestations and a signed Zero-Data-Retention addendum.

3. Runtime Enforcement (L3 & L6)

• All outbound MCP calls route through a centralized policy proxy (L3) that validates the agent's short-lived NHI token against the pinned MCP registry before executing inside an isolated microVM sandbox (L6).
