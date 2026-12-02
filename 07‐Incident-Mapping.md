## Purpose

Incident Mapping evaluates APP against real-world failure scenarios.

The objective is not to prove APP explains every incident, but to identify where authority preservation provides meaningful explanatory value.

---

## Governing Question

> Does APP explain failures involving authority degradation better than existing identity and authorization models?

---

## Mapping Categories

APP classifies incidents into three categories:

| Category | Meaning |
|----------|----------|
| Strong Alignment | APP directly explains the failure |
| Partial Alignment | APP explains part of the failure |
| Out of Scope | APP does not materially improve understanding |

---

## Strong Alignment

These incidents exhibit authority degradation, provenance failure, or governance-critical state loss.

### Multi-Agent Delegation Failures

Symptoms:

- Delegated authority exceeds intended scope
- User constraints disappear across agent hops
- Authority lineage becomes unclear

APP Relevance:

✅ High

Primary Threats:

- Authority Recursion
- Scope Expansion
- Resolution Collapse

---

### RAG Poisoning & Retrieval Propagation

Symptoms:

- External information becomes operational guidance
- Source attribution disappears during retrieval

APP Relevance:

✅ High

Primary Threats:

- Provenance Laundering
- Unauthorized Execution

---

### Workflow-Mediated Governance Failures

Symptoms:

- Approvals lost during workflow transitions
- Critical exceptions removed during summarization

APP Relevance:

✅ High

Primary Threats:

- Resolution Collapse
- Audit Evasion

---

## Partial Alignment

These incidents contain authority-preservation characteristics but are not primarily authority-preservation failures.

### Supply Chain Trust Failures

Example Characteristics:

- Trusted artifact distribution
- Transitive trust relationships
- Source verification weaknesses

APP Relevance:

⚠ Medium

Potential Threats:

- Provenance Laundering
- Audit Evasion

---

### Privilege Escalation Events

Example Characteristics:

- Excessive inherited permissions
- Delegated authority expansion

APP Relevance:

⚠ Medium

Potential Threats:

- Scope Expansion
- Authority Fabrication

---

## Out of Scope

These incidents are better explained by traditional security models.

### Credential Theft

Examples:

- Password compromise
- MFA bypass
- Account takeover

APP Relevance:

❌ Low

Primary Control Domain:

Identity & Authentication

---

### Malware Delivery

Examples:

- Ransomware
- Trojans
- Malicious payload execution

APP Relevance:

❌ Low

Primary Control Domain:

Endpoint Security

---

### SQL Injection

Examples:

- Input validation failures
- Query manipulation

APP Relevance:

❌ Low

Primary Control Domain:

Application Security

---

### DDoS Attacks

Examples:

- Resource exhaustion
- Availability attacks

APP Relevance:

❌ Low

Primary Control Domain:

Network Security

---

## Incident Assessment Criteria

An incident is considered relevant to APP when one or more of the following occur:

- Authority expands during delegation.
- Authority loses lineage.
- Provenance becomes ambiguous.
- Governance-critical state is lost.
- Revocation fails to propagate.
- Execution proceeds without preserved authority.

---

## Key Finding

APP appears strongest when explaining:

- Authority propagation failures
- Delegation failures
- Provenance failures
- Multi-agent execution failures
- Governance-critical state loss

APP appears weakest when explaining:

- Authentication failures
- Credential compromise
- Network attacks
- Traditional application-security vulnerabilities

---

## Mapping Statement

> APP is not intended to explain all cybersecurity incidents. It is intended to explain incidents where authority remains technically valid while authority legitimacy degrades during delegation, transformation, or execution.

---

**Previous:** [[06‐Validation Framework]]

**Next:** [[08‐Risks & Dependencies]]