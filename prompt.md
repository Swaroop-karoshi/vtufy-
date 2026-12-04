You are an expert full-stack developer, system architect, and UI/UX designer.

Build a production-grade VTU Academic Resource Website.
Website Description
This website is a public academic portal for Visvesvaraya Technological University (VTU) students.

It provides scheme-wise, branch-wise, and semester-wise academic materials for:
- 2022 Scheme
- 2025 Scheme
The website has no student login.
All users can freely access and download materials.
Only admin users can log in to manage content.
User Flow
Public User:
- Visit website
- Select scheme → branch → semester → subject
- View and download PDFs
- Access circulars, timetable, results, videos
Admin User:
- Login via Firebase Auth
- Access admin dashboard
- Upload and manage content
Features to Implement
Academic Resources
- Notes (PDF)
- Previous Year Question Papers (unlimited years)
- Syllabus (scheme-wise)
- Model Question Papers
- Laboratory Manuals
- Important Questions / Question Banks
VTU Information
- Important VTU circulars
- Exam results
- Exam timetable
Media
- Admin-posted video links
Admin Panel
- Secure admin login
- Upload PDFs to Firebase Storage
- Store metadata in PostgreSQL
- CRUD operations for all content
Tech Stack
- Next.js (App Router)
- Firebase Auth
- Firebase Storage
- PostgreSQL
- Prisma ORM
- Tailwind CSS
Database Requirements
Design relational tables for:
- Schemes
- Branches
- Semesters
- Subjects
- Notes
- PYQs
- Manuals
- Circulars
- Results
- Timetable
- Videos
UI Requirements
- Clean, simple, mobile-friendly
- Search functionality
- Download buttons
Output Required
- Complete project folder structure
- Full Next.js code
- Prisma schema
- Firebase config
- Admin dashboard
- README with setup steps
Build this as a real, scalable VTU website, not a demo.

Do not skip any file or feature.

🔥 END 🔥