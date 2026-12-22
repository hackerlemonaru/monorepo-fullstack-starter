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
