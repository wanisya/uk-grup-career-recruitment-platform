# Technical Stack

## UK-Grup Career & Recruitment Management Platform

This document describes the technology stack and major technical components used in the UK-Grup Career & Recruitment Management Platform.

The project combines frontend development, backend API development, database integration, access control, document processing, and on-premise application infrastructure.

The technical information presented here is intentionally kept at a high level to protect proprietary company implementation details.

---

# 1. Technology Stack Overview

| Layer | Technology | Primary Purpose |
|------|------------|-----------------|
| Frontend | React | User interface and client-side application |
| Frontend Language | JavaScript | Application logic and interaction |
| Markup | HTML | Web page structure |
| Styling | CSS | Layout and visual presentation |
| Backend | Python | Server-side application development |
| API Framework | FastAPI | REST API and backend services |
| Application Server | Uvicorn | ASGI application runtime |
| Database | MongoDB | Application data storage |
| Web Server | Nginx | Web serving and reverse proxy |
| Server OS | macOS | On-premise application server environment |
| Version Control | Git | Source code and development history |
| Testing | Pytest | Backend testing and verification |

---

# 2. High-Level Architecture

The system follows a layered web application architecture.

```text
+-------------------------------+
|             Users             |
|                               |
| Candidate / Admin / HR Staff  |
| HR Manager                    |
+---------------+---------------+
                |
                v
+-------------------------------+
|       React Frontend          |
|                               |
| UI / UX / Responsive Web      |
+---------------+---------------+
                |
                v
+-------------------------------+
|      Nginx Reverse Proxy      |
+---------------+---------------+
                |
                v
+-------------------------------+
|     FastAPI / Uvicorn         |
|                               |
| REST API / Business Logic     |
+---------------+---------------+
                |
        +-------+-------+
        |               |
        v               v
+---------------+ +---------------+
|   MongoDB     | | File / PDF    |
|   Database    | | Processing    |
+---------------+ +---------------+