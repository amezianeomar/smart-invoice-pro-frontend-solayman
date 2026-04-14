# Smart Invoice Pro

A modern, full-featured invoice management and CRM application built with React, Vite, and Tailwind CSS. Smart Invoice Pro provides comprehensive tools for managing invoices, quotations, clients, payments, and business statistics with a beautiful dark/light mode UI.

## 🎯 Overview

Smart Invoice Pro is a professional business management application designed for freelancers and small to medium-sized enterprises. It offers a complete suite of tools for invoice generation, client relationship management, financial tracking, and business analytics—all wrapped in a modern, responsive interface.

## 🔧 Tech Stack

### Frontend Framework
- **React 19.2** - UI library with latest features and optimizations
- **Vite 8.0** - Next-generation frontend build tool for fast development and production builds
- **React Router DOM 7.13** - Client-side routing for seamless navigation

### State Management & Data Fetching
- **Redux Toolkit 2.11** - Predictable state management
- **React Redux 9.2** - Official React bindings for Redux
- **TanStack React Query 5.99** - Server state management and caching
- **Axios 1.15** - HTTP client for API requests

### UI & Styling
- **Tailwind CSS 4.2** - Utility-first CSS framework
- **Tailwind CSS Vite 4.2** - Vite plugin for optimized Tailwind compilation
- **Tailwind Merge 3.5** - Utility merging for dynamic class composition
- **Lucide React 1.8** - Beautiful, consistent icon library

### Form & Validation
- **React Hook Form 7.72** - High-performance form library
- **Zod 4.3** - TypeScript-first schema validation

### Animations
- **Framer Motion 12.38** - Production-ready motion library
- **Motion 12.38** - Complementary animation utilities

### Utilities
- **date-fns 4.1** - Modern date utility library
- **clsx 2.1** - Utility for constructing className strings conditionally

### Development Tools
- **ESLint 9.39** - Code quality and consistency
- **Tailwind CSS PostCSS** - PostCSS support for Tailwind
- **Autoprefixer 10.4** - Automatic vendor prefixing

## 📋 Application Routes

### Public Routes
| Route | Component | Purpose |
|-------|-----------|---------|
| `/` | LandingPage | Public landing page with marketing content |
| `/login` | AuthPage | User login authentication |
| `/register` | AuthPage | User registration |

### Authenticated Routes (Dashboard)
All dashboard routes are protected under `/dashboard/*` and use the DashboardLayout wrapper:

| Route | Component | Purpose |
|-------|-----------|---------|
| `/dashboard` | Dashboard | Main dashboard with KPI metrics and overview |
| `/dashboard/factures` | FacturesList | List and manage all invoices |
| `/dashboard/factures/nouvelle` | CreateInvoiceForm | Create new invoice |
| `/dashboard/devis` | Devis | Manage quotations/estimates |
| `/dashboard/paiements` | Paiements | Track and manage payments |
| `/dashboard/clients` | ClientsList | Manage client database |
| `/dashboard/catalogue` | Catalogue | Product/service catalog management |
| `/dashboard/statistiques` | Statistiques | Business analytics and reporting |
| `/dashboard/parametres` | Settings | Application settings and configuration |

## 📁 Project Structure

```
smart-invoice-pro/
├── src/
│   ├── App.jsx                    # Main application component with routing
│   ├── main.jsx                   # React DOM entry point
│   ├── index.css                  # Global styles
│   ├── App.css                    # App-level styles
│   │
│   ├── components/                # Reusable components
│   │   ├── Footer.jsx             # Footer component
│   │   ├── LogoMarquee.jsx        # Animated logo carousel
│   │   ├── Navbar.jsx             # Navigation bar
│   │   ├── dashboard/             # Dashboard-specific components
│   │   │   ├── EcommerceMetrics.jsx
│   │   │   ├── MonthlySalesChart.jsx
│   │   │   └── RecentInvoices.jsx
│   │   └── ui/                    # Shared UI components
│   │       ├── index.jsx          # UI components export
│   │       └── States.jsx         # State/status display components
│   │
│   ├── context/                   # React Context for state
│   │   └── SidebarContext.jsx     # Sidebar state management
│   │
│   ├── layout/                    # Layout components
│   │   ├── AppHeader.jsx          # Header with theme toggle
│   │   ├── AppSidebar.jsx         # Navigation sidebar
│   │   └── DashboardLayout.jsx    # Dashboard wrapper layout
│   │
│   ├── pages/                     # Full-page components
│   │   ├── AuthPage.jsx           # Login/Register page
│   │   ├── Catalogue.jsx          # Product catalog
│   │   ├── ClientsList.jsx        # Clients management
│   │   ├── ComingSoon.jsx         # Coming soon placeholder
│   │   ├── CreateInvoiceForm.jsx  # Invoice creation form
│   │   ├── Dashboard.jsx          # Main dashboard
│   │   ├── Devis.jsx              # Quotations page
│   │   ├── FacturesList.jsx       # Invoices list
│   │   ├── LandingPage.jsx        # Public landing page
│   │   ├── Paiements.jsx          # Payments page
│   │   ├── Settings.jsx           # Settings page
│   │   └── Statistiques.jsx       # Analytics page
│   │
│   ├── sections/                  # Landing page sections
│   │   ├── FAQ.jsx                # FAQ section
│   │   ├── Features.jsx           # Features showcase
│   │   ├── Hero.jsx               # Hero section
│   │   ├── Pricing.jsx            # Pricing section
│   │   └── Testimonials.jsx       # Customer testimonials
│   │
│   └── assets/                    # Static assets
│
├── public/                        # Public static files
│   └── images/                    # Hero and feature images
│       ├── crm-feature.jfif
│       ├── dash-invoice.avif
│       ├── dash-tva.avif
│       └── invoice-feature.jfif
│
├── package.json                   # Project dependencies
├── vite.config.js                 # Vite configuration
├── eslint.config.js               # ESLint rules
├── index.html                     # HTML entry point
└── README.md                      # This file
```

