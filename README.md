# Awesome-Data-Governance-Access-Control

# Top Data Governance & Access Control Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Fine-Grained Data Access Control (RBAC/ABAC/ReBAC), Dynamic Data Masking, Lakehouse Governance Catalogs, PII Discovery & Privacy Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Governance & Access Control**. These tools enforce row-level security, dynamic column masking, attribute-based access policies (ABAC), automated PII discovery, data contracts, and audit logging across cloud warehouses, data lakes, BI tools, and AI pipelines.

**Examples** include Databricks Data Governance (Unity Catalog), Atlan, Alation, Collibra, Immuta, Privacera, BigID, OneTrust, Secoda, and Okera (acquired by Databricks) (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open lakehouse governance & catalogs (`Unity Catalog OSS`, `Apache Polaris`, `Apache Ranger`, `Apache Gravitino`), policy-as-code & fine-grained authorization engines (`Open Policy Agent (OPA)`, `OpenFGA`, `Cerbos`, `Casbin`, `Permit.io / OPAL`), active metadata & lineage governance (`DataHub`, `OpenMetadata`, `Apache Atlas`, `Egeria`), and automated PII detection & anonymization (`Microsoft Presidio`, `Piicatcher`, `Fides`) — ideal for data governance leads, security architects, and platform engineers building sovereign governance stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Data Governance (Unity Catalog)](https://databricks.com)**  
  Unified governance solution for data and AI providing centralized RBAC/ABAC permissions, dynamic row/column filtering, automated column-level lineage, and audit logging across clouds.

- **[Immuta](https://immuta.com)**  
  Cloud data security and dynamic access control platform automating attribute-based policies (ABAC), dynamic data masking, and real-time query auditing across Snowflake, Databricks, BigQuery, and Redshift.

- **[Privacera](https://privacera.com)**  
  Enterprise data governance and security platform (founded by the creators of Apache Ranger) extending unified fine-grained access control, encryption, and PII masking across multi-cloud data estates.

- **[Collibra](https://collibra.com)**  
  Enterprise Data Intelligence Cloud uniting data cataloging, regulatory data governance, privacy risk management, data quality, and end-to-end lineage.

- **[Atlan](https://atlan.com)**  
  Active metadata and governance platform combining programmatic tag-based policies, automated lineage, business glossaries, and collaborative data stewardship.

- **[Alation](https://alation.com)**  
  Enterprise data intelligence and catalog platform pairing behavioral query governance, stewardship workflows, and policy enforcement with self-service data discovery.

- **[BigID](https://bigid.com)**  
  AI-augmented data intelligence platform specializing in automated PII/PHI sensitive data discovery, classification, data minimization, and privacy regulation compliance.

- **[OneTrust](https://onetrust.com)**  
  Enterprise Trust Intelligence platform covering privacy automation, consent management, data subject access requests (DSAR), AI governance, and third-party risk.

- **[Secoda](https://secoda.co)**  
  All-in-one AI-powered data governance, catalog, lineage, and documentation workspace designed for rapid policy enforcement across modern cloud warehouses.

- **[Okera (Acquired by Databricks)](https://databricks.com)**  
  Universal data authorization and fine-grained policy enforcement pioneer whose isolation and attribute-based access capabilities now power Databricks Unity Catalog.

## Open-Source GitHub Projects

- **[Unity Catalog (Open Source)](https://github.com)**  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg, UniForm), unstructured volumes, and AI functions with unified access APIs.

- **[Apache Ranger](https://github.com)**  
  Industry-standard open-source framework for enabling, monitoring, and managing comprehensive tag-based access control, row-level filtering, and dynamic column masking across Hadoop and lakehouse engines.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF-graduated general-purpose policy engine enabling declarative, policy-as-code authorization (`Rego`) across data APIs, Trino, Kubernetes, and microservices.

- **[OpenFGA](https://github.com)**  
  CNCF-incubating high-performance, fine-grained authorization engine inspired by Google Zanzibar for modeling complex Relationship-Based Access Control (ReBAC) over datasets and resources.

- **[DataHub](https://github.com)**  
  Leading open-source active metadata platform supporting data contracts, PII classification tags, business glossaries, column-level lineage, and automated governance assertions.

- **[OpenMetadata](https://github.com)**  
  Unified open-source metadata repository, data quality profiler, and governance workspace offering role-based policies, sensitivity tags, glossaries, and lineage graphs.

- **[Apache Polaris (Incubating)](https://github.com)**  
  Vendor-neutral open-source catalog for Apache Iceberg implementing the Iceberg REST Catalog specification, short-lived credential vending, and fine-grained RBAC.

- **[Apache Gravitino](https://github.com)**  
  High-performance federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under unified security and governance policies.

- **[Microsoft Presidio](https://github.com)**  
  Open-source context-aware PII detection and anonymization SDK identifying and redacting sensitive entities across structured tables, free text, and images.

- **[Fides (Ethyca)](https://github.com)**  
  Open-source privacy engineering platform enabling developers to declare data privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure and DSAR workflows.

- **[Cerbos](https://github.com)**  
  Stateless, decoupled open-source authorization layer allowing teams to author and test human-readable YAML access control policies with instant audit logging.

- **[Casbin](https://github.com)**  
  Powerful, multi-language open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Java, Node.js, and Rust data services.

- **[OPAL (Open Policy Administration Layer)](https://github.com)**  
  Real-time administration layer keeping Open Policy Agent (OPA) and Cedar instances synchronized with live user attributes, directory groups, and policy updates.

- **[Cedar Policy (AWS)](https://github.com)**  
  Open-source policy language and Rust evaluation engine built for expressing and verifying fine-grained RBAC/ABAC permissions with formal mathematical analysis.

- **[Apache Atlas](https://github.com)**  
  Mature open-source metadata management and governance framework providing classification propagation, audit trails, and lineage visualization.

- **[Egeria (LF AI & Data)](https://github.com)**  
  Open-source metadata and governance interoperability standard synchronizing governance classifications and policies automatically across heterogeneous enterprise catalogs.

- **[Piicatcher (Tokern)](https://github.com)**  
  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically.

- **[PostgreSQL Row-Level Security (RLS) & pgAudit](https://github.com)**  
  Native database-level row security policies paired with `pgAudit` session and object audit logging for strict regulatory compliance in transactional and analytical Postgres stores.

### Additional Strong Open-Source Options

- **[Keycloak](https://github.com)** and **[Authentik](https://github.com)** for centralized enterprise Identity Provider (IdP), OIDC/SAML SSO, and group attribute claims feeding ABAC policies.
- **[HashiCorp Vault / OpenBao](https://github.com)** for dynamic, short-lived database credentials, encryption-as-a-service, and cryptographic key rotation.
- **[Trino](https://github.com)** with OPA or Apache Ranger plugins for enforcing centralized SQL row filtering and column masking across federated data sources.
- **[Data Contracts CLI (`datacontract-cli`)](https://github.com)** for defining, linting, and enforcing YAML data contracts covering schema, quality, and PII classification rules.
- Many community **dbt + PII Tagging & Masking Macros** automating dynamic masking views in Snowflake, BigQuery, Databricks, and PostgreSQL.

**Frameworks for building custom systems**: Combine **Unity Catalog / Apache Polaris** (lakehouse REST catalog & credential vending), **Open Policy Agent (OPA) / OpenFGA** (fine-grained ABAC/ReBAC policy engine), **DataHub / OpenMetadata** (glossary, lineage & governance catalog), **Microsoft Presidio + Fides** (PII discovery & privacy compliance), and **Keycloak + OpenBao** (identity & dynamic secrets) for a sovereign Data Governance & Access Control stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
