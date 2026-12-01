# Subscription Tracker

A modern, responsive web application for managing recurring
subscriptions, monitoring expenses, and tracking upcoming renewals.

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Development-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

Subscription Tracker simplifies subscription management by
providing a centralized dashboard for tracking recurring expenses,
billing cycles, and upcoming renewals.

The application stores data locally in the browser without requiring
authentication, backend services, or external databases.

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [Application Routes](#application-routes)
- [Data Storage](#data-storage)
- [Documentation](#documentation)
- [Development Workflow](#development-workflow)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Features

### Subscription Management

- Create, edit, and delete subscriptions.
- Cancel and reactivate subscriptions.
- Support monthly and yearly billing cycles.
- Automatically calculate upcoming renewal dates.

### Expense Tracking

- Monthly subscription expenses.
- Yearly subscription expenses.
- Active subscription count.
- Upcoming renewals within seven days.

### Organization

- Search subscriptions by name.
- Filter by subscription status and billing cycle.
- Sort by name, price, and renewal date.

### User Experience

- Responsive and accessible interface.
- Light and dark themes.
- Modal dialogs and toast notifications.
- Form validation and error handling.
- Persistent local data storage.

> These features represent the planned application scope.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| React | User interface |
| Vite | Development and build tooling |
| TypeScript | Static typing |
| Tailwind CSS | Styling |
| React Router DOM | Client-side routing |
| Context API | State management |
| localStorage | Data persistence |
| Bootstrap Icons | Icons |
| Vitest | Unit testing |
| React Testing Library | Component and integration testing |
| ESLint | Code quality |
| Git & GitHub | Version control |
| GitHub Pages | Deployment |

## Getting Started

### Prerequisites

- Node.js (compatible with the installed Vite version)
- npm
- Git

### Installation

1. Clone the repository.

   ```bash
   git clone https://github.com/shukri-alzoubi/subscription-tracker.git
   ```

2. Navigate to the project directory.

   ```bash
   cd subscription-tracker
   ```

3. Install dependencies.

   ```bash
   npm install
   ```

4. Start the development server.

   ```bash
   npm run dev
   ```

5. Open the local development URL.

   ```text
   http://localhost:5173
   ```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm install` | Install dependencies |
| `npm run dev` | Start the development server |
| `npm run lint` | Run ESLint |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm test` | Run automated tests (planned) |
| `npm run deploy` | Deploy the application (planned) |

## Project Structure

Planned application structure:

```text
subscription-tracker/
├── public/
├── src/
│   ├── assets/
│   ├── app/
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   ├── modals/
│   │   ├── feedback/
│   │   ├── list-items/
│   │   └── subscriptions/
│   ├── contexts/
│   ├── models/
│   ├── hooks/
│   ├── pages/
│   ├── styles/
│   ├── utils/
│   └── main.tsx
├── tests/
├── docs/
│   ├── requirements.docs.md
│   └── tests.docs.md
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── vite.config.ts
├── LICENSE
└── README.md
```

## Application Routes

The application uses BrowserRouter for client-side navigation.

| Route | Description |
| --- | --- |
| `/` | Redirect to subscriptions |
| `/subscriptions` | Subscriptions dashboard |
| `*` | Not Found page |

## Data Storage

Subscription Tracker uses localStorage to persist subscriptions
and theme preferences.

| Storage Key | Purpose |
| --- | --- |
| `subscription-tracker:subscriptions` | Subscription records |
| `subscription-tracker:theme` | Theme preferences |

### Limitations

- Data is stored locally in the current browser.
- Data is not synchronized across devices.
- Clearing browser storage removes saved data.
- Subscription cancellation does not cancel external services.
- Expense calculations represent recurring costs, not payment history.
- Subscription prices are expressed in USD.

## Documentation

| Document | Description |
| --- | --- |
| [Requirements](docs/requirements.docs.md) | Application requirements, business rules, and architecture |
| Tests (planned) | Test cases, acceptance criteria, and verification results |

## Development Workflow

### Branch Structure

| Branch | Purpose |
| --- | --- |
| `main` | Stable application |
| `docs` | Project documentation |
| `setup` | Application infrastructure |
| `ui/shared` | Shared components and layouts |
| `ui/<page-name>` | Page-specific interfaces |
| `logic/<feature-name>` | Application functionality |
| `test` | Testing and quality assurance |
| `deployment` | Production deployment |

### Commit Convention

Commit messages follow this structure:

```text
{operation}({branch}): {message}
```

Examples:

```text
chore(main): initialize application
docs(docs): define project requirements
feat(setup): establish application architecture
feat(ui/subscriptions): build subscriptions dashboard
fix(logic/storage): resolve persistence issue
test(test): verify subscription calculations
```

### File Naming Convention

Files follow the `name.purpose.extension` convention.

```text
Button.component.tsx
Subscriptions.page.tsx
Data.context.tsx
Subscription.model.ts
useData.hook.ts
storage.helper.ts
SubscriptionForm.modal.tsx
subscription.test.ts
```

## Deployment

The application will be deployed using GitHub Pages with
BrowserRouter and a custom SPA routing fallback.

<!--
Live Demo:
https://shukri-alzoubi.github.io/subscription-tracker/

Enable the live demo link after successful deployment.
-->

## Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a development branch.
3. Implement and verify your changes.
4. Commit using the project's commit convention.
5. Push your branch.
6. Open a pull request.

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

Copyright © 2026 Shukri Alzoubi.

## Author

**Shukri Alzoubi**

[GitHub](https://github.com/shukri-alzoubi)

---

Built with React, TypeScript, and Tailwind CSS.
