# Project Management System

## Overview

This is a full-stack project management application built with React, Express, and PostgreSQL. The system allows users to create and manage projects with Work Breakdown Structure (EDT/WBS), team management, and budget tracking capabilities. It features a modern UI built with shadcn/ui components and provides comprehensive project planning and monitoring tools.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript in single-page application (SPA) mode
- **UI Library**: shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling
- **State Management**: TanStack React Query for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Build Tool**: Vite for fast development and optimized production builds
- **Form Handling**: React Hook Form with Zod validation through @hookform/resolvers

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API with JSON request/response format
- **Request Handling**: Express middleware for JSON parsing, URL encoding, and error handling
- **Development Server**: Integration with Vite for hot module replacement in development

### Data Storage Solutions
- **Database**: PostgreSQL with connection pooling
- **ORM**: Drizzle ORM for type-safe database operations
- **Database Provider**: Neon Database serverless PostgreSQL
- **Migration Management**: Drizzle Kit for schema migrations and management
- **Schema Validation**: Zod schemas for runtime type checking and validation

### Database Schema Design
The system uses four core entities:
- **Projects**: Main project information including name, description, dates, budget, and status
- **EDT Tasks**: Work breakdown structure tasks with hierarchical levels and dependencies
- **Team Members**: Project team with roles, departments, and hourly rates
- **Budget Items**: Detailed budget tracking with categories, quantities, and costs

### Authentication and Authorization
- **Session Management**: Express sessions with PostgreSQL storage using connect-pg-simple
- **User Management**: User table with username-based authentication (implementation in progress)

### External Dependencies

#### Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle ORM**: Type-safe database toolkit with PostgreSQL dialect

#### UI and Styling
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **shadcn/ui**: Pre-built component library based on Radix UI primitives
- **Radix UI**: Headless UI components for accessibility and customization
- **Lucide React**: Icon library for consistent iconography

#### Development Tools
- **Vite**: Build tool with hot module replacement and optimized bundling
- **TypeScript**: Static type checking for both frontend and backend
- **ESBuild**: Fast JavaScript bundler for production builds

#### Data Management
- **TanStack React Query**: Server state management with caching and synchronization
- **React Hook Form**: Form state management with validation
- **Zod**: Schema validation for both client and server-side data validation
- **date-fns**: Date manipulation and formatting utilities

#### Export Capabilities
The system includes export functionality for:
- PDF reports (implementation ready for jsPDF integration)
- Excel files (ready for xlsx library integration) 
- CSV exports for budget and project data

#### Development Environment
- **Replit Integration**: Custom Vite plugins for Replit development environment
- **Error Handling**: Runtime error overlay for development debugging
- **Code Analysis**: Cartographer plugin for code visualization in Replit