<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data Governance & Access Control Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Data%20Governance-RBAC%20%7C%20ABAC%20%7C%20ReBAC-0ea5e9?style=flat-square" alt="Data Governance"/>
  <img src="https://img.shields.io/badge/Updated-December%202026-10b981?style=flat-square" alt="Updated December 2026"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Data Governance & Access Control

> **Curated Ecosystem of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
> *Fine-Grained Data Access Control (RBAC / ABAC / ReBAC), Dynamic Data Masking, Lakehouse Governance Catalogs, Policy-as-Code, Automated PII Discovery & Privacy Compliance (GDPR, CCPA, HIPAA, DPDP).*

**Last updated: December 2026**

This repository tracks the leading **SaaS platforms** and **open-source projects** for **Data Governance & Access Control**. These tools enforce row-level security (RLS), dynamic column masking, attribute-based access policies (ABAC), relationship-based access control (ReBAC), automated PII/PHI discovery, data contracts, and audit logging across cloud data warehouses, data lakes, lakehouses, BI tools, and AI/LLM pipelines.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas-hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Governance & Access Control** market is valued at approximately **$4.8B–$6.1B in 2025–2026** (growing at **16%–21% CAGR**), propelled by strict privacy regulations (GDPR, CCPA, DPDP), cloud lakehouse adoption, and AI/LLM governance demands. The sector exhibits **moderate concentration at the top**—with enterprise leaders like Databricks, Collibra, OneTrust, and Alation capturing large-scale deployments—while remaining **highly fragmented across the broader market** due to specialized modern-data-stack tools, open-source lakehouse catalogs, policy-as-code engines, and AI governance startups.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Valuation / Revenue |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Data Governance (Unity Catalog)](https://databricks.com)** | Unified governance solution for data and AI providing centralized RBAC/ABAC permissions, dynamic row/column filtering, automated column-level lineage, and audit logging across clouds. | Included free with Premium/Enterprise workspaces (compute from ~$0.07–$0.55/DBU) | 14-day free trial (DBU charges waived; cloud infra billed) + free Community Edition (learning only) | $190B valuation / $7B+ revenue run-rate |
| **[Collibra](https://collibra.com)** | Enterprise Data Intelligence Cloud uniting data cataloging, regulatory data governance, privacy risk management, data quality, and end-to-end lineage. | $170,000/yr (AWS Marketplace base 12-mo commitment) | No free tier or self-serve trial; guided PoC via sales | $5.25B valuation / ~$350M est. ARR |
| **[OneTrust](https://onetrust.com)** | Enterprise Trust Intelligence platform covering privacy automation, consent management, data subject access requests (DSAR), AI governance, and third-party risk. | $10,000/yr (baseline minimum; mid-market $40K–$120K/yr) | No free tier or self-serve trial; guided sandbox/trial via sales | $4.5B valuation / ~$500M–$550M+ est. ARR |
| **[Alation](https://alation.com)** | Enterprise data intelligence and catalog platform pairing behavioral query governance, stewardship workflows, and policy enforcement with self-service data discovery. | $60,000/yr (cloud marketplace base; median ~$141K/yr) | No free tier or self-serve trial; guided PoC via sales | $1.7B valuation / $50M+ est. ARR |
| **[BigID](https://bigid.com)** | AI-augmented data intelligence platform specializing in automated PII/PHI sensitive data discovery, classification, data minimization, and privacy regulation compliance. | $25,000/yr (entry-level; AWS Marketplace base ~$175K/yr) | No free tier or self-serve trial; custom PoC & risk assessment via sales | $1B+ valuation / ~$100M ARR |
| **[Immuta](https://immuta.com)** | Cloud data security and dynamic access control platform automating attribute-based policies (ABAC), dynamic data masking, and real-time query auditing across Snowflake, Databricks, BigQuery, and Redshift. | ~$25,000+/yr (enterprise quote-based; scales by policy owners & connectors) | No free tier; free trial / PoC available via sales or AWS/Azure Marketplace | $1B valuation / ~$25M–$100M est. ARR |
| **[Atlan](https://atlan.com)** | Active metadata and governance platform combining programmatic tag-based policies, automated lineage, business glossaries, and collaborative data stewardship. | $120,000/yr (marketplace base; mid-market $50K–$150K+/yr) | No free tier or self-serve trial; guided sandbox/PoC via sales | $750M valuation / ~$10M+ ARR |
| **[Privacera](https://privacera.com)** | Enterprise data governance and security platform (founded by the creators of Apache Ranger) extending unified fine-grained access control, encryption, and PII masking across multi-cloud data estates. | ~$25,000+/yr (quote-based; private offers via AWS Marketplace) | No free tier; free trial / PoC available via sales | ~$67.3M funding / ~$22M–$38M est. ARR |
| **[Okera (Acquired by Databricks)](https://databricks.com)** | Universal data authorization and fine-grained policy enforcement pioneer whose isolation and attribute-based access capabilities now power Databricks Unity Catalog. | Bundled into Databricks Unity Catalog (no standalone pricing) | 14-day free trial via Databricks Premium/Enterprise workspace | ~$100M pre-acquisition valuation (acquired by Databricks in 2023) |
| **[Secoda](https://secoda.co)** | All-in-one AI-powered data governance, catalog, lineage, and documentation workspace designed for rapid policy enforcement across modern cloud warehouses. | ~$50–$99/mo (historical starter); ~$35,000/yr median contract | 14-day free trial (core cataloging, lineage, and AI workflows) | $16.3M funding (acquired by Atlassian in Dec 2025) |

---

## 🔓 Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Open-source Identity and Access Management (IAM) providing centralized OIDC/SAML SSO, fine-grained authorization services, and group/attribute claims feeding ABAC data policies.

- **[Casbin](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Powerful, multi-language open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Java, Node.js, and Rust data services.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata repository, data quality profiler, and governance workspace offering role-based policies, sensitivity tags, glossaries, and lineage graphs.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine with native OPA and Apache Ranger plugins for enforcing centralized row filtering and dynamic column masking across federated data sources.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Leading open-source active metadata platform supporting data contracts, PII classification tags, business glossaries, column-level lineage, and automated governance assertions.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF-graduated general-purpose policy engine enabling declarative, policy-as-code authorization (`Rego`) across data APIs, Trino, Kubernetes, and microservices.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Open-source context-aware PII detection and anonymization SDK identifying and redacting sensitive entities across structured tables, free text, and images.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation-backed open-source fork of HashiCorp Vault for dynamic, short-lived database credentials, encryption-as-a-service, and cryptographic key rotation.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF-incubating high-performance, fine-grained authorization engine inspired by Google Zanzibar for modeling complex Relationship-Based Access Control (ReBAC) over datasets and resources.

- **[OPAL (Open Policy Administration Layer)](https://github.com/permitio/opal)** [![GitHub_Stars](https://img.shields.io/github/stars/permitio/opal?style=social&color=white)](https://github.com/permitio/opal/stargazers)  
  Real-time administration layer keeping Open Policy Agent (OPA) and Cedar instances synchronized with live user attributes, directory groups, and policy updates.

- **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Stateless, decoupled open-source authorization layer allowing teams to author and test human-readable YAML access control policies with instant audit logging.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg, UniForm), unstructured volumes, and AI functions with unified access APIs.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under unified security and governance policies.

- **[Apache Atlas](https://github.com/apache/atlas)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/atlas?style=social&color=white)](https://github.com/apache/atlas/stargazers)  
  Mature open-source metadata management and governance framework providing classification propagation, audit trails, and lineage visualization.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source catalog for Apache Iceberg implementing the Iceberg REST Catalog specification, short-lived credential vending, and fine-grained RBAC.

- **[Cedar Policy (AWS)](https://github.com/cedar-policy/cedar)** [![GitHub_Stars](https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white)](https://github.com/cedar-policy/cedar/stargazers)  
  Open-source policy language and Rust evaluation engine built for expressing and verifying fine-grained RBAC/ABAC permissions with formal mathematical analysis.

- **[pgAudit (PostgreSQL Audit Extension)](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  Native PostgreSQL session and object audit logging extension paired with Row-Level Security (RLS) for strict regulatory compliance in transactional and analytical Postgres stores.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Industry-standard open-source framework for enabling, monitoring, and managing comprehensive tag-based access control, row-level filtering, and dynamic column masking across Hadoop and lakehouse engines.

- **[Egeria (LF AI & Data)](https://github.com/odpi/egeria)** [![GitHub_Stars](https://img.shields.io/github/stars/odpi/egeria?style=social&color=white)](https://github.com/odpi/egeria/stargazers)  
  Open-source metadata and governance interoperability standard synchronizing governance classifications and policies automatically across heterogeneous enterprise catalogs.

- **[Fides (Ethyca)](https://github.com/ethyca/fides)** [![GitHub_Stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Open-source privacy engineering platform enabling developers to declare data privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure and DSAR workflows.

- **[Piicatcher (Tokern)](https://github.com/tokern/piicatcher)** [![GitHub_Stars](https://img.shields.io/github/stars/tokern/piicatcher?style=social&color=white)](https://github.com/tokern/piicatcher/stargazers)  
  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically.

> **🧩 Frameworks for building custom systems**: Combine **Unity Catalog / Apache Polaris** (lakehouse REST catalog & credential vending), **Open Policy Agent (OPA) / OpenFGA** (fine-grained ABAC/ReBAC policy engine), **DataHub / OpenMetadata** (glossary, lineage & governance catalog), **Microsoft Presidio + Fides** (PII discovery & privacy compliance), and **Keycloak + OpenBao** (identity & dynamic secrets) for a sovereign Data Governance & Access Control stack.

---

## 🤝 How to Contribute

1. Fork the repository.
2. Add or update entries in `README.md` (following the existing table/list format).
3. Submit a Pull Request with factual descriptions and official links.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Governance-Access-Control&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Governance-Access-Control&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Governance & Access Control**! 🙏  
If you found this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data engineering, security, and governance teams

You can also support my work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** ☕.
