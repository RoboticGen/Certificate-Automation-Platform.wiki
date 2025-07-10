## 5.1 Performance Requirements

- The system shall be capable of generating at least **50 certificates per minute** on a machine with a 4-core CPU and 8 GB RAM.
- The certificate verification process shall return a result within **1 second** on average.
- PDF merging and ZIP creation should complete within **30 seconds** for up to 100 certificates.

---

## 5.2 Safety Requirements

- The system must automatically **recover gracefully** from failures during certificate generation or file upload.
- Temporary files shall be cleaned up periodically to avoid excessive disk usage.
- Regular backups or export options should be provided for generated metadata and configurations.

---

## 5.3 Security Requirements

- All data transactions must be performed over **TLS/HTTPS**.
- The **private key** used for digital signing must be securely stored using OS-level protections or encrypted file storage.
- Public verification must ensure:
  - UUIDs are not guessable.
  - Signature verification is tamper-proof.
- Only authenticated officers may access certificate generation endpoints.
- Audit logs should track who generated certificates and when (optional future feature).

---

## 5.4 Software Quality Attributes

- **Usability:** The system will have an intuitive web UI for institute officers and public users.
- **Reliability:** The system ensures at least **99% uptime** and handle common error cases.
- **Maintainability:** Modular codebase with clean separation of frontend, backend, and certificate engine logic.
- **Portability:** Will be be deployed on cloud services (e.g., Vercel).
- **Testability:** Functional units will be covered with automated tests, especially for certificate generation and signature verification.

---

## 5.5 Business Rules

- Certificate filenames will follow the format: `<name>_<uuid>.pdf`
- Field values in certificates should exactly match values from the uploaded CSV (no transformation).
- Officers are only allowed to use templates and CSVs associated with their institution’s domain (if multi-tenant).
- Generated certificates and metadata must be retained for **7 days** before automatic cleanup.