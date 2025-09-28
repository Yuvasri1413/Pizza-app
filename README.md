# 🍕 Fast React Pizza

A modern, full-stack pizza ordering application built with React, showcasing advanced state management, routing, and real-time features. This project demonstrates professional React development patterns and best practices.


## ✨ Features

- 🍕 **Interactive Menu** - Browse and customize pizza selections
- 🛒 **Shopping Cart** - Add/remove items with real-time updates
- 📍 **Order Tracking** - Real-time order status and location tracking
- 👤 **User Management** - Customer profiles and order history
- 📱 **Responsive Design** - Mobile-first approach with Tailwind CSS
- ⚡ **Fast Performance** - Optimized with Vite and modern React patterns
- 🔄 **State Management** - Redux Toolkit for predictable state updates
- 🛣️ **Client-side Routing** - React Router for seamless navigation

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18.0.0 or higher
- **npm** (bundled with Node.js)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Pizzaapp
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173`

## 📦 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Create production build in `dist/` |
| `npm run preview` | Preview production build locally |

## 🏗️ Project Architecture

```
src/
├── features/           # Feature-based modules
│   ├── cart/          # Shopping cart functionality
│   ├── menu/          # Pizza menu and items
│   ├── order/         # Order management
│   └── user/          # User authentication
├── services/          # API and external services
│   ├── apiRestaurant.js
│   └── apiGeocoding.js
├── ui/               # Shared UI components
│   ├── AppLayout.jsx
│   ├── Header.jsx
│   └── components/
├── utils/            # Utility functions
└── store.js          # Redux store configuration
```

## 🛠️ Tech Stack

### Core Technologies
- **React 18.2.0** - Modern React with hooks and concurrent features
- **Vite 4.2.0** - Lightning-fast build tool and dev server
- **React Router DOM 6.11.0** - Declarative routing for React

### State Management
- **Redux Toolkit 1.9.5** - Simplified Redux with less boilerplate
- **React Redux 8.0.5** - Official React bindings for Redux

### Styling & UI
- **Tailwind CSS 3.3.2** - Utility-first CSS framework
- **PostCSS 8.4.23** - CSS transformation tool
- **Autoprefixer 10.4.14** - Automatic vendor prefixing

### Development Tools
- **ESLint 8.39.0** - Code linting and quality
- **Prettier 2.8.8** - Code formatting
- **TypeScript Support** - Type definitions for React

## 🎯 Key Features Explained

### State Management
- **Redux Toolkit** provides simplified state management
- **Feature-based slices** for cart and user state
- **Predictable state updates** with reducers

### Routing
- **React Router v6** with data loaders and actions
- **Nested routing** for complex layouts
- **Error boundaries** for graceful error handling

### API Integration
- **RESTful API** integration with external pizza service
- **Geocoding service** for location-based features
- **Error handling** with user-friendly messages

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

The production build is optimized and ready for deployment to any static hosting service.

## 📁 Project Structure Details

### Features (`src/features/`)
- **Cart**: Shopping cart state management and UI
- **Menu**: Pizza menu display and item selection
- **Order**: Order creation, tracking, and management
- **User**: User authentication and profile management

### Services (`src/services/`)
- **API Integration**: External API calls and data fetching
- **Geocoding**: Location services for delivery tracking

### UI Components (`src/ui/`)
- **Reusable Components**: Button, LinkButton, Error, Loader
- **Layout Components**: AppLayout, Header, Home
- **Shared Styling**: Consistent design system

## 🔧 Configuration Files

- `vite.config.js` - Vite build configuration
- `tailwind.config.js` - Tailwind CSS customization
- `postcss.config.js` - PostCSS plugins configuration
- `prettier.config.cjs` - Code formatting rules

## 📚 Learning Resources

This project is part of the **Ultimate React Course** and demonstrates:
- Modern React patterns and best practices
- State management with Redux Toolkit
- Client-side routing with React Router
- API integration and data fetching
- Responsive design with Tailwind CSS
- Component composition and reusability


---

**Built with ❤️ using React, Redux Toolkit, and Tailwind CSS**
