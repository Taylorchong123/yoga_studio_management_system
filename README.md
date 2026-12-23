# Yoga Studio Management System

A pure PHP based yoga studio management system for Final Year Project.
Handles instructor profiles, class scheduling, student management, timetables, and more.

## Project Structure

```
yoga_studio_management_system/
├── README.md
├── composer.json          (optional, for dependency management)
├── public/                // Public entry point
│   └── index.php
├── src/                   // Application source code
│   ├── includes/          // Configuration and UI components
│   │   ├── config.php
│   │   ├── header.php
│   │   └── footer.php
│   ├── pages/             // PHP pages (dashboard, insert, etc.)
│   │   ├── dashboard.php
│   │   ├── insert.php
│   │   ├── login.php
│   │   ├── myprofile.php
│   │   ├── mystudent.php
│   │   ├── mytimetable.php
│   │   └── update.php
│   └── assets/            // (optional, see assets/ at root)
├── assets/                // Static assets (CSS, JS, images)
│   ├── css/
│   │   ├── materialize.min.css
│   │   └── style.css
│   ├── js/
│   │   ├── materialize.min.js
│   │   └── init.js
│   └── images/            // Backgrounds, icons, etc.
├── vendor/                // Third‑party libraries
│   └── phpmailer/         // PHPMailer for email functionality
└── admin/                 // Admin panel (legacy, may be refactored)
```

## Prerequisites

- PHP >= 7.2
- PDO MySQL extension
- MySQL (or MariaDB) database
- Web server (Apache / Nginx) with URL rewriting support (optional)

## Installation

1. **Clone the repository** (or download the source).

   ```bash
   git clone https://github.com/Taylorchong123/yoga_studio_management_system.git
   cd yoga_studio_management_system
   ```

2. **Set up the database**:

   - Create a database named `yoga_studio`.
   - Import the provided SQL scripts (see `sql/` folder) or run the installation script.
   - Update `src/includes/config.php` with your DB credentials:

   ```php
   <?php
   $host = 'localhost';
   $db   = 'yoga_studio';
   $user = 'root';
   $pass = '';
   $charset = 'utf8mb4';
   $options = [
       PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
       PDO::ATTR_EMULATE_PREPARES => false,
   ];
   $dsn = "mysql:host=$host;dbname=$db;charset=$charset";
   try {
       $pdo = new PDO($dsn, $user, $pass, $options);
   } catch (\PDOException $e) {
       throw new \PDOException($e->getMessage(), (int)$e->getCode());
   }
   ```

3. **Place the project under a web server** document root, e.g.:

   - Apache: `/var/www/html/yoga_studio`
   - Nginx: configure `root /var/www/html/yoga_studio;` and enable `try_files`.

4. **Ensure correct file permissions** for `src/includes/config.php` (readable by the web server).

## Running the Application

- Start your web server and PHP‑enabled database.
- Open a browser and navigate to `http://localhost/yoga_studio/` (or your configured path).
- The `public/index.php` page will load, showing a welcome screen and quick links.

### Typical Workflow

- **User login**: Use `login.php` (accessible via `/src/login.php` or routed through the front controller).
- **Instructor dashboard**: `dashboard.php` – displays overview, profile, timetable, student list.
- **Add/manage classes**: `insert.php`, `update.php`.
- **Student view**: `mystudent.php`, `mytimetable.php`.
- **Profile management**: `myprofile.php`.

## Configuration

- `src/includes/config.php` – database connection settings.
- Optional: adjust base URL or path constants in a central config file if you move folders.

## Available Pages

| Page | URL (relative) | Description |
|------|----------------|-------------|
| Home | `public/index.php` | Welcome page |
| Login | `src/login.php` | Authenticate users |
| Dashboard | `src/dashboard.php` | Instructor main view |
| Insert Class | `src/insert.php` | Add a new class |
| My Profile | `src/myprofile.php` | Edit user profile |
| My Students | `src/mystudent.php` | List assigned students |
| My Timetable | `src/mytimetable.php` | View personal schedule |
| Update Class | `src/update.php` | Modify existing class |
| Logout | `src/logout.php` | End session |

## Dependencies

- **PHPMailer** (in `vendor/phpmailer/`) – used for sending registration confirmation / notification emails.
- **Materialize CSS/JS** – front‑end framework for responsive design (loaded from `assets/`).
- **jQuery** – included for any JavaScript interactions.

No composer install is required; the repository bundles all necessary libraries.

## Testing

- **Syntax check**: Run `php -l src/<page>.php` for each PHP file to ensure no parse errors.
- **Functional test**: Open the app in a browser, attempt login, create a class, verify database entries.
- **PHPUnit** (optional): If you add test files under `tests/`, run `vendor/bin/phpunit`.

## License

This project is part of a Final Year Project and is intended for educational purposes. See `LICENSE` for more details.

---

*Generated on Dec 2025*