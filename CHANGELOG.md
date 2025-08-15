# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Future features will be documented here

### Changed
- Future changes will be documented here

### Fixed
- Future fixes will be documented here

## [0.1.0] - 2025-01-15

### Added
- Initial Nuxt 4.0.3 project setup with Vue 3.5.18
- TypeScript 5.6.3 configuration
- Bun package manager integration
- Essential Nuxt modules:
  - @nuxt/ui - UI component library
  - @nuxt/content - Content management system
  - @nuxt/image - Optimized image handling
  - @nuxt/scripts - Third-party script management
  - @nuxt/eslint - Code quality and linting
  - @nuxt/test-utils - Testing utilities
- TresJS integration for 3D graphics:
  - Three.js 0.179.1 library
  - @tresjs/nuxt 4.0.0 module
  - Basic 3D scene with rotating cube example
- ESLint configuration with Nuxt integration
- Lint scripts in package.json:
  - `bun run lint` - Check for code issues
  - `bun run lint:fix` - Auto-fix code issues
- CLAUDE.md documentation for Claude Code AI assistance
- Development environment configuration:
  - DevTools enabled
  - ES module support
  - Compatibility date set to 2025-07-15

### Project Structure
- `/app` - Main application directory
  - `app.vue` - Root component with TresJS 3D scene
- `/public` - Static assets (favicon, robots.txt)
- Configuration files:
  - `nuxt.config.ts` - Nuxt configuration
  - `tsconfig.json` - TypeScript configuration
  - `eslint.config.mjs` - ESLint configuration
  - `package.json` - Project dependencies and scripts

## Development Commands

```bash
# Install dependencies
bun install

# Development server
bun run dev

# Build for production
bun run build

# Preview production build
bun run preview

# Generate static site
bun run generate

# Run linter
bun run lint

# Fix linting issues
bun run lint:fix
```

[Unreleased]: https://github.com/bioharz/beat_sync_nuxt/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/bioharz/beat_sync_nuxt/releases/tag/v0.1.0