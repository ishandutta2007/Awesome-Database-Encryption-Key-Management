# Awesome-Database-Encryption-Key-Management

# Top Database Encryption & Key Management Ecosystem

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

- **[MongoDB Atlas Encryption at Rest (with BYOK/KMIP)](https://mongodb.com)**  
  Managed database encryption platform combining native storage-engine encryption with Customer-Managed Keys (CMK) via AWS KMS, Azure Key Vault, Google Cloud KMS, and KMIP-compliant HSMs, alongside Queryable Encryption.

- **[HCP Vault (HashiCorp Cloud Platform)](https://hashicorp.com)**  
  Managed enterprise secrets management and Encryption-as-a-Service platform providing dynamic database credentials, transit encryption, and centralized key lifecycle management.

- **[AWS Key Management Service (AWS KMS)](https://amazon.com)**  
  Fully managed cloud key management service integrated natively with Amazon RDS, Aurora, DynamoDB, Redshift, and DocumentDB using FIPS 140-3 validated hardware security modules.

- **[Google Cloud KMS](https://google.com)**  
  Cloud-hosted key management service supporting Customer-Managed Encryption Keys (CMEK), Cloud HSM, and External Key Manager (EKM) for Cloud SQL, Spanner, AlloyDB, and BigQuery.

- **[Azure Key Vault](https://microsoft.com)**  
  Cloud service for securely storing and managing cryptographic keys, secrets, and TLS certificates used by Azure SQL, Cosmos DB, and Azure Database for PostgreSQL/MySQL.

- **[Thales CipherTrust Data Security Platform](https://thalesgroup.com)**  
  Enterprise data-centric security platform offering transparent file/database encryption, centralized enterprise key management (KMIP), and format-preserving tokenization.

- **[Fortanix Data Security Manager (DSM)](https://fortanix.com)**  
  Unified HSM and Key Management Service powered by Confidential Computing that delivers centralized key lifecycle management, KMIP integration, and tokenization for enterprise databases.

- **[Evervault](https://evervault.com)**  
  Developer-focused encryption infrastructure providing transparent encryption proxies, secure enclaves, and field-level encryption SDKs so sensitive database columns remain encrypted at all times.

- **[Skyflow](https://skyflow.com)**  
  Zero-trust Data Privacy Vault delivered as an API that isolates, encrypts, tokenizes, and governs PII/PHI separately from core application databases.

- **[Baffle](https://baffle.io)**  
  No-code data protection and encryption-in-use platform acting as a transparent reverse proxy in front of cloud and on-premises databases to enforce column-level encryption and dynamic masking.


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
