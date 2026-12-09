# FinTrack

FinTrack is a financial tracking web application built for students to monitor income, expenses, budgets, and overall financial health. It provides a responsive dashboard, transaction management, category tracking, reports, notifications, profile settings, and a light/dark theme.

> University of Ilesa student finance tracker

## Features

- Secure user registration, login, logout, and authenticated profile access
- Income management with create, edit, delete, search, and date filtering
- Expense management with categories, amount filtering, and duplicate detection
- Category and budget tracking
- Dashboard summary for total income, total expenses, remaining balance, and today's activity
- Chart and category-based financial visualization
- Reports, notifications, profile, and settings pages
- Responsive sidebar and top navigation
- Light and dark theme support
- Loading states and user-friendly toast notifications

## Tech Stack

- React 19
- Vite 7
- React Router DOM
- Axios
- Chart.js and React Chart.js 2
- Bootstrap 5
- Framer Motion
- React Icons
- Font Awesome
- React Hot Toast
- AOS

## Pages and Routes

| Route | Page |
|---|---|
| `/signin` | Sign in |
| `/signup` | Create account |
| `/forgetpassword` | Forgot password |
| `/dashboard` | Financial dashboard |
| `/income` | Income records |
| `/expenses` | Expense records |
| `/budget` | Budget overview |
| `/budget/food` | Food budget |
| `/report` | Reports |
| `/notifications` | Notifications |
| `/profile` | User profile |
| `/settings` | Application settings |

Unknown routes are handled by the not-found page.

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- Internet access for the FinTrack API

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd FinTrack
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL displayed by Vite, usually:

   ```text
   http://localhost:5173
   ```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint checks |

## API Integration

The frontend currently connects directly to the deployed API:

```text
https://fintrack-api-9u9p.onrender.com/api
```

Authenticated requests send the bearer token stored in `localStorage` under the `token` key.

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/register` | Register a user |
| POST | `/login` | Log in and receive a token |
| POST | `/logout` | Log out |
| GET | `/me` | Fetch the authenticated user |

### Income

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/incomes` | List income records |
| POST | `/incomes` | Create an income record |
| PUT | `/incomes/{slug}` | Update an income record |
| DELETE | `/incomes/{slug}` | Delete an income record |

### Expenses

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/expenses` | List expense records |
| POST | `/expenses` | Create an expense record |
| PUT | `/expenses/{slug}` | Update an expense record |
| DELETE | `/expenses/{slug}` | Delete an expense record |

### Budgets and Dashboard

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/categories` | Fetch available categories |
| GET | `/budgets` | List budgets |
| POST | `/budgets` | Create a budget |
| PUT | `/budgets/{slug}` | Update a budget |
| DELETE | `/budgets/{slug}` | Delete a budget |
| GET | `/summary` | Fetch financial totals and balance |

## Project Structure

```text
src/
├── assets/                 # Images and SVG illustrations
├── components/             # Reusable layout and UI components
│   ├── Sidebar.jsx
│   ├── Topbar.jsx
│   ├── ChartCard.jsx
│   ├── BudgetCard.jsx
│   └── ThemeToggle.jsx
├── context/                # Authentication and theme providers
├── pages/                  # Application route pages
│   ├── auth/               # Login, register, and password recovery
│   ├── Dashboard.jsx
│   ├── Income.jsx
│   ├── Espenses.jsx
│   ├── Budget.jsx
│   └── Reports.jsx
├── styles/                 # Component and page styles
├── App.jsx                 # Application routes and layout
├── main.jsx                # React entry point
└── index.css               # Global styles
```

## Authentication Flow

1. A user registers or signs in from the authentication pages.
2. The API returns an authentication token.
3. The frontend stores the token in `localStorage`.
4. Protected API requests include the token in the `Authorization: Bearer <token>` header.
5. Signing out requests the logout endpoint and clears the local session.

## Theme

FinTrack uses a React theme context and theme-toggle component. Theme styling is available in `src/context/ThemeContext.jsx`, `src/components/ThemeToggle.jsx`, and the global/page CSS files.

## Production Build

```bash
npm run build
```

The generated static files are placed in the `dist/` directory and can be deployed to a compatible static hosting provider.

## Contributing

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit and push your changes.
4. Open a pull request describing the update.

## License

Add the project's license here before publishing. If no license is chosen, clearly mark the repository as unlicensed.