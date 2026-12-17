<div align="center">
  <img src="assets/banner.svg" alt="Awesome Database Encryption & Key Management Banner" width="100%" />

  <br/>

  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Encryption-Key-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Database-Encryption-Key-Management?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Encryption-Key-Management/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Database-Encryption-Key-Management?style=flat-square&color=blue" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</div>

# 🔐 Awesome Database Encryption & Key Management

> **Curated List of SaaS Platforms & Open-Source GitHub Projects for Database Security, Transparent Data Encryption (TDE), Field-Level Encryption, KMS, HSMs & Zero-Trust Secret Management**  
> *Last updated: December 2026*

This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Encryption & Key Management**. These tools protect sensitive data at rest, in transit, and in use through Transparent Data Encryption (TDE), Client-Side Field-Level Encryption (CSFLE), Queryable Encryption, Hardware Security Modules (HSM), envelope encryption, automated key rotation, and tokenization proxies across relational, NoSQL, and cloud-native databases.

- **Enterprise & Cloud Leaders:** Microsoft Azure Key Vault, AWS KMS, Google Cloud KMS, Thales CipherTrust, MongoDB Atlas Encryption at Rest, HCP Vault, Fortanix, Skyflow, Evervault, and Baffle.
- **Open-Source Ecosystem:** Every major active project for self-hosting, cryptographic proxies, database TDE extensions, open KMS engines, and envelope encryption SDKs — ideal for security engineers, DBAs, cryptographers, and platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **database encryption and encryption key lifecycle management (EKLM)** market is valued at approximately **$2.5B–$3.5B** (2025–2026) and is projected to grow at a **13%–22%+ CAGR** through the early 2030s, driven by cloud migration, zero-trust mandates, and strict data privacy regulations (GDPR, HIPAA, PCI-DSS).

