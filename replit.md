# EP Triage Lookup (POC)

## Overview

EP Triage Lookup is a proof-of-concept web application designed to classify cardiac diagnoses into three categories: "EP-AFib", "EP ONLY", or "Unclear". The application allows healthcare professionals to input diagnosis keywords (including typos, synonyms, or abbreviations) and receive instant classification results using local in-memory dictionaries. This is a demonstration tool with no patient data integration or external API dependencies.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development
- **Build Tool**: Vite for fast development and optimized production builds
- **UI Library**: Shadcn/ui components built on top of Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with custom CSS variables for theming and responsive design
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state management and caching

### Backend Architecture
- **Runtime**: Node.js with Express.js framework for RESTful API endpoints
- **Language**: TypeScript with ES modules for modern JavaScript features
- **Development**: tsx for TypeScript execution in development mode
- **Build Process**: esbuild for fast production builds with tree shaking

### Data Storage Solutions
- **Database**: PostgreSQL configured through Drizzle ORM for type-safe database operations
- **Schema Management**: Drizzle Kit for database migrations and schema evolution
- **Connection**: Neon Database serverless PostgreSQL for cloud-hosted database
- **Local Storage**: In-memory storage implementation for development and testing

### Authentication and Authorization
- **Session Management**: Connect-pg-simple for PostgreSQL-backed session storage
- **User Schema**: Basic user table with username/password fields using UUID primary keys
- **Validation**: Zod schemas for runtime type validation and data integrity

### Code Organization
- **Monorepo Structure**: Shared TypeScript definitions between client and server
- **Path Aliases**: Configured aliases for clean imports (@/, @shared/, @assets/)
- **Type Safety**: Strict TypeScript configuration with comprehensive type checking
- **Code Quality**: Consistent code organization with clear separation of concerns

## External Dependencies

### UI and Styling
- **Radix UI**: Comprehensive set of accessible UI primitives for building the component library
- **Tailwind CSS**: Utility-first CSS framework for rapid UI development
- **Lucide React**: Modern icon library for consistent iconography
- **Class Variance Authority**: For creating type-safe component variants

### Development Tools
- **Vite Plugins**: Runtime error overlay and cartographer for enhanced development experience
- **PostCSS**: CSS processing with Tailwind CSS and Autoprefixer plugins
- **ESBuild**: Fast bundler for production builds

### Database and Validation
- **Drizzle ORM**: Type-safe database toolkit with PostgreSQL dialect support
- **Zod**: Schema validation library for runtime type checking and form validation
- **Neon Database**: Serverless PostgreSQL provider for cloud database hosting

### Form and State Management
- **React Hook Form**: Performant form library with minimal re-renders
- **Hookform Resolvers**: Integration layer for form validation with Zod schemas
- **TanStack React Query**: Server state management with caching and synchronization

### Utility Libraries
- **Date-fns**: Modern date utility library for date manipulation and formatting
- **clsx & tailwind-merge**: Utility functions for conditional CSS class handling
- **nanoid**: Compact URL-safe unique string ID generator