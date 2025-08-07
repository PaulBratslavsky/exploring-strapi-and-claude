# Claude Context for Strapi Plus AI Project

## Project Overview
- **Framework**: Strapi 5 (v5.21.0)
- **Language**: TypeScript
- **Database**: SQLite (development)
- **Package Manager**: npm
- **Project Structure**: Monorepo with `server/` directory containing Strapi backend

## Key Commands
```bash
# Development
cd server && npm run develop    # Start development server (http://localhost:1337)
cd server && npm run build      # Build for production
cd server && npm run start      # Start production server

# Database
cd server && npm run strapi console    # Access Strapi console
cd server && npm run strapi generate   # Generate content types, services, etc.

# Project Management
npm run lint        # Run linting (if configured)
npm run test        # Run tests (if configured)
```

## Project Structure
```
strapi-plus-ai/
├── server/                 # Strapi backend application
│   ├── src/
│   │   ├── api/           # API routes, controllers, services
│   │   ├── admin/         # Admin panel customizations
│   │   ├── extensions/    # Plugin extensions
│   │   └── index.ts       # Main entry point
│   ├── config/            # Strapi configuration
│   ├── database/          # Database files and migrations
│   ├── public/            # Static assets
│   ├── PROJECT-SETUP.md   # Project creation documentation
│   ├── STRAPI-POPULATE-FILTERING.md  # Strapi population and filtering guide
│   └── package.json
└── CLAUDE.md             # This file
```

## Development Workflow
1. Always work within the `server/` directory for Strapi-related tasks
2. Use TypeScript for all custom code (controllers, services, middleware)
3. Follow Strapi 5 conventions for file organization and naming
4. Test changes using the development server before building

## Important Notes
- Admin panel accessible at `http://localhost:1337/admin` after first run
- Database file stored at `server/.tmp/data.db`
- Environment variables should be placed in `server/.env`
- Custom API routes go in `server/src/api/`
- Plugin customizations go in `server/src/extensions/`

## Available Documentation
- `server/PROJECT-SETUP.md` - Complete project creation process and configuration choices
- `server/STRAPI-POPULATE-FILTERING.md` - Comprehensive guide for Strapi 5 population and filtering patterns

## Context for Claude
When working on this project:
- Assume TypeScript usage throughout
- Reference Strapi 5 documentation and conventions
- Consider both API and Admin panel implications
- Always test locally before suggesting production changes
- Be aware this is a fresh Strapi installation with minimal customizations
- Refer to `STRAPI-POPULATE-FILTERING.md` for population and filtering best practices
- Use route-based middleware for consistent API responses