# Attendance Management System

This is the frontend application for the Face Recognition Attendance System. It provides a user-friendly interface for employees to mark attendance using face recognition and for administrators to manage employees, departments, and view attendance reports.

## Features

- **Face Recognition Attendance**: Secure and quick check-in/check-out using webcam.
- **Dashboard**: specialized views for Admins and Employees.
- **Employee Management**: Add, edit, and manage employee records.
- **Face Enrollment**: Capture and enroll employee faces for recognition.
- **Department Management**: Organize employees into departments.
- **Attendance History**: View personal or organization-wide attendance records.
- **Reports**: Generate and view attendance statistics.
- **Settings**: Configure work hours, late thresholds, and recognition sensitivity.

## Technology Stack

- **Framework**: React with Vite
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: Shadcn UI
- **Icons**: Lucide React
- **Routing**: React Router DOM

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd attendance_management_deployment
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configuration**
   Create a `.env` file in the root directory and configure the backend API URL.
   
   ```env
   VITE_API_URL=http://check-in-backend.duckdns.org:5000
   ```
   > **Note**: The default fallback is `http://localhost:5000` if the variable is not set.

4. **Run Development Server**
   ```bash
   npm run dev
   ```

   The application will be available at `http://localhost:8080` (or the port shown in your terminal).

## Project Structure

- `src/components`: Reusable UI components and specific feature components.
- `src/pages`: Main application pages (Dashboard, Employees, etc.).
- `src/contexts`: React Contexts (e.g., AuthContext).
- `src/layouts`: Layout wrappers.
- `src/utils`: Utility functions.
- `src/config.ts`: Centralized configuration.

## Deployment

Build the application for production:

```bash
npm run build
```

The output will be in the `dist` directory, ready to be served by any static file server.
