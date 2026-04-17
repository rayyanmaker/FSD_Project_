# Frontend - Project Assignment Tracking System

This is the frontend application for the Project Assignment Tracking System built with React and TypeScript.

## Tech Stack

- **Framework**: React 18
- **Language**: TypeScript
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **Date Handling**: date-fns

## Setup Instructions

### Prerequisites

- Node.js (v14+)
- npm or yarn

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the root directory:

```
REACT_APP_API_URL=http://localhost:5000/api
```

### Running the Application

**Development**:
```bash
npm start
```

The app will open at `http://localhost:3000`

**Production**:
```bash
npm run build
```

## Project Structure

- `/src/components`: Reusable React components
  - `/Auth`: Login and Register components
  - `/ManagerDashboard`: Manager-specific components
  - `/DeveloperDashboard`: Developer-specific components
- `/src/pages`: Page components for routing
- `/src/services`: API service modules
- `/src/context`: React Context for state management
- `/src/App.tsx`: Main App component with routing

## Features

### Authentication
- User registration with email
- User login
- Role-based account creation (MANAGER/DEVELOPER)
- JWT token management

### Manager Dashboard
- ✅ Create new projects
- ✅ View all projects
- ✅ Assign developers to projects
- ✅ View all assignments
- ✅ Prevents overlapping assignments

### Developer Dashboard
- ✅ View assigned projects
- ✅ See project timelines and descriptions
- ✅ Track days remaining on projects
- ✅ Visual progress indicators

### UI Design
- Beautiful gradient backgrounds (Blue, Teal, Orange)
- Responsive design
- Smooth animations and transitions
- Status badges for assignments
- Progress bars for timeline tracking

## Available Routes

- `/login` - Login page
- `/register` - Registration page
- `/dashboard` - Role-based dashboard (redirects to manager or developer dashboard based on role)

## Important Notes

- All API calls are protected with JWT authentication
- The frontend automatically includes the JWT token in all API requests
- User data and token are persisted in localStorage
- Upon logout, authentication data is cleared

## Deployment

For production deployment:

```bash
npm run build
```

This creates an optimized production build in the `build/` directory.
