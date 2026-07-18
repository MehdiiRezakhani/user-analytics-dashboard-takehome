# User Analytics Dashboard - Take-Home Assignment

## Overview

This is a fully functional User Analytics Dashboard built with Next.js (frontend) and Node.js/Express (backend). The project was initially provided with several bugs and issues that needed to be identified and fixed to make it work correctly end-to-end.

## Features

- **Real-time Analytics Display**: Shows total active users, daily event counts, and peak usage hours
- **Interactive Bar Chart**: Visualizes usage patterns over time
- **UTC-Based Reporting**: All timestamps and calculations are performed in UTC to ensure consistency across different timezones
- **Type-Safe API**: Full TypeScript implementation with proper type definitions

## Tech Stack

### Frontend
- **Next.js 14.2.4** - React framework for production
- **React 18.3.1** - UI library
- **TypeScript 5.4.5** - Type safety
- **Tailwind CSS 3.4.4** - Styling
- **Vitest 1.6.0** - Testing framework

### Backend
- **Node.js** - Runtime environment
- **Express 4.19.2** - Web framework
- **TypeScript 5.4.5** - Type safety
- **CORS 2.8.5** - Cross-origin resource sharing

## Project Structure

```
.
├── backend/
│   ├── src/
│   │   ├── data/
│   │   │   └── db.json          # Mock analytics data
│   │   └── server.ts            # Express API server
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx     # Dashboard UI component
│   │   │   ├── layout.tsx
│   │   │   └── page.tsx
│   │   └── lib/
│   │       ├── analytics.ts     # Analytics calculation functions
│   │       ├── analytics.test.ts # Test suite
│   │       └── api.ts           # API client
│   └── package.json
├── DEBUG_LOG.md                 # Detailed documentation of all fixes
├── TASK.md                      # Original assignment requirements
└── package.json                 # Root package for running both services
```

## Installation & Setup

### Prerequisites
- Node.js (v20 or higher recommended - see `.nvmrc`)
- npm

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/MehdiiRezakhani/user-analytics-dashboard-takehome
   cd user-analytics-dashboard-takehome
   ```

2. **Install all dependencies**
   ```bash
   npm run setup
   ```
   This will install dependencies for the root, backend, and frontend.

3. **Run the application**
   ```bash
   npm run dev
   ```
   This starts both backend (port 5050) and frontend (port 3001) concurrently.

4. **Access the dashboard**
   Open your browser and navigate to:
   ```
   http://localhost:3001/dashboard
   ```

### Alternative: Docker

Run the entire application using Docker:
```bash
docker compose up --build
```

Then access at `http://localhost:3001/dashboard`

## Available Scripts

### Root Level
- `npm run setup` - Install all dependencies (root, backend, frontend)
- `npm run dev` - Run both backend and frontend concurrently
- `npm run dev:backend` - Run backend only
- `npm run dev:frontend` - Run frontend only
- `npm test` - Run the test suite

### Backend
- `npm run dev` - Start development server with hot reload
- `npm run build` - Compile TypeScript to JavaScript
- `npm start` - Run production build

### Frontend
- `npm run dev` - Start Next.js development server
- `npm run build` - Create production build
- `npm start` - Run production server
- `npm test` - Run tests with Vitest

## Testing

The project includes a comprehensive test suite that validates UTC-based calculations:

```bash
npm test
```

All tests run under the `America/New_York` timezone to ensure UTC calculations work correctly regardless of the system timezone.

### Test Coverage
- ✅ Total clicks for a UTC calendar day
- ✅ Peak hour calculation in UTC
- ✅ Time formatting in UTC (HH:MM format)

## Issues Fixed

This project was inherited with multiple bugs. All issues have been identified and fixed:

1. **UTC Timezone Handling** - Fixed date/time calculations to use UTC methods
2. **Time Formatting** - Corrected chart axis labels to display UTC time consistently
3. **Backend Async/Await** - Fixed missing await for async data loading
4. **CORS Configuration** - Updated origin to match frontend port
5. **Authentication Headers** - Aligned frontend/backend auth header expectations
6. **API Response Format** - Transformed backend response to match frontend interface

For detailed information about each fix, see [`DEBUG_LOG.md`](./DEBUG_LOG.md).

## Expected Dashboard Values

The dashboard displays the following metrics based on the mock dataset:

| Metric | Value |
|--------|-------|
| Total Active Users | **1,420** |
| Events on 2026-06-21 (UTC) | **102** |
| Peak Hour (UTC) | **22:00** (51 events) |
| Chart Labels | UTC time in HH:MM format |

## API Documentation

### Endpoints

#### `GET /api/analytics`
Returns analytics data for the dashboard.

**Headers:**
```
X-Auth-Token: demo-secret-token
```

**Response:**
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalActive": 1420
    },
    "timeline": [
      {
        "timestamp": "2026-06-20T20:00:00Z",
        "clicks": 38
      }
    ]
  }
}
```

#### `GET /health`
Health check endpoint.

**Response:**
```json
{
  "status": "up"
}
```

## Development Tools Used

This project was completed using modern AI-powered development tools:

- **Kiro IDE** - AI-powered development environment for rapid debugging and implementation
- **Claude Sonnet 4.5** - Advanced AI assistant for code analysis and problem-solving
- **Vibe Coding Tools** - Integrated toolchain for streamlined development workflow

These tools enabled:
- Quick identification of issues through systematic code analysis
- Efficient debugging with intelligent suggestions
- Minimal, targeted fixes that maintain code quality
- Comprehensive documentation generation
