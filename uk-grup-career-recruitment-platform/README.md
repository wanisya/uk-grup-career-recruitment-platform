# UK-Grup Career & Recruitment Management Platform

> Enterprise recruitment and career management platform enhanced and prepared for production deployment.

![Project Status](https://img.shields.io/badge/Status-Production%20Ready-success)
![Frontend](https://img.shields.io/badge/Frontend-React-blue)
![Backend](https://img.shields.io/badge/Backend-FastAPI%20%7C%20Python-blue)
![Database](https://img.shields.io/badge/Database-MongoDB-green)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Nginx-orange)

---

## Overview

The UK-Grup Career & Recruitment Management Platform is a web-based recruitment system designed to support the company's hiring process, from job publication and candidate applications to recruitment management and employee hiring.

The project was based on an existing system foundation.

My responsibility was to significantly improve, extend, and prepare the system for production use according to the company's operational and recruitment requirements.

The work covered the full application stack, including frontend development, backend development, database integration, role-based access control, recruitment workflows, UI/UX improvements, responsive design, server infrastructure, deployment, backup, and recovery workflows.

---

## My Role

**Sole Full-Stack Developer**

I was responsible for the end-to-end technical development and improvement of the recruitment platform, working across:

- Frontend development
- Backend development
- REST API development
- Database integration
- Recruitment workflow implementation
- Role-based access control
- UI/UX improvement
- Responsive web development
- Application server configuration
- Nginx configuration
- Deployment workflow
- Health checking
- Backup and recovery
- Bug fixing and system refinement

---

## Project Context

The platform already had an existing implementation before my development work.

The main engineering challenges included:

- Existing bugs and inconsistent behavior
- Missing or incomplete recruitment features
- Recruitment workflows that needed to be adapted to company requirements
- UI/UX limitations
- Responsive layout issues
- Backend workflow improvements
- Access control and role management
- Production infrastructure preparation

The development process focused on transforming the existing foundation into a more reliable, maintainable, and production-ready recruitment platform.

---

# Key Contributions

## 1. Full-Stack Application Development

Worked across both frontend and backend layers to integrate the recruitment platform into a complete application workflow.

### Frontend

- Career and job listing interface
- Candidate-facing recruitment interface
- Job detail pages
- Recruitment management interfaces
- Admin dashboard
- HR management interfaces
- Responsive layout improvements
- UI/UX refinement
- Mobile interface optimization

### Backend

- REST API development and integration
- Recruitment workflow processing
- Candidate application management
- Application status management
- Role-based access control
- Permission management
- Audit logging
- File and document handling
- PDF processing
- Education data management
- Backup-related functionality

---

# Recruitment Roles

The system supports multiple user roles with different responsibilities.

| Role | Main Responsibility |
|------|---------------------|
| Candidate | Browse jobs, submit applications, and track application progress |
| Admin | Manage system and recruitment administration |
| HR Staff | Operate recruitment processes and manage candidates |
| HR Manager | Review and manage recruitment decisions |

Role-based access ensures that each user type receives access to the functionality appropriate to their responsibilities.

---

# Core System Capabilities

- Recruitment and job management
- Career website
- Candidate application management
- Recruitment workflow processing
- Application status tracking
- Role-Based Access Control (RBAC)
- Permission management
- Audit logging
- Education data management
- File and document handling
- PDF processing
- REST API services
- Database integration
- Backup and storage management
- Recruitment administration
- HR management workflows
- Responsive web interface

---

# Technical Stack

## Frontend

- React
- JavaScript
- HTML
- CSS
- Responsive Web Design

## Backend

- Python
- FastAPI
- Uvicorn
- REST API

## Database

- MongoDB

## Infrastructure

- macOS
- On-Premise Application Server
- Nginx
- FastAPI / Uvicorn
- MongoDB

## Engineering

- Role-Based Access Control
- Permission Management
- API Integration
- File Handling
- PDF Processing
- Audit Logging
- Deployment
- Health Checking
- Backup
- Recovery
- Rollback

---

# System Architecture

The application follows a layered architecture connecting the user-facing application with the backend API, database, file storage, and backup mechanisms.

![System Architecture](architecture/system-architecture.png)

### High-Level Flow

```text
Users
  |
  v
React Frontend
  |
  v
Nginx Reverse Proxy
  |
  v
FastAPI / Uvicorn
  |
  +--------------------+
  |                    |
  v                    v
MongoDB          File / PDF Storage
  |
  v
Backup & Recovery