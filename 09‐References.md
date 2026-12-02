## Purpose

This section documents the foundational works, standards, and related architectures that informed the development of the Authority Preservation Pattern (APP).

These references provide intellectual context and establish where APP intersects with existing disciplines.

---

## Security Architecture

### Anderson, Ross

*Security Engineering: A Guide to Building Dependable Distributed Systems*

Significance:

- Trust boundaries
- Distributed security
- Security architecture principles

---

### Saltzer, Jerome H. and Schroeder, Michael D.

*The Protection of Information in Computer Systems*

Significance:

- Least privilege
- Separation of privilege
- Foundational protection principles

---

### Lampson, Butler W.

*Protection*

Significance:

- Early protection models
- Access-control foundations

---

## Capability Security

### Miller, Mark S.

*Robust Composition*

Significance:

- Capability attenuation
- Delegation semantics
- Authority propagation

---

### Miller, Mark S., Yee, Ka-Ping, and Shapiro, Jonathan S.

*Capability Myths Demolished*

Significance:

- Capability-security fundamentals
- Delegated authority models

---

## Authorization

### OAuth 2.0 Authorization Framework (RFC 6749)

Author:

David Hardt

Significance:

- Delegated authorization
- Access-token lifecycle
- Authorization boundaries

---

### XACML Version 3.0

Organization:

OASIS

Significance:

- Policy decision points
- Authorization evaluation
- Permit/Deny/Indeterminate logic

---

## Zero Trust Architecture

### NIST SP 800-207

*Zero Trust Architecture*

Significance:

- Continuous verification
- Trust minimization
- Request validation

---

## Distributed Systems

### Martin Kleppmann

*Designing Data-Intensive Applications*

Significance:

- Distributed state
- Replication
- Consistency
- Data lineage

---

### Leslie Lamport

*Time, Clocks, and the Ordering of Events in a Distributed System*

Significance:

- Event ordering
- Causality
- Distributed coordination

---

## Provenance Models

### Buneman, Khanna, and Tan

*Why and Where: A Characterization of Data Provenance*

Significance:

- Data provenance
- Source attribution
- Lineage preservation

---

### W3C PROV Data Model

Significance:

- Formal provenance representation
- Provenance interoperability

---

## Enterprise Architecture

### Ross, Weill, and Robertson

*Enterprise Architecture as Strategy*

Significance:

- Enterprise governance
- Operating models
- Organizational control structures

---

### TOGAF Standard

Organization:

The Open Group

Significance:

- Enterprise architecture methodology
- Architecture governance

---

## AI Governance and Risk

### AI Risk Management Framework (AI RMF)

Organization:

National Institute of Standards and Technology (NIST)

Significance:

- Trustworthy AI
- Risk management
- Governance controls

---

### OWASP Agentic Security

Significance:

- Emerging guidance for agentic systems
- Autonomous-system security risks

---

## Related APP Lineage

### Ganesan, Ashokkumar

*The Resolution Boundary Problem*

Significance:

- Introduced the Resolution Boundary concept
- Distinguished governance intent from execution behavior

---

### Ganesan, Ashokkumar

*Stabilizing the Resolution Boundary: Preventing Authority Recursion in Agentic AI Systems*

Significance:

- Introduced Boundary Stability Architecture
- Defined Boundary Envelope and Tri-State Gate
- Established authority degradation as an architectural concern

---

## Relationship to APP

APP is informed by:

- Security architecture
- Capability security
- Authorization systems
- Distributed systems
- Provenance models
- Enterprise architecture

APP does not replace these disciplines.

Instead, APP focuses on a question that spans all of them:

> Has authority remained legitimate throughout execution?

---

## Reference Statement

> Authority Preservation Pattern (APP) builds upon established principles from security architecture, authorization systems, distributed systems, provenance models, and enterprise governance while focusing specifically on preserving authority legitimacy across delegation and execution transitions.

---

**Previous:** [[08‐Risks & Dependencies]]

**Next:** [[10‐Change Log]]