# Cycle.exe 2.0

**A Full-Stack Cycling Community Platform**

Cycle.exe is a full-stack web application built to connect cyclists, manage community activities, organize cycling missions, and share experiences through a centralized platform.

The application combines real-time community interactions, role-based access control, mission management, and administrative tools.

<p align="center">
  <b>Ride Together. Explore Further.</b>
</p>

---

## Overview

- **Project:** Cycle.exe
- **Version:** 2.0
- **Type:** Full-Stack Web Application
- **Frontend:** React 19 + TypeScript
- **Backend:** Node.js + Express
- **Database:** Firebase Cloud Firestore
- **Authentication:** Firebase Authentication
- **Storage:** Firebase Cloud Storage
- **Build Tool:** Vite

## Features

### 1. Authentication & User Profiles
- Google Sign-In.
- Email and password registration.
- Personalized user profiles.
- Custom display names and profile photographs.
- Personal cycling biographies.
- Public profile viewing.

### 2. Community System
- Real-time community feed.
- Photo-based posts.
- Like and unlike functionality.
- Comment and discussion threads.
- Content reporting system.
- Community moderation.

### 3. Membership Management
- Public and registered member access levels.
- Invitation-based membership.
- Single-use invitation codes.
- Configurable membership capacity.
- Automatic role updates.
- Membership suspension and restoration.

### 4. Cycling Missions
- Centralized mission management.
- Custom mission titles and descriptions.
- Route information and distance targets.
- Start and end dates.
- Mission rules and difficulty levels.
- Finisher rewards.
- Mission publishing and archiving.
- Historical mission records.

### 5. Administration

**Admin Dashboard**
- Review reported posts and comments.
- Moderate community content.
- Review reports involving spam, harassment, bullying, and threats.
- Hide inappropriate content.
- Dismiss reports and manage moderation notes.

**Super Admin Dashboard**
- Manage user roles and permissions.
- Promote, demote, suspend, and reactivate accounts.
- Generate and manage invitation codes.
- Configure membership limits.
- Create and manage cycling missions.
- Monitor private application metrics.
- Review security audit logs.

### 6. Security
- Role-based access control.
- Firestore security rules.
- Firebase Storage security rules.
- Server-side permission validation.
- Cryptographic hashing.
- API rate limiting.
- Privileged action audit logs.
- Invitation code reuse protection.

---

## Role Hierarchy

| Permission | Public | Member | Admin | Super Admin |
|---|:---:|:---:|:---:|:---:|
| Browse community | ✓ | ✓ | ✓ | ✓ |
| Create posts | — | ✓ | ✓ | ✓ |
| Upload photographs | — | ✓ | ✓ | ✓ |
| Like and comment | — | ✓ | ✓ | ✓ |
| Edit own profile | ✓ | ✓ | ✓ | ✓ |
| Moderate reports | — | — | ✓ | ✓ |
| Manage user roles | — | — | — | ✓ |
| Manage invitations | — | — | — | ✓ |
| Manage missions | — | — | — | ✓ |
| Access private analytics | — | — | — | ✓ |

---

## Technology Stack

| Technology | Implementation |
|---|---|
| React 19 | User interface |
| TypeScript | Type safety |
| Vite 6 | Development and build |
| Tailwind CSS 4 | Styling |
| Node.js 22 | Runtime |
| Express 5 | Backend server |
| Firebase Authentication | Authentication |
| Cloud Firestore | Database |
| Firebase Cloud Storage | Image storage |
| GitHub | Version control |

---

## Project Structure

```text
Cycle.exe/
│
├── firebase-applet-config.json
├── firebase-blueprint.json
├── firestore.rules
├── firestore.rules.test.ts
├── storage.rules
│
├── index.html
├── package.json
├── bun.lock
├── server.ts
├── vite.config.ts
├── tsconfig.json
│
├── metadata.json
├── security_spec.md
│
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js 22 or compatible version.
- npm.
- A configured Firebase project.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/ananta-ace/Cycle.exe.git
```

**2. Enter the project directory**

```bash
cd Cycle.exe
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure Firebase**

Set up your Firebase project and configure the required authentication, Firestore, and Storage settings.

Never commit private credentials, service-account keys, or sensitive configuration files.

**5. Start the development server**

```bash
npm run dev
```

The development server runs on port `3000`.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Type-check and build production files |
| `npm run start` | Start application server |
| `npm run lint` | Run TypeScript checks |
| `npm run preview` | Preview Vite production build |

---

## Project Goals

Cycle.exe aims to provide a structured digital environment for cycling communities.

Its main objectives are:

- Bring cyclists together through a shared platform.
- Organize and document group cycling activities.
- Encourage community participation.
- Maintain a safe and moderated environment.
- Provide reliable administrative and membership management.

---

## Developer

**Ananta — [@ananta-ace](https://github.com/ananta-ace)**

- GitHub: https://github.com/ananta-ace
- Repository: https://github.com/ananta-ace/Cycle.exe
- Live Website: https://ananta-ace.github.io/Cycle.exe/

---

<p align="center">
  <b>Cycle.exe 2.0</b><br>
  Built with passion for the cycling community.
</p>
