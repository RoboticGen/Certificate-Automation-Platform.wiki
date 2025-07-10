## 3.1 User Interfaces

### Certificate Template Uploader
- Allows institute officers to upload PNG templates via a web form.
- Displays a real-time preview of the uploaded template.

### Field Position Editor
- Provides drag-and-drop or pixel input to position:
  - Recipient Name
  - Program or Achievement Name
  - Issue Date
  - QR Code

### CSV Upload and Certificate Status Viewer
- Upload interface for CSV files containing fields like `name`, `program`, and `issue_date`.
- Displays progress/status of generated certificates with preview/download options.

### Public Certificate Verification Page
- Minimalist UI for public users to view:
  - Certificate preview
  - Certificate metadata
  - Authenticity status (“Valid” or “Tampered”)
- Accessible via a URL like:  
  `https://certificate.roboticgen.co/verify/<uuid>`

## 3.2 Hardware Interfaces
- None explicitly required.
- Designed for use on standard desktops, laptops, and tablets.

## 3.3 Software Interfaces

| Interface | Description |
|----------|-------------|
| **Google Drive API (PyDrive)** | Used to upload final certificates (PDF/ZIP) to centralized cloud storage. |
| **SQLite** | Local database for metadata like UUID, filename, digital signature, verification status. |
| **Pillow (PIL)** | For high-resolution image manipulation and text rendering on templates. |
| **qrcode** | Generates QR codes containing UUID-based verification URLs. |
| **cryptography** | Handles RSA-based certificate signing and verification. |

## 3.4 Communications Interfaces

### API Endpoints
All API routes are exposed over HTTPS:

- `POST /api/template` – Upload template
- `POST /api/template/config` – Save field layout configuration
- `POST /api/csv-upload` – Upload and parse CSV
- `POST /api/generate` – Trigger certificate generation
- `GET /api/verify/<uuid>` – Public verification endpoint

### Optional Future Interfaces
- **Websockets** – For real-time status updates during bulk generation.
- **Email Notifications** – For notifying users after generation or verification.