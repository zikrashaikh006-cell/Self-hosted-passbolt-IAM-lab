# Self-Hosted Enterprise Password Manager (Passbolt CE & Docker)

An open-source, self-hosted **Passbolt Community Edition (CE)** enterprise credential vault deployed inside isolated Docker containers backed by MariaDB to enforce **end-to-end zero-knowledge encryption** for shared infrastructure secrets.

---

## 📄 Project Documentation
* **[Full Technical Report (PDF)](docs/Zikraa Abdul Rehiman_Passbolt_IAM_Report.pdf)** — Complete architecture breakdown, CLI provisioning steps, cryptographic controls, and lab validation screenshots.

---

## 1. Executive Summary & Security Objective
In corporate environments, storing shared infrastructure credentials (such as VPN gateways, cloud consoles, and internal servers) in plain-text spreadsheets or unencrypted notes creates severe insider and external breach risks.

* **Zero-Knowledge Encryption:** All encryption and decryption occur client-side inside the browser extension using the user's local **OpenPGP Private Key** and master passphrase.
* **Database Confidentiality:** The backend MariaDB database only ever receives and stores encrypted PGP ciphertext—never plaintext passwords.
* **Host Isolation:** Running Passbolt inside isolated Docker containers prevents host OS conflicts and keeps sensitive services contained on a private bridge network.

---

## 2. System Architecture & Stack

| Component | Technology Used | Security & Functional Role |
| :--- | :--- | :--- |
| **Application Tier** | Passbolt CE (Docker Image) | Serves the web interface and REST API over HTTPS using a self-signed SSL certificate (`https://passbolt.local`). |
| **Database Tier** | MariaDB (Docker Image) | Stores encrypted PGP ciphertext, user metadata, and access control lists inside isolated Docker persistent volumes. |
| **Client Endpoint** | Passbolt Browser Extension | Generates 4096-bit OpenPGP keypairs, decrypts vault secrets locally in memory, and enforces anti-phishing token checks. |
| **Container Network** | Docker Compose Bridge | Isolates internal container communication from the host Windows OS while exposing only required local ports. |

---

## 3. Implementation & Deployment Steps

### Phase 1: Container Orchestration
```powershell
mkdir D:\Passbolt-Lab
cd D:\Passbolt-Lab
curl.exe -LO https://passbolt.com
docker compose -f docker-compose-ce.yaml up -d
```

### Phase 2: CLI Administrator Provisioning & Local DNS Resolution
Provisioned the initial administrator account directly inside the running container via CakePHP CLI and mapped `passbolt.local` to `127.0.0.1` in the Windows `hosts` file:
```powershell
docker compose -f docker-compose-ce.yaml exec passbolt su -m -c "/usr/share/php/passbolt/bin/cake passbolt register_user -u admin@lab.local -f Zikra -l Shaikh -r admin" -s /bin/sh www-data
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value "`n127.0.0.1 passbolt.local"
```

### Phase 3: Cryptographic Hardening & Lab Validation
* **OpenPGP Keypair & Passphrase:** Bound a personal OpenPGP keypair to the browser extension protected by a strong master passphrase.
* **Offline Recovery Kit:** Exported and archived the private key recovery kit offline to prevent permanent cryptographic lockout.
* **Anti-Phishing Security Token:** Configured a visual color-and-code token (`DLN`) displayed on every passphrase prompt to defend against phishing clones.
* **Operational Hygiene:** Spun down active containers (`docker compose -f docker-compose-ce.yaml down`) upon completion to release host RAM while preserving encrypted state in persistent volumes.
