# Amazon Link Processor

## Overview

This is a full-stack web application built for processing Amazon URLs and search terms. The application can resolve Amazon short links (like a.co URLs), extract ASINs (Amazon Standard Identification Numbers), and generate Amazon Fresh URLs. It features a React frontend with shadcn/ui components and an Express.js backend with PostgreSQL database support via Drizzle ORM.

The main functionality includes:
- Processing Amazon URLs from various domains and formats
- Resolving shortened Amazon links (a.co, amzn.to, etc.)
- Extracting product information and ASINs
- Converting to Amazon Fresh URLs
- Search functionality for Amazon products
- QR code generation for processed links
- Real-time processing status tracking

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for lightweight client-side routing
- **UI Library**: shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state management
- **Build Tool**: Vite with custom configuration for monorepo structure

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API with centralized route registration
- **Error Handling**: Express error middleware with standardized error responses
- **Development**: Hot reload via Vite integration in development mode

### Data Storage
- **Database**: PostgreSQL with connection via Neon serverless
- **ORM**: Drizzle ORM for type-safe database operations
- **Schema**: Single table design for processed links with JSONB metadata support
- **Migrations**: Drizzle Kit for schema management
- **Fallback**: In-memory storage implementation for development/testing

### Authentication & Authorization
- **Current State**: No authentication system implemented
- **Session Management**: Basic session setup with connect-pg-simple (configured but not actively used)

### Key Features & Design Patterns
- **Monorepo Structure**: Shared schema and types between client and server
- **Type Safety**: End-to-end TypeScript with Zod for runtime validation
- **Component Architecture**: Modular React components with proper separation of concerns
- **Real-time Updates**: Mutation-based state updates with optimistic UI patterns
- **Responsive Design**: Mobile-first design with responsive breakpoints
- **Theme Support**: Light/dark theme switching with system preference detection

### Processing Logic
- **URL Detection**: Pattern matching for various Amazon URL formats
- **Link Resolution**: Axios-based HTTP client for resolving shortened URLs
- **ASIN Extraction**: Cheerio-based HTML parsing for product information
- **Search Integration**: Amazon Fresh search URL generation for non-URL inputs

## External Dependencies

### Core Dependencies
- **@neondatabase/serverless**: PostgreSQL database connection for serverless environments
- **drizzle-orm**: Type-safe SQL query builder and ORM
- **express**: Web application framework for Node.js
- **axios**: HTTP client for making requests to external services
- **cheerio**: Server-side HTML parsing for extracting product information

### UI & Frontend Libraries
- **@radix-ui/***: Comprehensive set of accessible UI primitives
- **@tanstack/react-query**: Server state management and caching
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Type-safe CSS class composition
- **wouter**: Lightweight React router
- **qrcode.react**: QR code generation component

### Development & Build Tools
- **vite**: Fast build tool and development server
- **tsx**: TypeScript execution for Node.js
- **esbuild**: Fast JavaScript bundler for production builds
- **@replit/vite-plugin-***: Replit-specific development tools

### Validation & Utilities
- **zod**: TypeScript-first schema validation
- **date-fns**: Date utility library
- **nanoid**: URL-safe unique ID generator
- **clsx & tailwind-merge**: Conditional CSS class utilities

The application is designed to be deployed on Replit with automatic database provisioning and environment variable management. The architecture supports both development and production environments with appropriate tooling for each context.