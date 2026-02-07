# Vivekanand College - Smart Attendance System

A modern, responsive web-based attendance management system tailored for Vivekanand College. This system allows administrators to manage students, mark daily attendance, and generate detailed reports with CSV export capabilities.

## 🚀 Features
- **College Branding**: Custom colors, fonts, and official logo integration.
- **Admin Dashboard**: Overview of key actions with a premium tiled UI.
- **Student Management**: Add, view, and organize student records.
- **Attendance Marking**: Simple interface to mark students as Present or Absent.
- **Detailed Reports**: Filterable attendance history.
- **CSV Export**: Export attendance data for external record-keeping.
- **Mobile Responsive**: Fully optimized for mobile, tablet, and desktop screens.
- **About College Section**: Dedicated page showcasing college information.

## 🛠️ Technology Stack
- **Backend**: PHP 8.2+
- **Database**: MySQL (MariaDB)
- **Frontend**: HTML5, Vanilla CSS3 (Modern Flex/Grid)
- **Icons**: Font Awesome 6.0
- **Development Environment**: XAMPP (Localhost)

## 📥 Installation & Setup

### 1. Prerequisite
- Install [XAMPP](https://www.apachefriends.org/) on your system.

### 2. Setup Database
- Open `phpMyAdmin` (usually at `http://localhost/phpmyadmin`).
- Create a new database named `attendance_db`.
- Import the table structure (found in `backend/setup.php` or your exported `.sql` file).

### 3. Deploy Files
- Copy the `smart_attendance` folder to your XAMPP `htdocs` directory:
  `C:\xampp\htdocs\smart_attendance` (Windows) or `/Applications/XAMPP/xamppfiles/htdocs/smart_attendance` (Mac).

### 4. Access the Site
- Open your browser and navigate to:
  [http://localhost/smart_attendance/index.php](http://localhost/smart_attendance/index.php)

## 🔐 Login Credentials
- **Username**: `admin`
- **Password**: `admin123`

## 📁 Project Structure
```text
smart_attendance/
├── backend/            # PHP Logic (Login, Export, Database)
├── css/                # Custom Styles (style.css)
├── images/             # College Logo and UI Assets
├── includes/           # Reusable Components (Header, Footer)
├── index.php           # Admin Login Page
├── dashboard.php       # Main Admin Panel
├── add_student.php     # Student Registration
└── attendance_report.php # Data Visualization & Export
```

## 📱 Mobile View
The system uses a slide-out sidebar for mobile devices. Click the **Hamburger Menu** (top-left) on small screens to navigate.

---
© 2026 Vivekanand College. All Rights Reserved.
