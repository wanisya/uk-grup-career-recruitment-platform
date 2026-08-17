# Project Overview

## UK-Grup Career & Recruitment Management Platform

The UK-Grup Career & Recruitment Management Platform is an internal and public-facing web application designed to support the company's recruitment and career management process.

The platform connects job seekers with available opportunities while providing internal recruitment teams with tools to manage job openings, candidate applications, recruitment stages, and hiring activities.

---

## 1. Project Background

The project was based on an existing web application foundation.

Although the initial system already provided the basic structure of a career and recruitment platform, it required substantial improvement before it could be used effectively for the company's operational requirements.

The existing implementation contained several areas that required further engineering work, including:

- Application bugs
- Incomplete or missing functionality
- Recruitment workflow limitations
- User interface inconsistencies
- Responsive layout issues
- Backend workflow improvements
- Access control requirements
- Administrative and HR management requirements
- Production infrastructure preparation

The development effort therefore focused on improving and extending the existing platform rather than creating an entirely new application from scratch.

---

# 2. Project Objective

The primary objective was to transform the existing recruitment website into a more complete and operational recruitment management platform.

The development focused on four major areas:

### Application Development

Improve and extend the frontend and backend functionality of the existing system.

### Recruitment Workflow

Adapt the application workflow to better support the company's actual recruitment process.

### User Experience

Improve the visual interface, usability, responsive behavior, and information hierarchy.

### Infrastructure

Prepare and configure the server environment required to operate the application in a production environment.

---

# 3. Development Scope

The development scope covered multiple layers of the application.

```text
+-----------------------------+
|       Career Website        |
|       Candidate Side        |
+-------------+---------------+
              |
              v
+-----------------------------+
|       React Frontend        |
+-------------+---------------+
              |
              v
+-----------------------------+
|      REST API / FastAPI     |
+-------------+---------------+
              |
              v
+-----------------------------+
|          MongoDB            |
+-----------------------------+

Infrastructure:

Nginx
FastAPI / Uvicorn
MongoDB
On-Premise macOS Server