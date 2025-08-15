# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Nuxt 4 application built with Vue 3 and TypeScript. The project uses Bun as the package manager and includes several Nuxt modules for enhanced functionality.

## Common Development Commands

### Development
```bash
bun run dev       # Start development server on http://localhost:3000
```

### Build & Production
```bash
bun run build     # Build for production
bun run preview   # Preview production build locally
bun run generate  # Generate static site
```

### Setup
```bash
bun install       # Install dependencies
bun run postinstall  # Runs nuxt prepare automatically after install
```

## Architecture & Structure

### Core Stack
- **Nuxt 4.0.3** - Full-stack Vue.js framework with SSR/SSG capabilities
- **Vue 3.5.18** - Reactive frontend framework
- **TypeScript 5.6.3** - Type-safe JavaScript
- **Three.js 0.179.1** - 3D graphics library via TresJS
- **Bun** - JavaScript runtime and package manager

### Nuxt Modules Configuration
The application uses several official Nuxt modules configured in `nuxt.config.ts`:
- `@nuxt/ui` - UI component library
- `@nuxt/content` - Content management for Markdown/MDC files
- `@nuxt/image` - Optimized image handling
- `@nuxt/scripts` - Third-party script management
- `@nuxt/eslint` - ESLint integration for code quality
- `@nuxt/test-utils` - Testing utilities
- `@tresjs/nuxt` - TresJS 3D graphics with Three.js for Vue

### Directory Structure
- `/app` - Main application directory containing Vue components and pages
  - `app.vue` - Root application component
- `/public` - Static assets served directly (favicon, robots.txt)
- `/.nuxt` - Auto-generated Nuxt build directory (git-ignored)

### TypeScript Configuration
The project uses Nuxt's automatic TypeScript configuration with project references split across:
- `.nuxt/tsconfig.app.json` - Client-side TypeScript config
- `.nuxt/tsconfig.server.json` - Server-side TypeScript config
- `.nuxt/tsconfig.shared.json` - Shared configuration
- `.nuxt/tsconfig.node.json` - Node.js specific config

### ESLint Setup
ESLint is configured through the `@nuxt/eslint` module with configuration in `eslint.config.mjs`. The setup uses Nuxt's recommended ESLint configuration.

## Key Development Notes

- The application features a TresJS 3D scene with a rotating cube
- TresJS components are auto-imported via the @tresjs/nuxt module
- Compatibility date is set to '2025-07-15' in nuxt.config.ts
- DevTools are enabled in development mode
- The project is configured as an ES module (`"type": "module"` in package.json)

## Code Quality Requirements

### Linting
**IMPORTANT: All code must pass ESLint checks before committing.**
- Always run `bun run lint` before committing changes
- Fix any linting issues with `bun run lint:fix`
- The project uses @nuxt/eslint module for consistent code quality
- ESLint configuration is in `eslint.config.mjs`

## Smoke Test Method

### Quick Validation Process
Before major commits or deployments, run this smoke test sequence:

1. **Dependency Check**
   ```bash
   bun install
   ```

2. **Lint Check**
   ```bash
   bun run lint
   ```

3. **Build Test**
   ```bash
   bun run build
   ```

4. **Development Server Test**
   ```bash
   bun run dev
   # Verify:
   # - Server starts without errors
   # - 3D scene renders (rotating cube visible)
   # - Console has no critical errors
   # - Kill server with Ctrl+C
   ```

5. **Production Preview**
   ```bash
   bun run preview
   # Verify production build works
   ```

### Automated Smoke Test Script
Create `scripts/smoke-test.sh`:
```bash
#!/bin/bash
set -e
echo "🔥 Running smoke tests..."
echo "1. Installing dependencies..."
bun install
echo "2. Running lint..."
bun run lint
echo "3. Building project..."
bun run build
echo "✅ Smoke tests passed!"
```