## ⚡ Key Features

### Dashboard & Metrics
- **Real-time KPI Dashboard** - Track key business metrics at a glance
- **Sales Charts** - Visual representation of sales trends
- **Recent Invoices Widget** - Quick access to latest transactions

### Invoice Management
- **Create Invoices** - Comprehensive invoice creation form
- **Invoice List** - View all invoices with filtering and sorting
- **Invoice Details** - Track invoice status and payments

### Client Management
- **Client Database** - Store and manage all client information
- **Client Tracking** - Monitor client interactions and history

### Financial Management
- **Quotations/Devis** - Create and manage business estimates
- **Payment Tracking** - Monitor incoming and outgoing payments
- **Product Catalog** - Maintain a catalog of products/services

### Analytics & Reporting
- **Statistics Dashboard** - Comprehensive business analytics
- **Sales Trends** - Visual analysis of business performance

### User Experience
- **Dark/Light Mode** - Theme switching with smooth transitions
- **Responsive Design** - Mobile-first, fully responsive layout
- **Animated UI** - Smooth animations powered by Framer Motion
- **Accessible Forms** - React Hook Form with Zod validation

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ 
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd smart-invoice-pro
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment configuration** (if needed)
   ```bash
   cp .env.example .env.local
   ```

### Development

Start the development server with hot module replacement:

```bash
npm run dev
```

The application will be available at `http://localhost:5173` (default Vite port).

**Features during development:**
- Fast Refresh - Changes reflect instantly
- ESLint checking - Code quality validation
- Full source maps for debugging

### Build for Production

Create an optimized production build:

```bash
npm run build
```

This creates a `dist/` directory with minified and optimized assets.

### Preview Production Build

Test the production build locally:

```bash
npm run preview
```

### Linting

Run ESLint to check code quality:

```bash
npm run lint
```

## 🏗️ Architecture

### Component Hierarchy
```
App (root with routing)
├── LandingPage (public)
├── AuthPage (login/register)
└── DashboardLayout (protected, with sidebar/header)
    └── Dashboard, FacturesList, etc. (nested routes)
```

### State Management
- **Global State**: Redux Toolkit (if needed for complex state)
- **Server State**: React Query for API data
- **Local UI State**: React Context (Sidebar state)
- **Form State**: React Hook Form

### Styling Approach
- **Tailwind CSS** - Utility-first CSS framework
- **Dark Mode** - Built-in dark mode support with `dark:` prefix
- **Custom Animations** - CSS animations and Framer Motion
- **Responsive Design** - Mobile-first approach with Tailwind breakpoints

## 📦 API Integration

The application is configured to work with backend APIs via:
- **Axios** - HTTP requests with interceptors and error handling
- **TanStack React Query** - Automatic caching and synchronization
- **Redux Toolkit** - State management for API responses

## 🔐 Authentication

Authentication flow:
1. User navigates to `/login` or `/register`
2. Credentials submitted via AuthPage
3. Token stored and used for protected routes
4. Dashboard routes require authentication
5. Session maintained via token in state/storage

## 🎨 Theming

The application supports dark and light modes:
- **Theme Toggle**: Located in AppHeader
- **Storage**: Theme preference can be persisted
- **System Default**: Can detect system preference
- **Smooth Transitions**: CSS `transition-colors` for smooth theme changes

## 📱 Responsive Breakpoints

Uses Tailwind's standard breakpoints:
- **sm**: 640px
- **md**: 768px
- **lg**: 1024px
- **xl**: 1280px
- **2xl**: 1536px

## 🔄 Browser Support

- Chrome/Edge (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 Code Quality

### ESLint Configuration
- React recommended rules
- React Hooks rules
- React Refresh rules

### TypeScript Readiness
The project can easily be migrated to TypeScript. See the ESLint configuration for TS setup guidance.

## 🤝 Contributing

When contributing to this project:
1. Follow the existing component structure
2. Use React Hook Form for new forms
3. Maintain Tailwind CSS utility-first approach
4. Add Zod validation for form data
5. Run ESLint before committing

## 📄 License

[Add your license here]

## 🆘 Support

For issues and questions:
- Check existing documentation
- Review component comments
- Examine routing structure in App.jsx
- Review Redux/Query setup for state management

---

**Last Updated**: April 2026  
**Version**: 0.0.0  
**Build Tool**: Vite 8.0  
**React Version**: 19.2
