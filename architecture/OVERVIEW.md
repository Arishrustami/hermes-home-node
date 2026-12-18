# Hermes Home Node — Logical Architecture

This is a public conceptual view of the ecosystem. It is not a deployment diagram and intentionally excludes hostnames, addresses, ports, firewall rules, credentials, details of camera or household systems, and private personal data.

```mermaid
flowchart TD
    H[Hermes Home Node: shared infrastructure]
    H --- I[Computing and service hosting]
    H --- N[Networking and secure access]
    H --- S[Storage, backups and recovery]
    H --- O[Operational monitoring]
    H --- A[Argus: network intelligence]
    H --- C[Cerberus: defensive security]
    H --- T[Thoth: learning]
    H --- F[FORGE: practical engineering]
    H --- M[FINANCE: private financial organization]
    H -.- R[Arkepolo: independent research / potential future interoperability]
```

## Responsibilities

Hermes provides the shared infrastructure environment. The divisions develop independent functions with separately maintained documentation and source histories. The relationships shown represent logical organization, not unrestricted communication or shared privileges.

- **Infrastructure:** service administration, storage, backup/recovery and operational health.
- **Argus:** structured network and asset knowledge.
- **Cerberus:** defensive security telemetry and carefully governed response research.
- **Thoth:** learning content, practice and educational progression.
- **FORGE:** practical engineering inventory, robotics and project learning.
- **FINANCE:** private financial records, reconciliation and planning.

## Boundaries and engineering practice

Public and private repositories remain separate. Operational data is not included in the public project. New integrations should use explicit authorization, least privilege, appropriate data minimization, tested rollback and human review where required.

The long-term architecture evolves through incremental engineering and validation. The diagram does not imply that every integration is currently deployed.
