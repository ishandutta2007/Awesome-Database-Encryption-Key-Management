# Awesome-Database-Encryption-Key-Management

## Top Database Encryption & Key Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Transparent Data Encryption (TDE), Field-Level Encryption, KMS, HSMs & Zero-Trust Secret Management*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Encryption & Key Management**. These tools protect sensitive data at rest, in transit, and in use through Transparent Data Encryption (TDE), Client-Side Field-Level Encryption (CSFLE), Queryable Encryption, Hardware Security Modules (HSM), envelope encryption, automated key rotation, and tokenization proxies across relational, NoSQL, and cloud-native databases.



**Examples** include MongoDB Atlas Encryption at Rest, HashiCorp Vault, AWS KMS, Google Cloud KMS, Azure Key Vault, Thales CipherTrust, Fortanix, Evervault, Skyflow, and Baffle (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, cryptographic proxies, database TDE extensions, open KMS engines, and envelope encryption SDKs — ideal for security engineers, DBAs, cryptographers, and platform architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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





## Open-Source GitHub Projects



- **[OpenBao](https://github.com)**  

  Open-source, Linux Foundation-backed fork of HashiCorp Vault providing secrets management, Encryption-as-a-Service (Transit engine), dynamic database credential rotation, and KMIP/KMS capabilities.



- **[Acra (Cossack Labs)](https://github.com)**  

  Open-source database security suite and cryptographic proxy providing transparent field-level encryption, searchable encryption, SQL firewalling, and intrusion detection for PostgreSQL and MySQL.



- **[pg_tde (Percona Transparent Data Encryption)](https://github.com)**  

  Open-source Transparent Data Encryption (TDE) extension for PostgreSQL that encrypts database tables and WAL files at rest with external KMS integration (OpenBao, Vault, KMIP).



- **[pgcrypto (PostgreSQL)](https://github.com)**  

  Core built-in PostgreSQL cryptographic module offering symmetric/asymmetric column-level encryption, PGP functions, and password hashing directly inside SQL queries.



- **[Infisical](https://github.com)**  

  Open-source secrets management and KMS platform providing dynamic database lease generation, automated key rotation, and end-to-end encrypted secret syncing for applications.



- **[Mozilla SOPS (Secrets OPerationS)](https://github.com)**  

  Open-source editor and CLI for encrypting structured configuration files and database seed secrets using AWS KMS, GCP KMS, Azure Key Vault, age, and PGP.



- **[AWS Encryption SDK](https://github.com)**  

  Open-source client-side encryption library implementing envelope encryption, data key caching, and cryptographic best practices for encrypting database payloads before storage.



- **[Google Tink](https://github.com)**  

  Multi-language, cross-platform open-source cryptographic library built by Google security engineers providing misuse-resistant APIs for AEAD encryption, deterministic encryption, and KMS envelope wrapping.



- **[Age](https://github.com)**  

  Simple, modern, and secure open-source file and database dump encryption tool featuring small explicit keys, zero configuration, and SSH/plugin key support.



- **[SoftHSMv2](https://github.com)**  

  Open-source software implementation of a Hardware Security Module (HSM) accessible via PKCS#11, widely used for testing and self-hosting database master key storage.



- **[Cosmian KMS](https://github.com)**  

  High-performance open-source Key Management Server written in Rust supporting KMIP 2.1, post-quantum cryptography, PKCS#11, and database Transparent Data Encryption (TDE) integrations.



- **[PyKMIP](https://github.com)**  

  Open-source Python implementation of the OASIS Key Management Interoperability Protocol (KMIP) used to broker encryption keys for MongoDB, MySQL, MariaDB, and PostgreSQL TDE.



- **[Barbican (OpenStack Key Manager)](https://github.com)**  

  Open-source REST API service designed for the secure storage, provisioning, and lifecycle management of symmetric/asymmetric encryption keys and X.509 database certificates.



- **[SPIFFE & SPIRE](https://github.com)**  

  CNCF open-source workload identity and short-lived X.509 certificate authority framework enabling automated mutual TLS (mTLS) encryption in transit between services and databases.



- **[cert-manager](https://github.com)**  

  Cloud-native Kubernetes controller that automates issuing, renewing, and rotating TLS certificates for encrypting database connections in transit.



- **[Sealed Secrets (Bitnami)](https://github.com)**  

  Kubernetes controller and CLI allowing teams to safely encrypt database connection strings and master encryption keys into GitOps repositories using asymmetric cryptography.



- **[External Secrets Operator (ESO)](https://github.com)**  

  Kubernetes operator that synchronizes database credentials and encryption keys from external KMS and secret stores into Kubernetes Secrets with automated rotation.



- **[Themis (Cossack Labs)](https://github.com)**  

  High-level open-source cryptographic services library for securing database fields at rest and data in transit across 14+ programming languages.



- **[Vaultwarden](https://github.com)**  

  Lightweight, open-source self-hosted credential vault server written in Rust for securely storing and sharing root database master keys and recovery tokens.



- **[KMS-Lite / LocalStack KMS](https://github.com)**  

  Open-source local cloud emulator providing a complete AWS KMS API implementation for developing and testing envelope database encryption offline.



### Additional Strong Open-Source Options



- **[MariaDB File Key Management Plugin](https://github.com)** — Built-in open-source encryption plugin enabling Data-at-Rest Encryption for InnoDB tablespaces and binary logs.

- **[Percona Server Keyring Plugins](https://github.com)** — Open-source keyring plugins (`keyring_vault`, `keyring_kmip`, `keyring_file`) bringing enterprise TDE to MySQL community deployments.

- **[SQLCipher](https://github.com)** — Open-source extension to SQLite providing transparent 256-bit AES encryption of database files for embedded and mobile applications.

- **[gocryptfs](https://github.com)** — Encrypted overlay filesystem written in Go used to transparently encrypt underlying database data directories on Linux hosts.
