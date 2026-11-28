Campus OS
An enterprise digital campus operating system and university ERP platform built with React 19, TypeScript, Tailwind CSS v4, Express, Firebase, and the Google GenAI SDK.
Campus OS unifies role-based campus portals, real-time notifications and deadline tracking, learning management, placements, campus services, and server-side AI workflows in a single full-stack application.
Features
Authentication & Role-Based Access Control (RBAC)
Multi-Modal Authentication: Email/password sign-in, 6-digit timed Email OTP verification, Google Sign-In, account registration with live password strength validation, email verification flow, and password reset.
Role-Based Portals: Isolated views and route guards (ProtectedRoute) supporting student, faculty, admin, parent, placement_officer, recruiter, club_coordinator, librarian, hostel_warden, transport_manager, accounts, principal, and super_admin.
Demo Mode Role Switcher: Built-in demo switcher in the navigation bar for rapid testing across institutional roles.
Light & Dark Theme: Light theme by default with a persistent light/dark mode toggle.
Role Dashboards
Student Dashboard: Attendance overview, AI attendance insights, pending assignments, exam results, timetable, and CGPA tracking.
Faculty Dashboard: Class attendance marking, assignment publishing, and course oversight.
Admin Dashboard: University-wide governance, user management, and analytics.
Placement Dashboard: Recruitment drive management, eligibility filtering, and applicant tracking.
Parent Dashboard: Ward attendance, academic standing, hostel/transport details, and fee status.
Campus Portals
Notifications Portal (NotificationsPortal): Real-time campus updates, assignment/fee/library deadlines, attendance threshold alerts, category/status/search filters, read/pin/dismiss controls, deep-links to target portals, and a staff alert broadcast composer.
Learning Portal (LmsPortal): Course modules, lesson progress tracking, interactive quizzes, and AI note summarization.
Placement Portal (PlacementPortal): Job & internship listings, eligibility checks, and one-click applications.
AI Campus Assistant (AiAssistantPortal): Chat copilot, question paper generator, ATS resume scorer, and text summarizer.
Scholarships Portal (ScholarshipPortal): Government, private, merit, and need-based scholarship discovery and applications.
Digital Library (LibraryPortal): Catalog search, book issue/return workflows, and due-date tracking.
Hostel & Transport (HostelTransportPortal): Room allocation, daily mess menu, and shuttle route tracking.
Social Feed & Events (SocialNetworkPortal, EventManagementPortal): Campus posts, club updates, comments, and event/hackathon registration.
Campus Marketplace (CampusMarketplacePortal): Peer-to-peer student listings for books, electronics, and cycles.
Alumni Network (AlumniPortal): Alumni directory and mentorship requests.
Grievance & Complaints (ComplaintPortal): Ticket submission and resolution status tracking.
Tech Stack
Frontend: React 19, TypeScript, Vite 6, Tailwind CSS v4, Lucide React, Zod
Backend: Node.js, Express, tsx, @google/genai
Auth & Data Schema: Firebase (firebase/app, firebase/auth, firebase/firestore), firestore.rules, firebase-blueprint.json
Project Structure
Text
├── server.ts                        # Express server + Vite middleware + Gemini API routes
├── index.html                       # Application HTML entry point
├── package.json                     # Dependencies and npm scripts
├── firebase-blueprint.json          # Firestore user schema blueprint
├── firestore.rules                  # Firestore security rules
├── .env.example                     # Environment variable template
└── src/
    ├── App.tsx                      # Root layout, theme state, and portal routing
    ├── index.css                    # Tailwind CSS v4 configuration
    ├── types/index.ts               # Shared TypeScript interfaces and role definitions
    ├── context/
    │   ├── AuthContext.tsx          # Authentication state, OTP, and role switching
    │   └── CampusDataContext.tsx    # Centralized state for portals and live notifications
    ├── firebase/config.ts           # Firebase app, Auth, and Firestore initialization
    ├── services/
    │   ├── api.ts                   # Client wrappers for /api/ai/* endpoints
    │   └── authService.ts           # Authentication service layer
    ├── utils/validation.ts          # Zod validation schemas for auth forms
    ├── mockData/initialData.ts      # Seed data for local development and demo mode
    ├── pages/                       # Landing, ForgotPassword, Unauthorized, NotFound, SessionExpired
    └── components/
        ├── auth/                    # LoginForm, RegisterForm, OTPInput, ProtectedRoute, etc.
        ├── layout/                  # Navbar and role-aware Sidebar
        ├── dashboards/              # Student, Faculty, Admin, Placement, Parent dashboards
        └── portals/                 # LMS, Placements, Notifications, Library, Hostel, AI, etc.
Getting Started
Prerequisites
Node.js (v18+ recommended; v22 supported)
npm (or Bun)
1. Clone the repository
Bash
git clone <your-repository-url>
cd <repository-folder>
2. Install dependencies
Bash
npm install
3. Configure environment variables
Copy .env.example to .env and add your keys:
Bash
cp .env.example .env
Env
GEMINI_API_KEY="your_gemini_api_key"
APP_URL="http://localhost:3000"
Note: GEMINI_API_KEY is used strictly on the server inside server.ts and is never exposed to the browser bundle. If you connect a live Firebase project, update src/firebase/config.ts with your Firebase project configuration and deploy firestore.rules.
4. Run the development server
Bash
npm run dev
The Express + Vite development server starts on http://localhost:3000.
Available Scripts
Command	Description
npm run dev	Starts the Express server (server.ts) with Vite middleware on port 3000
npm run build	Builds the Vite frontend to dist/ and bundles server.ts to dist/server.cjs
npm run start	Runs the production bundle (node dist/server.cjs)
npm run lint	Runs TypeScript type checking (tsc --noEmit)
npm run clean	Removes the dist directory
Server API Endpoints
All AI routes are hosted in server.ts using @google/genai:
Method	Endpoint	Purpose
POST	/api/ai/chat	Campus AI assistant chat responses
POST	/api/ai/question-paper	Multi-section university exam paper generation
POST	/api/ai/resume-score	Structured JSON ATS resume evaluation and feedback
POST	/api/ai/attendance-insights	Attendance margin and 75% threshold guidance
POST	/api/ai/summarize	Academic text and study note summarization
License
This project is intended for educational and institutional software development. Add your preferred license file (MIT, Apache-2.0, etc.) before publishing.
