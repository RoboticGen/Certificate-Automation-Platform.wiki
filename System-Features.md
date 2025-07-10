## 4.1 Template Upload and Layout Customization

**Priority:** High

### Description
This feature allows institute officers to upload a certificate template (PNG) and visually configure the layout of the fields.

### Stimulus/Response
- Officer uploads PNG → preview is displayed.
- Officer places fields via drag-and-drop or pixel inputs → coordinates are stored.

### Functional Requirements
- **REQ-1:** The system shall allow uploading PNG templates.
- **REQ-2:** The system shall allow positioning of fields: Name, Program, Date, QR Code.
- **REQ-3:** The layout configuration shall be saved and retrievable for future use.

---

## 4.2 Bulk Certificate Generation

**Priority:** High

### Description
Generates personalized certificates using recipient data from an uploaded CSV file.

### Stimulus/Response
- Officer uploads CSV file → system parses each row and starts generating certificates.

### Functional Requirements
- **REQ-4:** The system shall parse uploaded CSV files with fields: `name`, `program`, `issue_date`.
- **REQ-5:** The system shall generate a deterministic UUID for each certificate.
- **REQ-6:** The system shall generate a QR code from the UUID linking to the verification URL.
- **REQ-7:** The system shall embed the name, program, date, and QR code into the template.
- **REQ-8:** The system shall export each certificate as a high-resolution PNG and PDF.
- **REQ-9:** The system shall digitally sign each certificate’s hash using a private key.

---

## 4.3 Certificate Packaging and Storage

**Priority:** Medium

### Functional Requirements
- **REQ-10:** The system shall merge all certificate PDFs into one compiled document.
- **REQ-11:** The system shall compress all certificate files into a ZIP archive.
- **REQ-12:** The system shall upload the final ZIP and merged PDF to a designated Google Drive folder.

---

## 4.4 Public Certificate Verification

**Priority:** High

### Description
This feature provides public verification of certificates through a QR scan or UUID-based URL.

### Functional Requirements
- **REQ-13:** The system shall accept a UUID through a verification URL or scanned QR.
- **REQ-14:** The system shall retrieve the certificate metadata based on the UUID.
- **REQ-15:** The system shall verify the digital signature using a public key.
- **REQ-16:** The system shall display the certificate details along with a \"Valid\" or \"Tampered\" authenticity status.