# StudentsMart + StudentSmart - Integrated Platform

## Overview
This platform integrates two core functionalities: **StudentsMart**, a campus marketplace for buying, selling, and renting items among students, and **StudentSmart**, a professional hiring platform connecting students with internships and companies. Built with Python Flask, it provides a unified solution for both student marketplace needs and career development, aiming to be a comprehensive ecosystem for higher education students.

## Recent Updates (November 2025)
- ✅ Integrated complete StudentSmart super admin system with 17 routes at `/super-admin/*` prefix
- ✅ Fixed /internships page crash by implementing student_profile route
- ✅ Added "Companies" and "Internships" navigation links to homepage
- ✅ Enabled CSRF protection across 32+ forms (student, company, admin)
- ✅ Moved all admin templates to `templates/admin/` folder
- ✅ 100% test pass rate (27/27 tests) - platform production-ready

## User Preferences
- Stack: Python Flask + HTML/CSS/JS
- Database: SQLite (current) → PostgreSQL (production via Replit)
- Design: Professional, Toptal-inspired aesthetic
- Focus: Clean code, comprehensive admin controls, scalability, security

## System Architecture

### Technology Stack
- **Backend**: Python Flask 3.x
- **Database**: SQLite (development) with PostgreSQL support for production
- **Authentication**: Dual authentication for students and companies (Email/Password OR Google OAuth 2.0 via Authlib); Username/password for admin users. Secure password hashing with Werkzeug. Session-based user type tracking (student/company/admin/super_admin).
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5
- **Image Processing**: Pillow (PIL)
- **Forms**: Flask-WTF with CSRF protection (ENABLED)
- **Server**: Gunicorn with reload support on port 5000

### Key Features

#### For Students:
- **Dual Authentication**: Email & Password OR Google OAuth.
- **Multi-step Onboarding**: 5-step profile creation including personal info, education, work experience, skills, and file uploads (photo, resume).
- **Professional Profile Pages**: Toptal-style resume display.
- **Internship Portal**: Browse and apply to opportunities, track application status.
- **Dashboard**: Profile completion and activity overview.

#### For Companies:
- **Dual Authentication**: Email & Password OR Google OAuth.
- **Company Registration**: Complete profile with business details and logo upload.
- **Job/Internship Posting**: Create and manage postings with view tracking.
- **Dashboard**: Overview of job posts, applications, and view counts.
- **Application Management**: View applications, access student profiles, and track status.

#### For Admins:
- **Two Admin Systems**:
  - **Marketplace Admin** (at `/admin/*`): Manages StudentsMart marketplace features (items, transactions)
  - **Super Admin** (at `/super-admin/*`): Manages StudentSmart platform features with 17 routes:
    - Dashboard with analytics (students, applications, pending profiles, active internships)
    - Student management (approve/reject/feature profiles, view details)
    - Internship management (create/edit/delete/toggle internships)
    - Application tracking (view and update application status)
    - Admin user management (create/toggle admin users)
    - Audit logs (track all admin actions with timestamps)
    - Company management (view company details and postings)

### System Design Choices
- **UI/UX**: Toptal-inspired professional design with fluid transitions, synchronized hero and carousel animations, and responsive layouts. Unified login interface for all user types.
- **Multi-User Architecture**: Supports distinct roles for Students, Companies, and Admins/Super Admins with role-based access control.
- **Security**: CSRF protection enabled across all forms (32+ forms protected), secure password hashing with Werkzeug, file upload security (image thumbnailing and validation), admin-required decorators for protected routes.
- **Dual Admin System**: Separate admin panels to avoid route conflicts:
  - `/admin/*` for marketplace management
  - `/super-admin/*` for StudentSmart platform management

### Database Models
- **Marketplace Models (StudentsMart)**: User (extended for StudentSmart), Item, Transaction, Message.
- **Hiring Platform Models (StudentSmart)**: 
  - User (with slug, profile_completed, role field: 'student'/'company'/'admin'/'super_admin')
  - Company (business profiles with logo upload)
  - Profile (student professional profiles)
  - Education (academic history)
  - WorkExperience (employment and project history)
  - Skill (technical and professional skills with proficiency levels)
  - Certification (professional certifications)
  - Internship (job postings with is_active flag)
  - Application (internship applications with status tracking)
  - AuditLog (admin action tracking with timestamps)

### Key Routes
- **Public**: `/`, `/internships`, `/profile/<slug>`, `/login`, `/register`
- **Student**: `/onboarding/step1-4`, `/student/dashboard`, `/student/edit-profile`, `/apply/<id>`
- **Company**: `/company/dashboard`, `/company/post-job`, `/company/profile`, `/company/applications`
- **Marketplace Admin**: `/admin/*` (marketplace management)
- **Super Admin**: `/super-admin/*` (StudentSmart platform management)

## External Dependencies
- **Google OAuth 2.0**: For student and company authentication.
- **Pillow (PIL)**: For image processing (e.g., thumbnailing profile photos).
- **Werkzeug**: For secure password hashing.
- **Bootstrap 5**: Frontend framework for responsive design.
- **Flask-WTF**: For form handling and CSRF protection.
- **Flask-Migrate**: For database migrations (planned for MySQL).