The sector exhibits a **moderately concentrated, hybrid structure**: hyperscalers and legacy security monoliths (Microsoft, AWS, Google Cloud, Thales) dominate core enterprise deployments via native cloud KMS and HSMs, while the edge remains **fragmented** with specialized SaaS privacy vaults, multi-cloud key managers, and open-source cryptographic proxies competing on developer experience, BYOK/HYOK, and post-quantum readiness.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Key Vault](https://microsoft.com)** | Cloud service for securely storing and managing cryptographic keys, secrets, and TLS certificates used by Azure SQL, Cosmos DB, and Azure Database for PostgreSQL/MySQL. | **$0.03 per 10,000 operations** (Standard tier); ~$1.00–$5.00 per 10,000 HSM operations (Premium). | **30-day free trial** with **$200 Azure credit** for new accounts (no permanent free tier for Key Vault operations). | **~$3.1T+ market cap** (Microsoft) |
| **[AWS Key Management Service (AWS KMS)](https://amazon.com)** | Fully managed cloud key management service integrated natively with Amazon RDS, Aurora, DynamoDB, Redshift, and DocumentDB using FIPS 140-3 validated hardware security modules. | **$1.00/month** per Customer Managed Key (CMK) + **$0.03 per 10,000 requests** beyond the free tier. | **20,000 requests/month** free forever (symmetric & asymmetric combined; $1/mo key storage not included). | **~$2.2T+ market cap** (Amazon) |
| **[Google Cloud KMS](https://google.com)** | Cloud-hosted key management service supporting Customer-Managed Encryption Keys (CMEK), Cloud HSM, and External Key Manager (EKM) for Cloud SQL, Spanner, AlloyDB, and BigQuery. | **$0.06/month** per active software key version ($1.00/mo for Cloud HSM) + **$0.03 per 10,000 operations**. | **100 active key versions/month** & **10,000 cryptographic operations/month** free forever (via Cloud KMS Autokey). | **~$2.1T+ market cap** (Alphabet / Google) |
| **[Thales CipherTrust Data Security Platform](https://thalesgroup.com)** | Enterprise data-centric security platform offering transparent file/database encryption, centralized enterprise key management (KMIP), and format-preserving tokenization. | Starts at **€165/month** for modular cloud encryption services via Thales Data Protection on Demand (DPoD). | **30-day free trial** for standard DPoD cloud services (**90-day trial** for select add-ons); **free-forever** Community Edition for dev/test. | **~$55B–$58B market cap** (€22.14B 2025 revenue) |
| **[MongoDB Atlas Encryption at Rest (with BYOK/KMIP)](https://mongodb.com)** | Managed database encryption platform combining native storage-engine encryption with Customer-Managed Keys (CMK) via AWS KMS, Azure Key Vault, Google Cloud KMS, and KMIP-compliant HSMs, alongside Queryable Encryption. | Flex tier starts at **$0.011/hour** (~$8–$30/month); Dedicated (M10+) starts at **$0.08/hour** (~$57/month). | **M0 Free Cluster** free forever: **512 MB storage**, shared RAM, and shared vCPU. | **~$21B–$27B market cap** ($2.46B FY26 revenue) |
| **[HCP Vault (HashiCorp Cloud Platform)](https://hashicorp.com)** | Managed enterprise secrets management and Encryption-as-a-Service platform providing dynamic database credentials, transit encryption, and centralized key lifecycle management. | Development tier starts at **$0.62/hour** (~$45/month, max 25 clients); Essentials starts at **$1.58/hour** + **$72.92/month per client**. | **$500 HCP trial credit** for new accounts (no permanent free tier for managed HCP Vault). | **$6.4B acquisition** by IBM (2025); ~$500M–$600M revenue |
| **[Fortanix Data Security Manager (DSM)](https://fortanix.com)** | Unified HSM and Key Management Service powered by Confidential Computing that delivers centralized key lifecycle management, KMIP integration, and tokenization for enterprise databases. | Custom annual/monthly SaaS subscription (1-year minimum term for production; quote-based by metered crypto operations). | **30-day free trial** of DSM SaaS (Enterprise tier capabilities, no credit card required). | **~$360M–$460M valuation** (~$25M–$55M est. revenue) |
| **[Skyflow](https://skyflow.com)** | Zero-trust Data Privacy Vault delivered as an API that isolates, encrypts, tokenizes, and governs PII/PHI separately from core application databases. | Quote-based enterprise annual contracts (varies by data subjects protected and deployment scope). | **Free "Try Account"** for non-production proof-of-concept evaluation with mock/test data (request-gated). | **~$120M–$180M valuation** (~$19.8M–$24.5M est. revenue) |
| **[Evervault](https://evervault.com)** | Developer-focused encryption infrastructure providing transparent encryption proxies, secure enclaves, and field-level encryption SDKs so sensitive database columns remain encrypted at all times. | Platform plan starts at **$995/month + usage** (historical baseline Pro tiers from **$395/month**; ~$0.005/decrypt). | **Free Sandbox account** with no time limit: unlimited encryptions, ~5,000 decrypts, and restricted team seats. | **~$100M valuation** (2026 Series B; ~$2.4M est. revenue) |
| **[Baffle](https://baffle.io)** | No-code data protection and encryption-in-use platform acting as a transparent reverse proxy in front of cloud and on-premises databases to enforce column-level encryption and dynamic masking. | Quote-based enterprise licensing (varies by protected data sources, cloud databases, and compliance scope). | **30-day free trial** available for specific cloud data de-identification and AWS Marketplace deployments. | **~$80M valuation** (~$3.3M–$7.6M est. revenue) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub_Stars.*

- **[LocalStack](https://github.com/localstack/localstack)** [![GitHub_Stars](https://img.shields.io/github/stars/localstack/localstack?style=social&color=white)](https://github.com/localstack/localstack/stargazers)  
  Open-source local cloud emulator providing a complete AWS KMS API implementation for developing and testing envelope database encryption offline.

- **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)** [![GitHub_Stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=social&color=white)](https://github.com/dani-garcia/vaultwarden/stargazers)  
  Lightweight, open-source self-hosted credential vault server written in Rust for securely storing and sharing root database master keys and recovery tokens.

- **[Infisical](https://github.com/Infisical/infisical)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Open-source secret management and KMS platform for syncing encrypted database credentials, dynamic secrets, and envelope encryption keys across teams and infrastructure.

- **[SOPS (Secrets OPerationS)](https://github.com/getsops/sops)** [![GitHub_Stars](https://img.shields.io/github/stars/getsops/sops?style=social&color=white)](https://github.com/getsops/sops/stargazers)  
  CNCF open-source editor of encrypted files that supports YAML, JSON, ENV, INI, and binary formats and encrypts with AWS KMS, GCP KMS, Azure Key Vault, age, and PGP.

- **[Age](https://github.com/FiloSottile/age)** [![GitHub_Stars](https://img.shields.io/github/stars/FiloSottile/age?style=social&color=white)](https://github.com/FiloSottile/age/stargazers)  
  Simple, modern, and secure open-source file and database dump encryption tool featuring small explicit keys, zero configuration, and SSH/plugin key support.

- **[cert-manager](https://github.com/cert-manager/cert-manager)** [![GitHub_Stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers)  
  Cloud-native Kubernetes controller that automates issuing, renewing, and rotating TLS certificates for encrypting database connections in transit.

- **[Sealed Secrets (Bitnami)](https://github.com/bitnami-labs/sealed-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/bitnami-labs/sealed-secrets?style=social&color=white)](https://github.com/bitnami-labs/sealed-secrets/stargazers)  
  Kubernetes controller and CLI allowing teams to safely encrypt database connection strings and master encryption keys into GitOps repositories using asymmetric cryptography.

- **[smallstep/certificates](https://github.com/smallstep/certificates)** [![GitHub_Stars](https://img.shields.io/github/stars/smallstep/certificates?style=social&color=white)](https://github.com/smallstep/certificates/stargazers)  
  Private certificate authority (`step-ca`) and ACME server for automating short-lived mTLS certificates for PostgreSQL, MySQL, and distributed databases.

- **[SQLCipher](https://github.com/sqlcipher/sqlcipher)** [![GitHub_Stars](https://img.shields.io/github/stars/sqlcipher/sqlcipher?style=social&color=white)](https://github.com/sqlcipher/sqlcipher/stargazers)  
  Open-source extension to SQLite providing transparent 256-bit AES encryption of database files for embedded and mobile applications.

- **[MariaDB File Key Management Plugin](https://github.com/MariaDB/server)** [![GitHub_Stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers)  
  Built-in open-source encryption plugin enabling Data-at-Rest Encryption for InnoDB tablespaces and binary logs.

- **[External Secrets Operator (ESO)](https://github.com/external-secrets/external-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/external-secrets/external-secrets?style=social&color=white)](https://github.com/external-secrets/external-secrets/stargazers)  
  Kubernetes operator that synchronizes database credentials and encryption keys from external KMS and secret stores into Kubernetes Secrets with automated rotation.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Open-source, Linux Foundation-backed fork of HashiCorp Vault providing secrets management, Encryption-as-a-Service (Transit engine), dynamic database credential rotation, and KMIP/KMS capabilities.

- **[gocryptfs](https://github.com/rfjakob/gocryptfs)** [![GitHub_Stars](https://img.shields.io/github/stars/rfjakob/gocryptfs?style=social&color=white)](https://github.com/rfjakob/gocryptfs/stargazers)  
  Encrypted overlay filesystem written in Go used to transparently encrypt underlying database data directories on Linux hosts.

- **[Google Tink](https://github.com/google/tink)** [![GitHub_Stars](https://img.shields.io/github/stars/google/tink?style=social&color=white)](https://github.com/google/tink/stargazers)  
  Multi-language, cross-platform open-source cryptographic library built by Google security engineers providing misuse-resistant APIs for AEAD encryption, deterministic encryption, and KMS envelope wrapping.

- **[SPIFFE & SPIRE](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  
  CNCF open-source workload identity and short-lived X.509 certificate authority framework enabling automated mutual TLS (mTLS) encryption in transit between services and databases.

- **[Acra (Cossack Labs)](https://github.com/cossacklabs/acra)** [![GitHub_Stars](https://img.shields.io/github/stars/cossacklabs/acra?style=social&color=white)](https://github.com/cossacklabs/acra/stargazers)  
  Open-source database security suite and cryptographic proxy providing transparent field-level encryption, searchable encryption, SQL firewalling, and intrusion detection for PostgreSQL and MySQL.

- **[Percona Server Keyring Plugins](https://github.com/percona/percona-server)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-server?style=social&color=white)](https://github.com/percona/percona-server/stargazers)  
  Open-source keyring plugins (`keyring_vault`, `keyring_kmip`, `keyring_file`) bringing enterprise TDE to MySQL community deployments.

- **[Themis (Cossack Labs)](https://github.com/cossacklabs/themis)** [![GitHub_Stars](https://img.shields.io/github/stars/cossacklabs/themis?style=social&color=white)](https://github.com/cossacklabs/themis/stargazers)  
  High-level open-source cryptographic services library for securing database fields at rest and data in transit across 14+ programming languages.

- **[SoftHSMv2](https://github.com/softhsm/SoftHSMv2)** [![GitHub_Stars](https://img.shields.io/github/stars/softhsm/SoftHSMv2?style=social&color=white)](https://github.com/softhsm/SoftHSMv2/stargazers)  
  Open-source software implementation of a Hardware Security Module (HSM) accessible via PKCS#11, widely used for testing and self-hosting database master key storage.

- **[Cosmian KMS](https://github.com/Cosmian/kms)** [![GitHub_Stars](https://img.shields.io/github/stars/Cosmian/kms?style=social&color=white)](https://github.com/Cosmian/kms/stargazers)  
  High-performance open-source Key Management Server written in Rust supporting KMIP 2.1, post-quantum cryptography, PKCS#11, and database Transparent Data Encryption (TDE) integrations.

- **[pg_tde (Percona Transparent Data Encryption)](https://github.com/percona/pg_tde)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/pg_tde?style=social&color=white)](https://github.com/percona/pg_tde/stargazers)  
  Open-source Transparent Data Encryption (TDE) extension for PostgreSQL that encrypts database tables and WAL files at rest with external KMS integration (OpenBao, Vault, KMIP).

- **[PyKMIP](https://github.com/OpenKMIP/PyKMIP)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenKMIP/PyKMIP?style=social&color=white)](https://github.com/OpenKMIP/PyKMIP/stargazers)  
  Open-source Python implementation of the OASIS Key Management Interoperability Protocol (KMIP) used to broker encryption keys for MongoDB, MySQL, MariaDB, and PostgreSQL TDE.

- **[Barbican (OpenStack Key Manager)](https://github.com/openstack/barbican)** [![GitHub_Stars](https://img.shields.io/github/stars/openstack/barbican?style=social&color=white)](https://github.com/openstack/barbican/stargazers)  
  Open-source REST API service designed for the secure storage, provisioning, and lifecycle management of symmetric/asymmetric encryption keys and X.509 database certificates.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry in the appropriate section (alphabetical or sorted by Stars_Count / company size).
3. Ensure descriptions are concise, factual, and link to official documentation or GitHub repositories.
4. Open a Pull Request!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Encryption-Key-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Encryption-Key-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Database Encryption & Key Management**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security & platform engineering teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚖️ Disclaimer

Pricing, free tier limits, company valuations, and open-source Stars_Counts are subject to change over time. Always verify current pricing and licensing directly with the respective vendor or project repository before making architectural or procurement decisions.
