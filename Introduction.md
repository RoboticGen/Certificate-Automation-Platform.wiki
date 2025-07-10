## 1.1 Purpose
This SRS defines the complete set of functional and non-functional requirements for the development of a Certificate Automation Platform. This system is designed to modernize the certificate issuing process for educational and training institutions by automating template customization, batch certificate creation, digital signing, and QR-code-based verification.

## 1.2 Document Conventions
- All functional requirements are prefixed with "REQ-" followed by a unique number.
- Key terms are bolded for emphasis.
- URLs are presented in standard format (e.g., https://certificate.roboticgen.co/verify/<uuid>).
- Placeholder variables are enclosed in angle brackets (e.g., `<uuid>`).

## 1.3 Intended Audience and Reading Suggestions
This document is intended for the following stakeholders:
- **Software Developers**: To understand the implementation specifications and constraints.
- **Testers**: To formulate test plans and verify compliance with specified behavior.
- **Project Managers**: To monitor scope, timeline, and ensure delivery meets the institute's requirements.
- **Institute Officers**: As key users, for feedback during design and acceptance phases.

### Suggested Reading Path
- Sections 1 and 2 for a broad understanding.
- Sections 3 and 4 for implementation and testing details.
- Sections 5 and 6 for quality and compliance.

## 1.4 Product Scope
The product is a web-based certificate automation system that enables authorized personnel to design, generate, sign, export, and verify certificates for academic programs and events. It integrates modern features such as blockchain-style UUID verification, QR code scanning, digital signatures, and centralized certificate storage. It enhances security, reduces manual effort, and provides a tamper-evident mechanism for verifying credentials.

## 1.5 References
- Software Developer Interview Task – https://roboticgen.notion.site/software-dev-interview-task  
- [FastAPI Documentation](https://fastapi.tiangolo.com)  
- [Next.js Documentation](https://nextjs.org/docs)  
- [Tailwind CSS](https://tailwindcss.com)  
- [Pillow (PIL)](https://pillow.readthedocs.io)  
- [Cryptography Library](https://cryptography.io)  
- [PyDrive](https://pythonhosted.org/PyDrive)