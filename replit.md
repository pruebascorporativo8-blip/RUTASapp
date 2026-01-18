# serunionroute - Vending Logistics Route Optimization

## Overview

This is a professional web application for managing vending machine logistics operations. The system allows planning optimized recurring routes (Monday-Friday) for vending machine replenishment workers, considering customers, service times, schedules, and visit frequencies.

The application is built for Serunion and provides:
- Customer management with addresses, service times, and visit frequencies
- Worker (replenisher) management with shifts and availability
- Vehicle/fleet management with capacity and shift availability
- Route configuration that combines workers, vehicles, and constraints
- Route optimization and visualization on interactive maps
- Excel import/export for bulk data operations

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS v4 with CSS variables for theming
- **Maps**: Leaflet with react-leaflet for OpenStreetMap integration
- **Forms**: React Hook Form with Zod validation
- **Build Tool**: Vite

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript with ESM modules
- **API Design**: RESTful JSON API at `/api/*` endpoints
- **Database ORM**: Drizzle ORM with PostgreSQL dialect
- **Validation**: Zod schemas shared between client and server via drizzle-zod

### Data Layer
- **Database**: PostgreSQL (configured via DATABASE_URL environment variable)
- **Schema Location**: `shared/schema.ts` - shared between frontend and backend
- **Migrations**: Drizzle Kit with `db:push` command for schema synchronization

### Key Design Patterns
1. **Monorepo Structure**: Client (`client/`), server (`server/`), and shared code (`shared/`)
2. **Type Safety**: End-to-end TypeScript with shared Zod schemas
3. **API Layer**: Centralized API hooks in `client/src/lib/api.ts` using React Query
4. **Storage Abstraction**: `IStorage` interface in `server/storage.ts` for data access

### Core Entities
- **Customers**: Locations to visit with service duration, visit frequency, and operating hours
- **Workers**: Replenishment staff with shift preferences, availability, active/inactive status, and customer preferences
- **Vehicles**: Fleet with capacity and shift availability
- **Route Configs**: Combinations of worker + vehicle + shift + constraints for route generation
- **Worker Customer Preferences**: Junction table linking workers to their preferred customers (one customer can only be assigned to one worker)

### Route Generation Features
- **Visit Spacing Patterns**: 
  - 3x/week customers: Mon-Wed-Fri schedule
  - 2x/week customers: Spaced pairs (Mon-Thu, Tue-Fri, etc.)
  - 1x/week: Assigned to lowest-load day
- **Daily Balancing**: Greedy algorithm distributes visits to achieve ~8-9 hours per worker per day
- **Day Swap**: Routes can be swapped between days with OSRM recalculation (POST /api/routes/swap-days)
- **OSRM Integration**: Real travel times from Open Source Routing Machine

### Data Limits
- Maximum 100 customers, workers, or vehicles per bulk import
- Excel (.xlsx) file support for bulk data import

## External Dependencies

### Database
- **PostgreSQL**: Primary database, connection via `DATABASE_URL` environment variable
- **Drizzle ORM**: Database access layer with type-safe queries

### Maps & Geolocation
- **OpenStreetMap**: Free map tiles via Leaflet (no API key required)
- **Leaflet/react-leaflet**: Interactive map rendering and route visualization

### File Processing
- **xlsx (SheetJS)**: Excel file parsing for bulk data import

### UI Framework
- **Radix UI**: Accessible, unstyled component primitives
- **shadcn/ui**: Pre-built component library (new-york style variant)
- **Lucide React**: Icon library

### Build & Development
- **Vite**: Frontend build tool with HMR
- **esbuild**: Server bundling for production
- **tsx**: TypeScript execution for development