# ETHAN PORTFOLIO

Student and trainer portfolio workspace for Ethan Digital Academy.

## Included in this first release
- Standalone student accounts and secure server-side sessions
- First administrator created once with BOOTSTRAP_ADMIN_KEY
- Student profiles and optional public portfolio URLs
- Project case studies, tools, skills, external live/repository evidence and cover image URLs
- Trainer submission review, feedback and approval
- Admin role management for student/trainer accounts
- Neon PostgreSQL cloud persistence
- Responsive PWA shell and public profile pages

## Deployment
Vercel root directory: portfolio-app. Runtime: Node.js 24. Neon PostgreSQL database: ethan_portfolio. Environment variables: DATABASE_URL and BOOTSTRAP_ADMIN_KEY. Public portfolio path: /u/:slug. Health endpoint: /api/health.

## Security and product scope
Passwords use salted scrypt hashes. Sessions use random tokens stored hashed in the database and HttpOnly/Secure/SameSite cookies. Public pages expose only selected profile fields and projects that are trainer-approved and explicitly marked Portfolio. The first release does not yet include email verification, account recovery, file uploads, direct Ethan Learn single sign-on, instructor-to-class assignment, advanced rate limiting or audit-log exports. Profile and cover images use external HTTPS URLs. Add these controls before treating the app as a high-assurance credential service.