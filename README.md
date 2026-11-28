# CAMPUSSYNC 🎓

### One Platform. One Campus. Everything Connected.

**CAMPUSSYNC** is a Flutter-based academic management application designed to bring students, faculty members, and administrators together in one centralized digital platform.

It aims to simplify academic communication and classroom activities by organizing announcements, study materials, assignments, submissions, and academic administration in one place.

Instead of depending on scattered WhatsApp messages and Google Classroom notifications, CAMPUSSYNC provides a unified environment for managing everyday academic activities.

---

## 🚀 Project Overview

| Information | Details |
|---|---|
| Project | CAMPUSSYNC |
| Category | Academic Management System |
| Platform | Android |
| Frontend | Flutter |
| Programming Language | Dart |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Storage | Supabase Storage |
| Architecture | Repository-based Flutter application |
| Development Status | Active Development / Beta |

## ✨ Key Features

### 👨‍🎓 Student Module

- Student dashboard.
- View academic announcements.
- Access classes and subjects.
- Browse study materials.
- Download academic resources.
- View assignments and deadlines.
- Submit assignment files.
- Track submission status.
- View available feedback and marks.
- Manage profile information.

### 👨‍🏫 Faculty Module

- Faculty dashboard.
- Access assigned classes and subjects.
- Publish academic announcements.
- Upload study materials.
- Create and manage assignments.
- View student submissions.
- Download submitted files.
- Provide feedback and marks where supported.

### 🛡️ Admin Module

- Administrative dashboard.
- Faculty and student management.
- Department management.
- Class management.
- Academic overview.
- User approval workflows.

### 🎨 User Experience

- Material 3 design system.
- Light and dark themes.
- Role-based navigation.
- Slide-out navigation drawer.
- Reusable UI components.
- Consistent layouts and spacing.
- Loading, empty and error states.
- Responsive screen layouts.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform UI framework |
| Dart | Application programming language |
| Supabase | Backend services |
| PostgreSQL | Relational database |
| Supabase Auth | User authentication |
| Supabase Storage | File storage |
| Git | Version control |
| GitHub | Source code hosting |
| Android SDK | Android application build |

## 🏗️ Application Architecture

CAMPUSSYNC follows a modular Flutter architecture with separation between presentation, data access, and application logic.

```text
CAMPUSSYNC
│
├── Flutter Application
│   │
│   ├── Core
│   │   ├── Theme
│   │   ├── Navigation
│   │   └── Shared Components
│   │
│   ├── Features
│   │   ├── Authentication
│   │   ├── Dashboard
│   │   ├── Announcements
│   │   ├── Assignments
│   │   ├── Study Materials
│   │   ├── Students
│   │   ├── Faculty
│   │   └── Administration
│   │
│   └── Data Layer
│       ├── Auth Repository
│       ├── Academic Repository
│       ├── Assignment Repository
│       ├── Announcement Repository
│       ├── Materials Repository
│       └── Student Repository
│
└── Supabase Backend
    │
    ├── Authentication
    ├── PostgreSQL Database
    ├── Row Level Security
    └── Storage
```

## ⚙️ Getting Started

### Prerequisites

Install the following:

- Flutter SDK
- Dart SDK
- Android Studio or Android SDK
- Git
- A Supabase project

Verify your Flutter installation:

```bash
flutter doctor
```

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/CAMPUSSYNC.git
```

### 2. Navigate into the project

```bash
cd CAMPUSSYNC
```

If your GitHub repository contains the mobile application at its root, continue with the following commands.

### 3. Install dependencies

```bash
flutter pub get
```

### 4. Configure Supabase

The application requires these compile-time configuration values:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`

Create a local configuration file named `dart_defines.json` in the Flutter project root:

```json
{
  "SUPABASE_URL": "YOUR_SUPABASE_PROJECT_URL",
  "SUPABASE_ANON_KEY": "YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY"
}
```

Use the publishable/anon key intended for client applications.

**Never commit `dart_defines.json` or any private credentials to GitHub.**

Make sure it is included in `.gitignore`.

### 5. Run the application

```bash
flutter run --dart-define-from-file=dart_defines.json
```

### 6. Build an Android APK

```bash
flutter build apk --debug --dart-define-from-file=dart_defines.json
```

The generated APK will normally be available at:

```text
build/app/outputs/flutter-apk/app-debug.apk
```

## 🧪 Testing

Run static analysis:

```bash
flutter analyze
```

Run automated tests:

```bash
flutter test
```

The development build previously reported 24 passing unit and widget tests and zero Flutter analysis issues. These results do not establish that every live Supabase workflow has passed end-to-end testing.

## 📱 Current Development Status

CAMPUSSYNC is under active development.

| Component | Status |
|---|---|
| Flutter Android build | Built successfully |
| Android installation | Verified |
| Application launch | Verified |
| Material 3 UI | Implemented |
| Light / dark themes | Implemented |
| Role-based navigation | Implemented |
| Repository integration | Implemented |
| Automated unit/widget tests | 24 previously reported passing |
| Student registration | Under investigation |
| Faculty account creation | Under investigation |
| Live end-to-end role testing | Pending |

Feature availability and verification may change as development progresses.

## 🔐 Security Considerations

Security is an important part of CAMPUSSYNC.

- Supabase Row Level Security is part of the backend security architecture.
- Role-based access is implemented in the application.
- Client applications must use publishable/anon credentials, never service-role keys.
- Authentication and authorization must be enforced by the backend, not just the UI.
- Sensitive configuration files must remain outside version control.
- Production deployment requires further security review and independent penetration testing.

**This project is not yet presented as production-security certified.**

## 🗺️ Future Roadmap

Planned areas of improvement include:

- Complete authentication and registration verification.
- Reliable faculty account provisioning.
- Push notifications.
- Improved assignment tracking.
- Academic calendar integration.
- Enhanced faculty feedback workflows.
- Expanded administrative analytics.
- Accessibility improvements.
- Performance optimization.
- Security testing and remediation.
- Production deployment preparation.

## 🎯 Project Motivation

Academic information is often distributed across multiple applications and communication channels.

Important announcements can be missed, study materials can become difficult to locate, and assignment information can become scattered.

CAMPUSSYNC explores a centralized approach to these problems by providing students, faculty members, and administrators with a common academic platform.

The goal is to make academic communication and collaboration simpler, more organized, and more accessible.

## 👨‍💻 Developer

**Lesslie Newbigin**

B.E. Computer Science and Engineering — Cybersecurity

Interested in:

- Cybersecurity
- Software Development
- Application Security
- Digital Forensics
- Security Research

GitHub: [lesslie-newbigin](https://github.com/lesslie-newbigin)

Portfolio: [lesslie-newbigin.github.io](https://lesslie-newbigin.github.io)

---

## 🤝 Contributions

Contributions, suggestions, and constructive feedback are welcome.

If you find a bug or have an improvement idea:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request with a clear description.

## 📄 License

No open-source license has been selected yet. All rights are reserved by the project owner unless a license is added to this repository.

---

<p align="center">
  **CAMPUSSYNC**
  <br/>
  Connecting Classrooms. Simplifying Academics.
  <br/><br/>
  Built with Flutter 💙
</p>
