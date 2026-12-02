# Core Specification

## Intent

Preserve the legitimacy, scope, provenance, and revocation state of authority across delegation, transformation, and execution transitions.

---

## Core Principle

> A state transition is legitimate only if the authority enabling it remains demonstrably preserved from origin to execution.

---

## Core Invariant

> The authority present at execution time must remain a valid, traceable, non-expanded descendant of the authority that originally granted permission.

---

## Structural Invariants

### APP-I1: Exogenous Authority Source

Authority must originate outside the execution chain.

### APP-I2: Monotonic Delegation

Authority may remain constant or become more restrictive.

Authority may never broaden during delegation.

### APP-I3: Lineage Preservation

Authority transitions must maintain reconstructible ancestry.

### APP-I4: Provenance Preservation

Authority, observations, and inference must remain distinguishable.

### APP-I5: Revocation Propagation

Revocation of authority invalidates all descendant authority chains.