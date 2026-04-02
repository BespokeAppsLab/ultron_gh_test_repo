# Source Code

This directory contains all application source code. Follow the instructions below to
set up your development environment and understand the project structure.

## Setup

### Prerequisites
- Node.js >= 18 (or the runtime specified in `.tool-versions`)
- A package manager: `npm`, `yarn`, or `pnpm`
- Git

### Installation
```bash
# Clone the repository
git clone <repo-url>
cd <repo>

# Install dependencies
npm install

# Copy environment template
cp .env.example .env
# Edit .env with your local values
```

### Running Locally
```bash
npm run dev
```

## Structure

```
src/
  api/        # Route handlers and middleware
  services/   # Business logic
  models/     # Data models and schema definitions
  utils/      # Shared utility functions
  config/     # Configuration loading and validation
  tests/      # Unit and integration tests
```

## Development

Follow the conventions established in existing code. Key guidelines:
- Keep functions small and focused on a single responsibility
- Write tests alongside new code, not after
- Use the linter and formatter before committing (`npm run lint`)
- Prefer explicit over implicit — avoid magic values and side effects

## Testing

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run with coverage
npm run test:coverage
```

Tests live alongside the source files they cover, using the `.test.ts` suffix convention.
Integration tests that require external dependencies live in `src/tests/integration/`.
