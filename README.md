# Next.js CI Demo

![CI](https://github.com/RBlaylock-Dev/nextjs-ci-demo/actions/workflows/ci.yml/badge.svg)

A Next.js TypeScript project with automated CI/CD using GitHub Actions. Features a component library with full test coverage and linting.

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Testing:** Vitest + React Testing Library
- **Linting:** ESLint with Next.js core-web-vitals and TypeScript rules
- **CI/CD:** GitHub Actions

## Project Structure

```
/app                  → Next.js pages (App Router)
/components
  /ui
    Button.tsx        → Reusable Button component
    Button.test.tsx   → Button component tests
  /layout             → Layout components
/lib
  utils.ts            → Utility functions
  utils.test.ts       → Utility function tests
/.github
  /workflows
    ci.yml            → CI workflow
```

## Getting Started

### Prerequisites

- Node.js 20+
- npm

### Installation

```bash
git clone https://github.com/RBlaylock-Dev/nextjs-ci-demo.git
cd nextjs-ci-demo
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Run Tests

```bash
npm test
```

### Run Linting

```bash
npm run lint
```

## CI Pipeline

The GitHub Actions CI workflow (`.github/workflows/ci.yml`) runs automatically on every **push** and **pull request**. It performs the following steps:

1. **Checkout** - Clones the repository
2. **Setup Node.js** - Installs Node.js 20 with npm caching
3. **Install dependencies** - Runs `npm ci` for a clean install
4. **Lint** - Runs ESLint to catch code quality issues
5. **Test** - Runs Vitest to execute all unit tests

A green checkmark indicates all checks passed. A red X means something failed — click into the Actions tab for details.
