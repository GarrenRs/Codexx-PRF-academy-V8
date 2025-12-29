# Codexx Dev Portfolio Platform

## Overview
A professional portfolio website with an integrated admin dashboard for managing content. It provides a secure, modern, and production-ready platform for developers to showcase their work, manage clients, generate CVs, track visitors, and handle messages. The platform supports multiple themes, offers robust security features, and includes subscription management with payment processing capabilities.

## User Preferences
- Clean, professional setup
- All necessary tools fully functional
- Production-ready configuration
- Security best practices implemented
- Per-user data isolation (complete multi-tenant support)
- Each portfolio owner receives their own notifications (Telegram/Email)
- Messages route to correct portfolio owner, not global admin

## System Architecture
The platform is built with Flask (Python 3.11) and Jinja2 for templating. It utilizes Bootstrap 5 and custom CSS for a modern, multi-themed UI/UX (e.g., luxury-gold, modern-dark). Data is stored in a JSON file (`data.json`), with automatic hourly backups. Authentication is session-based with Werkzeug password hashing. PDF generation is handled by WeasyPrint. The system includes comprehensive content management for portfolio sections (hero, about, skills, projects, contact), full CRUD for client tracking, CV generation, visitor analytics, and message management. New features include secure payment processing, subscription management, and a professional upgrade/pricing page. A critical architectural decision is the implementation of a per-user notification system (Telegram/SMTP) and per-portfolio message routing, ensuring data isolation and personalized communication. Security features include file upload validation, rate limiting, IP logging, XSS, and CSRF protection. The application is designed for production deployment using Gunicorn.

## External Dependencies
- **Backend Framework**: Flask 3.1.1
- **Templating Engine**: Jinja2
- **Styling Framework**: Bootstrap 5
- **PDF Generation**: WeasyPrint 65.1
- **Authentication**: Werkzeug (for password hashing)
- **Data Storage**: JSON file-based storage (`data.json`)
- **Scheduler**: APScheduler
- **Production Server**: Gunicorn
- **Email Integration**: SMTP
- **Messaging Integration**: Telegram Bot API (optional)