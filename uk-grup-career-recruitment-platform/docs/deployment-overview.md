# Deployment Overview

## UK-Grup Career & Recruitment Management Platform

This document provides a high-level overview of the deployment and infrastructure environment used to run the UK-Grup Career & Recruitment Management Platform.

The deployment environment was prepared and configured as part of the project's infrastructure development work.

For security and confidentiality reasons, production credentials, internal addresses, private configuration files, and company-specific infrastructure details are intentionally excluded.

---

# 1. Deployment Overview

The recruitment platform is deployed using an on-premise application server environment.

The main components are:

```text
+----------------------+
|        Client        |
| Browser / User       |
+----------+-----------+
           |
           v
+----------------------+
|        Nginx         |
|    Web Server /      |
|    Reverse Proxy     |
+----------+-----------+
           |
           v
+----------------------+
|  FastAPI / Uvicorn   |
|  Application Server  |
+----------+-----------+
           |
           v
+----------------------+
|       MongoDB        |
|       Database       |
+----------------------+