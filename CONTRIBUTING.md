# Contributing to Monorepo Full-Stack Starter

Thank you for your interest in contributing to this project! We welcome contributions from everyone.

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- pnpm (recommended package manager)
- Git

### Development Setup

1. **Fork and clone the repository**

   ```bash
   git clone https://github.com/your-username/monorepo-fullstack-starter.git
   cd monorepo-fullstack-starter
   ```

2. **Install dependencies**

   ```bash
   pnpm install
   ```

3. **Start development servers**

   ```bash
   # Start all apps
   pnpm dev

   # Or start specific apps
   pnpm dev --filter=web
   pnpm dev --filter=@repo/dashboard
   pnpm dev --filter=api
   ```

4. **Run tests**
   ```bash
   pnpm test
   ```

## 📁 Project Structure

```text
├── apps/
│   ├── api/          # Rust API (Actix-Web + SQLx)
│   ├── dashboard/    # Admin dashboard (Vite + React)
│   ├── docs/         # Documentation site (Next.js + Fumadocs)
│   └── web/          # Landing page (Next.js + R3F)
├── packages/
│   ├── api-types/    # Auto-generated TS types from Rust
│   ├── eslint-config/# Shared ESLint config
│   ├── tailwind-config/# Shared Tailwind CSS theme
│   ├── typescript-config/ # Shared TypeScript config
│   └── ui/           # Shared UI components
└── .github/          # GitHub workflows
```

## 🛠️ Development Guidelines

### Code Style

We use automated tools to maintain code quality:

- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Husky** - Git hooks
- **Commitlint** - Commit message linting

### Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): description

feat(ui): add new button component
fix(api): resolve authentication issue
docs: update README with setup instructions
```

**Types:**

- `feat` - New features
- `fix` - Bug fixes
- `docs` - Documentation changes
- `style` - Code style changes
- `refactor` - Code refactoring
