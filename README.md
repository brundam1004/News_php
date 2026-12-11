# TechNews Portal (PHP & MySQL)

Web Technologies Coursework Project — Chanakya University.

## About the Project

TechNews is a dynamic news publishing website built using core PHP and MySQL. Visitors can browse published articles and search by keyword, registered users can log in to view their profile, and administrators can create, edit, and delete news articles.

## Tech Stack

- PHP
- MySQL
- HTML & CSS
- Bootstrap
- XAMPP (Apache & MySQL)

## Features

- **Public Pages:** Homepage with latest news, full article view, and keyword search.
- **User Accounts:** Registration with password hashing, login/logout, and user profile page.
- **Admin Panel:** Protected dashboard to add, edit, and delete news articles.

## How to Run Locally (XAMPP)

1. Start **Apache** and **MySQL** from the XAMPP Control Panel.
2. Copy the project folder to `C:\xampp\htdocs\mysite\TechNews_php`.
3. Open `http://localhost/phpmyadmin/` and create a database named `news_interface`.
4. Import `database.sql` into `news_interface`.
5. Verify database credentials in `app/config/database.php` (`host = 127.0.0.1`, `user = root`, `password = ""`).
6. Open `http://localhost/mysite/TechNews_php/public/` in your browser.

## Enabling Admin Access

1. Register a new account on the website.
2. In phpMyAdmin (`news_interface` → SQL tab), run:
   ```sql
   UPDATE users SET role='admin' WHERE email='your-email@example.com';
   ```
3. Log in again and open `http://localhost/mysite/TechNews_php/public/admin/`.

## Folder Layout

- `app/config/` — Database connection and session/CSRF helpers
- `app/views/` — Shared header and footer templates
- `public/` — Public pages (`index.php`, `article.php`, `search.php`, `login.php`, `register.php`, `profile.php`)
- `public/admin/` — Admin CRUD pages (`index.php`, `create.php`, `edit.php`, `delete.php`)
- `database.sql` — MySQL schema

## Author

**Brunda M**  
Chanakya University  
Web Technologies Coursework
