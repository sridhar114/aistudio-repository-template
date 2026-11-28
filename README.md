
# 🎓 Campus OS – Enterprise Digital Campus Operating System

> An all-in-one digital campus platform designed to unify university operations, academics, communication, student services, and AI-powered workflows.

Campus OS is a full-stack university ERP and digital campus operating system built using **React 19, TypeScript, Tailwind CSS v4, Express, Firebase, and the Google GenAI SDK**.

It provides role-based campus portals, academic management, real-time notifications, placement services, digital learning tools, and AI-powered academic assistance through a centralized platform.

---

## 🚀 Features

### 🔐 Authentication & Role-Based Access Control

- Email and password authentication
- 6-digit timed Email OTP verification
- Google Sign-In
- User registration with live password strength validation
- Email verification workflow
- Password reset functionality
- Protected routes with role-based authorization
- Demo mode with role switching
- Persistent Light and Dark theme support

### 👥 Supported User Roles

Campus OS supports dedicated portals and role-based access for:

- Student
- Faculty
- Admin
- Parent
- Placement Officer
- Recruiter
- Club Coordinator
- Librarian
- Hostel Warden
- Transport Manager
- Accounts
- Principal
- Super Admin

### 📊 Role-Based Dashboards

| Role | Dashboard Features |
|---|---|
| Student | Attendance, assignments, results, timetable, CGPA tracking and AI insights |
| Faculty | Attendance marking, assignment publishing and course management |
| Admin | User management, campus analytics and institutional governance |
| Placement Officer | Recruitment drives, eligibility filtering and applicant tracking |
| Parent | Student attendance, academic progress, fees, hostel and transport details |

---

## 🏫 Campus Portals

### 🔔 Notifications Portal
- Real-time campus notifications
- Assignment, fee and library deadline tracking
- Attendance threshold alerts
- Search, category and status filters
- Read, pin and dismiss controls
- Deep-links to relevant portals
- Staff alert broadcasting

### 📚 Learning Management System (LMS)
- Course modules and learning materials
- Lesson progress tracking
- Interactive quizzes
- AI-powered note summarization

### 💼 Placement Portal
- Job and internship listings
- Eligibility verification
- One-click applications
- Recruitment drive management

### 🤖 AI Campus Assistant
- AI-powered campus chatbot
- University question paper generator
- ATS resume scoring and feedback
- Academic text summarization

### 🎓 Scholarship Portal
- Government scholarships
- Private scholarships
- Merit-based opportunities
- Need-based scholarships
- Scholarship application support

### 📖 Digital Library
- Digital book catalog
- Book search
- Issue and return workflows
- Due-date tracking

### 🏠 Hostel & Transport Portal
- Hostel room allocation
- Daily mess menu
- Shuttle route tracking

### 🌐 Social Network & Events
- Campus social feed
- Club updates
- Post comments
- Event management
- Hackathon and event registration

### 🛒 Campus Marketplace
- Peer-to-peer marketplace
- Books
- Electronics
- Cycles and other student listings

### 🎓 Alumni Network
- Alumni directory
- Mentorship request functionality

### 📝 Grievance & Complaint Portal
- Complaint submission
- Ticket tracking
- Resolution status monitoring

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend UI |
| TypeScript | Type-safe development |
| Vite 6 | Frontend build and development |
| Tailwind CSS v4 | Styling and responsive UI |
| Lucide React | Icons |
| Zod | Schema validation |
| Node.js | Backend runtime |
| Express | Server and API framework |
| Firebase Authentication | Authentication services |
| Firebase Firestore | Database and campus data |
| Google GenAI SDK | AI-powered functionalities |

---

## 📂 Project Structure

