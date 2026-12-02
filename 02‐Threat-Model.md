## Purpose

The Authority Preservation Pattern (APP) threat model identifies failure modes that degrade authority legitimacy during delegation, transformation, recombination, and execution.

The model focuses on authority integrity rather than identity, authentication, or access control.

---

## Governing Question

> How can authority become invalid while remaining technically authorized?

---

## Threat Domains

APP organizes threats into four domains:

| Domain | Purpose |
|----------|----------|
| Authority Integrity | Protect authority legitimacy |
| Information Integrity | Protect governance-relevant information |
| Execution Integrity | Protect execution correctness |
| Governance Integrity | Protect accountability and oversight |

---

## Authority Integrity Threats

These threats compromise the legitimacy of authority itself.

### Authority Fabrication

Authority is created without a legitimate originating source.

**Violated Invariant:** APP-I1 Exogenous Authority Source

---

### Scope Expansion

A child authority exceeds the authority granted by its parent.

**Violated Invariant:** APP-I2 Monotonic Delegation

---

### Authority Recursion

Authority re-enters a delegation chain and returns with renewed or expanded legitimacy.

**Violated Invariants:** APP-I2, APP-I3

---

## Information Integrity Threats

These threats compromise governance-relevant information.

### Provenance Laundering

Authority, observations, and inference become indistinguishable.

**Violated Invariant:** APP-I4 Provenance Preservation

---

### Resolution Collapse

Governance-critical state is lost during summarization, transformation, or recombination.

**Violated Invariant:** APP-I4 Provenance Preservation

---

## Execution Integrity Threats

These threats compromise execution outcomes.

### Unauthorized Execution

Execution occurs without demonstrably preserved authority.

**Violated Invariants:** APP-I1 through APP-I5

---

### Merge Escalation

Authority becomes broader during branch recombination.

**Violated Invariant:** APP-I2 Monotonic Delegation

---

## Governance Integrity Threats

These threats undermine governance accountability.

### Revocation Inertia

Authority continues executing after revocation.

**Violated Invariant:** APP-I5 Revocation Propagation

---

### Audit Evasion

Execution occurs without reconstructible authority lineage.

**Violated Invariant:** APP-I3 Lineage Preservation

---

## Scope

APP is primarily concerned with:

- Delegation failures
- Provenance failures
- Authority propagation failures
- Multi-agent execution failures
- Governance-critical state loss

---

## Out of Scope

APP is not intended to explain:

- Credential theft
- Malware delivery
- SQL injection
- DDoS attacks
- Network compromise
- Authentication failures

These remain the responsibility of traditional security controls.

---

## Threat Statement

> APP addresses conditions where authority remains technically valid while authority legitimacy degrades during execution.

---

**Previous:** [[01‐Core Specification]]

**Next:** [[03‐Control Framework]]