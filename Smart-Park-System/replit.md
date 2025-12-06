# Smart Parking Management System

## Overview
A complete frontend parking management system built with pure HTML, CSS, and JavaScript. All data is stored in the browser's LocalStorage, making it a fully functional demo without requiring a backend server.

## Project Structure
```
├── index.html          # Home page with navigation
├── user.html           # User dashboard for parking vehicles
├── admin.html          # Admin dashboard for system management
├── history.html        # Parking history and records
├── css/
│   └── style.css       # Complete responsive styling
├── js/
│   ├── storage.js      # LocalStorage management module
│   ├── user.js         # User dashboard functionality
│   └── admin.js        # Admin dashboard functionality
└── replit.md           # Project documentation
```

## Features

### User Portal (user.html)
- Real-time parking slot availability (green = available, red = occupied)
- Vehicle entry form with automatic slot assignment
- Vehicle exit functionality
- Personal parking history

### Admin Portal (admin.html)
- Secure admin login (Demo: admin / admin123)
- Add, edit, and delete parking slots dynamically
- Monitor all currently parked vehicles
- View complete system logs
- Reset system data functionality

### History Page (history.html)
- Complete table of all parking records
- Search by vehicle number or owner name
- Filter by status (completed/parked)
- Print-friendly layout

## Technical Details

### Data Storage
All data is stored in browser LocalStorage:
- `parking_slots` - Array of parking slot objects
- `parked_vehicles` - Array of currently parked vehicles
- `parking_history` - Array of completed parking records
- `system_logs` - Array of system activity logs
- `admin_credentials` - Admin login credentials

### Default Demo Data
On first load, the system initializes with:
- 12 parking slots
- Admin account (username: admin, password: admin123)
- Sample history entries for demonstration

## Design Features
- Clean, modern UI with responsive layout
- Color-coded parking slots (green/red)
- Mobile-friendly design
- Print-optimized stylesheets
- Well-commented code for documentation purposes

## Usage
1. Open index.html to access the home page
2. Click "User Portal" to park/exit vehicles
3. Click "Admin Portal" to manage the system (login required)
4. Click "History" to view all parking records

## Academic Integration
This project is designed to be suitable for:
- Word report documentation
- PowerPoint presentation slides
- Excel charts (data can be manually exported)
- Access ERD diagrams (structure documented above)
