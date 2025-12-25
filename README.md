# Online Course Management System

## Description

This is a web-based Online Course Management System built with PHP and MySQL. It allows students to register, enroll in courses, view their profiles, and manage enrollments. Administrators can manage courses, students, departments, and view logs.

## Features

- Student Registration and Login
- Course Enrollment
- Profile Management
- Change Password
- Enroll History
- Admin Panel for managing:
  - Courses
  - Departments
  - Levels
  - Semesters
  - Sessions
  - Students
  - News
  - User Logs

## Technologies Used

- PHP
- MySQL
- Bootstrap
- jQuery
- Font Awesome

## Installation

1. Clone or download the repository.
2. Move the `public/` folder to your web server's document root (e.g., `/var/www/html/` for Apache).
3. Import the database: Use phpMyAdmin or MySQL command line to import `database/onlinecourse.sql`.
4. Update `app/includes/config.php` with your database credentials if necessary.
5. Ensure the `uploads/` directory is writable for photo uploads.
6. Access the application via your web browser.

## Folder Structure

- `public/`: Web-accessible files (HTML, PHP, assets)
- `app/`: Application logic and includes
- `database/`: SQL dump
- `uploads/`: Uploaded files (student photos)

## Usage

- Student login: Use the main index.php
- Admin login: Access /admin/

## Contributing

Feel free to contribute.

## License

This project is open source.
