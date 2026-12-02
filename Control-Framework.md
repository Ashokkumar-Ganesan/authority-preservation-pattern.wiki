## Purpose

The Authority Preservation Pattern (APP) uses controls to preserve authority legitimacy across delegation, transformation, recombination, and execution transitions.

The controls are derived directly from the APP threat model and structural invariants.

---

# Control Architecture

| Control ID | Control Name | Objective |
|------------|-------------|------------|
| APP-01 | Authority Source Control | Ensure authority originates from an exogenous source |
| APP-02 | Delegation Attenuation Control | Prevent authority expansion during delegation |
| APP-03 | Lineage Preservation Control | Preserve reconstructible authority ancestry |
| APP-04 | Provenance Integrity Control | Preserve separation of intent, observation, and inference |
| APP-05 | Resolution Preservation Control | Prevent governance-critical state loss |
| APP-06 | Revocation Propagation Control | Ensure revocation reaches descendants |
| APP-07 | Cycle Prevention Control | Prevent recursive authority generation |
| APP-08 | Authority Verification Control | Verify authority before execution |
| APP-09 | Merge Integrity Control | Preserve authority constraints during recombination |
| APP-10 | Audit Evidence Control | Produce evidence of authority preservation |

---

# APP-01 Authority Source Control

## Objective

Ensure authority originates from a legitimate external source.

## Prevents

- Authority Fabrication
- Unauthorized Authority Creation

## Requirement

Authority must trace back to an exogenous principal.

### Example

```text
Principal
    ↓
Authority Issued
    ↓
Execution Chain
```

---

# APP-02 Delegation Attenuation Control

## Objective

Prevent authority expansion.

## Prevents

- Scope Expansion
- Authority Escalation

## Requirement

```text
Authority_child ⊆ Authority_parent
```

### Example

```text
Parent:
Purchase ≤ $5,000

Child:
Purchase ≤ $3,000
```

Valid.

---

# APP-03 Lineage Preservation Control

## Objective

Maintain reconstructible authority ancestry.

## Prevents

- Audit Evasion
- Delegate Attribution Loss

## Requirement

Every authority transition must retain lineage.

---

# APP-04 Provenance Integrity Control

## Objective

Preserve source attribution.

## Prevents

- Provenance Laundering
- Authority Misclassification

## Requirement

Authority, observations, and inference remain distinguishable.

---

# APP-05 Resolution Preservation Control

## Objective

Ensure governance-relevant state survives transformations.

## Prevents

- Resolution Collapse

## Requirement

Critical governance state may not be lost during summarization or recombination.

---

# APP-06 Revocation Propagation Control

## Objective

Propagate authority revocation throughout descendants.

## Prevents

- Revocation Inertia

## Requirement

Authority descendants become invalid when the source authority is revoked.

---

# APP-07 Cycle Prevention Control

## Objective

Prevent recursive authority loops.

## Prevents

- Authority Recursion
- Delegation Loops

## Requirement

Authority lineage must remain acyclic.

### Example

```text
A → B → C → A
```

Invalid.

---

# APP-08 Authority Verification Control

## Objective

Verify authority before execution.

## Prevents

- Unauthorized Execution

## Requirement

Every execution must possess verifiable authority lineage.

---

# APP-09 Merge Integrity Control

## Objective

Prevent authority escalation during branch recombination.

## Prevents

- Merge Escalation

## Requirement

Merged authority may never exceed parent authorities.

### Example

```text
Branch A:
≤ $3,000

Branch B:
≤ $5,000

Merged:
≤ $5,000
```

Valid.

---

# APP-10 Audit Evidence Control

## Objective

Preserve evidence of authority preservation.

## Prevents

- Audit Evasion

## Requirement

Every execution must produce reconstructible authority evidence.

---

# Control Coverage

| Threat | Controls |
|----------|-----------|
| Authority Fabrication | APP-01, APP-08 |
| Scope Expansion | APP-02, APP-08 |
| Authority Recursion | APP-02, APP-07 |
| Provenance Laundering | APP-04 |
| Resolution Collapse | APP-05 |
| Unauthorized Execution | APP-08 |
| Merge Escalation | APP-09 |
| Revocation Inertia | APP-06 |
| Audit Evasion | APP-03, APP-10 |

---

# Control Objective

> No execution may occur unless authority remains traceable, bounded, provenance-preserving, and revocable throughout its lifecycle.