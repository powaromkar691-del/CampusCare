# CampusCare

<p align="center">
  <strong>A campus complaint management portal for TKIET, Warananagar.</strong>
  <br />
  Submit concerns, follow their progress, and bring campus services into one organised workspace.
  <br /><br />
  <a href="https://melodic-daffodil-4a866d.netlify.app/"><strong>View Live Demo</strong></a>
  ·
  <a href="https://github.com/powaromkar691-del/CampusCare/issues">Report an Issue</a>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript- strict-3178C6?logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-powered-646CFF?logo=vite&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Deployment" src="https://img.shields.io/badge/Deploy-Netlify-00C7B7?logo=netlify&logoColor=white" />
</p>

---

## Overview

CampusCare is a responsive web application concept for managing campus complaints at **TKIET, Warananagar**. It provides a central interface for students to raise concerns and track their status, alongside role-oriented views for campus operations.

The project focuses on a clear reporting journey, useful complaint visibility, and a polished interface that works across desktop and mobile screens.

## Live application

**[https://melodic-daffodil-4a866d.netlify.app/](https://melodic-daffodil-4a866d.netlify.app/)**

The live site is deployed on Netlify.

## Features

- **Dashboard overview** — summary cards and visual snapshots of complaint activity.
- **Complaint submission** — create a complaint with a title, category, priority, and description.
- **Complaint tracking** — review complaint references, statuses, departments, and updates.
- **Complaint management** — role-oriented operational view for handling campus reports.
- **Analytics** — charts for complaint trends, categories, and department activity.
- **Departments and campus information** — campus-related information in one place.
- **Notifications** — demo notification centre with read/unread states and preference controls.
- **Profile settings** — editable profile details in the current demo session.
- **CSV export** — export the currently filtered complaint list.
- **Responsive interface** — collapsible navigation, dark/light themes, and motion effects with reduced-motion support.

## Demo access

The current sign-in flow uses hard-coded demo accounts. Use one of the following to explore the interface:

| Role | Email |
|---|---|
| Student | `student@tkiet.edu.in` |
| Teacher | `teacher@tkiet.edu.in` |
| Administrator | `admin@tkiet.edu.in` |

**Password for all demo accounts:** `Campus@123`

> **Demo security notice:** These credentials are embedded in the frontend and are not real authentication. Do not use real passwords or sensitive personal information.

## Technology stack

| Technology | Purpose |
|---|---|
| React | Component-based user interface |
| TypeScript | Static typing |
| Vite | Development server and production build |
| Tailwind CSS v4 | Styling foundation |
| Framer Motion | Interface animations |
| Recharts | Data visualisations |
| Lucide React | Interface icons |
| Netlify | Frontend hosting and deployment |

## Run locally

### Prerequisites

- Node.js 20 or later
- npm (included with Node.js)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/powaromkar691-del/CampusCare.git
   ```

2. Open the project directory:

   ```bash
   cd CampusCare
   ```

3. Install the dependencies:

   ```bash
   npm ci
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed in your terminal (Vite normally uses `http://localhost:5173`).

## Production build

Create an optimised production build:

```bash
npm run build
```

Preview the generated build locally:

```bash
npm run preview
```

The production files are generated in the `dist/` directory.

## Deploying to Netlify

This repository includes a `netlify.toml` file with the deployment configuration:

| Setting | Value |
|---|---|
| Build command | `npm run build` |
| Publish directory | `dist` |

To deploy your own copy:

1. Import the GitHub repository into Netlify.
2. Confirm the build command and publish directory above.
3. Start the deployment.

The Netlify configuration also redirects application routes to `index.html` so the client-side application can handle navigation.

## Current project scope and limitations

**CampusCare is currently a frontend demonstration, not a production-connected complaint management system.** The interface illustrates the intended workflows, but several capabilities still require backend implementation:

- Sign-in is validated against hard-coded demo credentials; there is no secure identity provider or server-side authentication.
- Role selection changes the frontend experience only. Access control is not enforced by a server.
- Complaint records and profile changes are held in client-side state and reset when the application is refreshed.
- Dashboard figures and chart data are illustrative sample data, not official TKIET statistics.
- Selected files are not uploaded to persistent storage.
- Notifications are demonstration data; no email, SMS, or push delivery service is connected.
- No production database, audit trail, or C++20/Drogon API is connected.

Before production use, connect an approved backend and database, implement server-side authorisation, and confirm official departments, complaint routing, service-level targets, anonymous reporting rules, contact details, and data-retention requirements with the institution.

## Development checks

A GitHub Actions workflow is configured at `.github/workflows/ci.yml`. It installs dependencies with `npm ci` and runs `npm run build` for pushes to `main` and pull requests targeting `main`.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes and verify the production build with `npm run build`.
4. Open a pull request describing the change.

For bugs or feature suggestions, use [GitHub Issues](https://github.com/powaromkar691-del/CampusCare/issues).

## License

No license has been specified yet. Until a license is added to the repository, the project should not be assumed to grant permission for reuse, modification, or redistribution.

---

<p align="center">
  Built as a campus-focused project for TKIET, Warananagar.
</p>