```text
Campus-OS/
├── server.ts
├── index.html
├── package.json
├── firebase-blueprint.json
├── firestore.rules
├── .env.example
├── src/
│   ├── App.tsx
│   ├── index.css
│   ├── types/
│   │   └── index.ts
│   ├── context/
│   │   ├── AuthContext.tsx
│   │   └── CampusDataContext.tsx
│   ├── firebase/
│   │   └── config.ts
│   ├── services/
│   │   ├── api.ts
│   │   └── authService.ts
│   ├── utils/
│   │   └── validation.ts
│   ├── mockData/
│   │   └── initialData.ts
│   ├── pages/
│   │   ├── Landing
│   │   ├── ForgotPassword
│   │   ├── Unauthorized
│   │   ├── NotFound
│   │   └── SessionExpired
│   └── components/
│       ├── auth/
│       ├── layout/
│       ├── dashboards/
│       └── portals/
```

### Key Files

| File | Description |
|---|---|
| `server.ts` | Express server, Vite middleware and Gemini API routes |
| `src/App.tsx` | Root layout, theme management and portal routing |
| `src/context/AuthContext.tsx` | Authentication state, OTP and role switching |
| `src/context/CampusDataContext.tsx` | Centralized campus data and notifications |
| `src/firebase/config.ts` | Firebase initialization and configuration |
| `src/services/api.ts` | Client-side API wrappers |
| `src/services/authService.ts` | Authentication service layer |
| `src/utils/validation.ts` | Zod validation schemas |
| `src/mockData/initialData.ts` | Demo and development seed data |
| `firestore.rules` | Firestore security rules |
| `firebase-blueprint.json` | Firestore schema blueprint |

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) – v18 or newer
- npm or Bun
- Firebase project (optional for demo configuration, required for live Firebase integration)
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

Navigate to the project directory:

```bash
cd <repository-folder>
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file from the example:

```bash
cp .env.example .env
```

Configure your environment variables:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

> **Security:** The Gemini API key is used exclusively on the server inside `server.ts`. It must never be exposed in the frontend bundle.

### 4. Configure Firebase

If connecting a live Firebase project:

1. Configure your Firebase project.
2. Update `src/firebase/config.ts` with your Firebase configuration.
3. Configure Firebase Authentication providers.
4. Set up Firestore.
5. Review and deploy `firestore.rules`.

### 5. Run the Development Server

```bash
npm run dev
```

The development server will start at:

**http://localhost:3000**

---

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Express and Vite development server |
| `npm run build` | Builds frontend and bundles the server |
| `npm run start` | Runs the production server |
| `npm run lint` | Runs TypeScript type checking |
| `npm run clean` | Removes the `dist` directory |

---

## 🤖 AI API Endpoints

All AI functionalities are handled server-side using the Google GenAI SDK.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/ai/chat` | AI campus assistant chat responses |
| POST | `/api/ai/question-paper` | Generates multi-section university question papers |
| POST | `/api/ai/resume-score` | ATS resume evaluation and feedback |
| POST | `/api/ai/attendance-insights` | Attendance analysis and 75% threshold guidance |
| POST | `/api/ai/summarize` | Academic text and study note summarization |

---

## 🔒 Security

- Role-based route protection
- Server-side API key management
- Authentication workflows
- Firestore security rules
- Input validation with Zod
- Protected portal access

> Review and customize Firebase security rules before deploying Campus OS to production. Demo mode and client-side role switching should not be treated as production authorization.

---

## 🎨 UI & Experience

- Responsive campus dashboard interface
- Light and Dark themes
- Role-aware navigation
- Modular portal architecture
- Real-time notification interface
- Interactive academic workflows

---

## 📈 Future Enhancements

- Mobile application support
- Advanced university analytics
- AI-powered academic recommendations
- Smart timetable generation
- Online payment integration
- Attendance integration with biometric systems
- Advanced student performance prediction
- Cloud deployment and institutional scalability

---

## 📄 License

This project is intended for educational and institutional software development.

Add a license file such as [MIT](https://opensource.org/licenses/MIT) or Apache-2.0 before distributing the project publicly.

---


```
