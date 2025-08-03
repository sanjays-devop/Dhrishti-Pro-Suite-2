# Dhrishti Pro - Professional Services Management Platform

## Overview

Dhrishti Pro is a comprehensive Professional Services Management Platform designed for CA firms and professional service providers. Built with a modern full-stack architecture, it features a React frontend with TypeScript, Express.js backend, and PostgreSQL database using Drizzle ORM. The application includes user authentication, timesheet management, analytics dashboard, advanced work-hour intelligence monitoring, AI-powered fee prediction, and a customizable theme system. The platform emphasizes user experience with a professional, polished interface and responsive design using shadcn/ui components.

## Recent Updates (January 2025)

- **Fixed Theme System**: Resolved dark/light theme toggle functionality and accent color system
- **Enhanced Professional Styling**: Added professional typography, button styling, and animations
- **Work Intelligence System**: Implemented optional high-fidelity activity monitoring for accurate billing
- **AI Fee Prediction Engine**: Added intelligent fee estimation based on project complexity and historical data
- **Tabbed Dashboard Interface**: Organized features into Dashboard, Work Intelligence, AI Pricing, and Analytics tabs
- **Authentication Improvements**: Fixed login system with proper demo credentials display
- **Button Functionality**: Ensured all application buttons are functional with proper styling
- **Professional UI Formatting**: Applied consistent spacing, typography, and visual hierarchy

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development
- **Build Tool**: Vite for fast development and optimized production builds
- **UI Library**: shadcn/ui components built on Radix UI primitives for accessible, customizable interfaces
- **Styling**: Tailwind CSS with CSS variables for dynamic theming and responsive design
- **State Management**: React Query (@tanstack/react-query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Forms**: React Hook Form with Zod validation for type-safe form handling

### Backend Architecture
- **Runtime**: Node.js with TypeScript and ES modules
- **Framework**: Express.js for REST API development
- **Database ORM**: Drizzle ORM for type-safe database operations and migrations
- **Authentication**: Session-based authentication with credential validation
- **Development**: tsx for TypeScript execution in development mode
- **Production Build**: esbuild for efficient server-side bundling

### Data Storage Solutions
- **Database**: PostgreSQL as the primary database
- **Connection**: Neon Database serverless PostgreSQL for cloud hosting
- **Schema Management**: Drizzle migrations for version-controlled database changes
- **Tables**: Users, user preferences, projects, and timesheet entries with proper relationships

### Authentication and Authorization
- **Strategy**: Simple username/password authentication with session management
- **User Management**: User profiles with customizable preferences and settings
- **Security**: Password validation and user session persistence in localStorage
- **Role System**: Foundation for role-based access control (extensible architecture)

### Theme and Customization System
- **Dynamic Theming**: CSS custom properties for real-time theme switching
- **Theme Options**: Light/dark mode with multiple accent color schemes
- **Typography**: Multiple font family options (Inter, Roboto, Open Sans, etc.)
- **Usage Limits**: Monthly limits on theme customization changes to prevent abuse
- **Persistence**: User preferences stored in database and synced across sessions

### Analytics and Reporting
- **Time Tracking**: Comprehensive timesheet entry management with project association
- **Analytics Engine**: Real-time calculation of billable hours, utilization rates, and productivity metrics
- **Period Filtering**: Flexible date range selection with predefined periods (today, week, month, etc.)
- **Data Visualization**: Charts and metrics for time analysis and performance tracking

## External Dependencies

### Core Framework Dependencies
- **@neondatabase/serverless**: Neon Database client for PostgreSQL connectivity
- **drizzle-orm** & **drizzle-kit**: Type-safe ORM and migration tools
- **express**: Web framework for API development
- **react** & **react-dom**: Frontend framework and rendering

### UI and Design Libraries
- **@radix-ui/react-***: Comprehensive set of accessible UI primitives
- **tailwindcss**: Utility-first CSS framework for styling
- **class-variance-authority**: Utility for creating variant-based component APIs
- **lucide-react**: Modern icon library for React applications

### Development and Build Tools
- **vite**: Fast build tool and development server
- **typescript**: Static type checking for JavaScript
- **tsx**: TypeScript execution for Node.js development
- **esbuild**: Fast JavaScript bundler for production builds

### Form and Data Management
- **react-hook-form**: Performant forms library with minimal re-renders
- **@hookform/resolvers**: Validation resolvers for React Hook Form
- **zod**: TypeScript-first schema validation library
- **@tanstack/react-query**: Data fetching and caching library

### Development Environment
- **@replit/vite-plugin-***: Replit-specific plugins for development environment
- **postcss** & **autoprefixer**: CSS processing and vendor prefixing
- **wouter**: Minimalist routing library for React