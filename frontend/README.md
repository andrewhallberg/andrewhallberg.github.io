# Bird Collision Platform - Frontend

React-based frontend for the University of Minnesota Bird Collision Identification Platform.

## Tech Stack

- React 19
- Vite
- Tailwind CSS 4
- React Router 7

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
npm install
```

### Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and configure the API URL to match your backend.

### Development

```bash
npm run dev
```

The app will be available at http://localhost:5173

### Build

```bash
npm run build
```

### Lint

```bash
npm run lint
```

## Project Structure

```
src/
├── components/     # Reusable UI components
├── pages/         # Page components
├── hooks/         # Custom React hooks
├── contexts/      # React context providers
├── services/      # API service functions
├── utils/         # Utility functions
└── assets/        # Static assets (images, fonts, etc.)
```

## Features

- Email-only authentication
- Multi-image bird identification interface
- Image zoom functionality
- User dashboard with statistics
- Badge system for volunteer recognition
- Admin panel for data export
