### Critical

- **TBD-1:** Selection of hosting platform for deployment  
  Options: Vercel (for frontend), AWS EC2 on DigitalOcean for backend.

- **TBD-2:** Digital signature key management  
  How will private keys be stored securely?  
  **Self-hosted Vault (e.g., HashiCorp Vault)** :   
     - Store and manage the private key securely using a self-hosted Vault instance.
     - Offers secret versioning, access control, and API-based retrieval.
     - Suitable if multiple users or automation scripts need access.

---

### Functional

- **TBD-3:** User authentication and roles  
  Current prototype assumes officers are implicitly authorized. In production, role-based access control (RBAC) may be needed.

- **TBD-4:** Certificate revocation  
  How to handle requests to revoke/disable issued certificates post-verification?

- **TBD-5:** QR code styling  
  Should certificates use default QR codes or customized ones (e.g., with logos, rounded shapes)?

---

### UI/UX

- **TBD-6:** Drag-and-drop editor enhancement  
  Current MVP may use pixel inputs; adding true drag/drop via HTML5 canvas or DnD library would improve usability.

- **TBD-7:** Dark mode support for dashboard

---

### Operational

- **TBD-8:** Logging system  
  Where and how are logs stored? Should logs be downloadable from the admin dashboard?

- **TBD-9:** File cleanup and retention policy  
  Whether to auto-delete files older than 7 days, and how to notify users or admins.

---

### Future Ideas (Optional)

- **TBD-10:** Email delivery system  
  Send certificates to recipients automatically using SMTP/Mailgun integration.

- **TBD-11:** Multi-language / Unicode template rendering

---