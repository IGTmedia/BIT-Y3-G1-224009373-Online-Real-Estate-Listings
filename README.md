# Online Real Estate Listings System

**Student:** IRATABAYE SAMUEL  
**Registration number:** 224009373  
**Repository** `BIT-Y3-G1-224009373-OnlineRealEstate`

A vanilla PHP + MySQL web application. Agents can manage property listings; visitors can search listings and submit enquiries; authenticated users can manage their own listings and enquiries.

## Requirements

* PHP 8.1+ with PDO MySQL and mbstring extensions
* MySQL 8.0+ or MariaDB 10.5+
* Apache (XAMPP/WAMP/LAMP) with URL rewriting enabled, or PHP's built-in server
* A modern browser

## Setup (XAMPP)

1. Copy the `OnlineRealEstate` folder into `htdocs`.
2. Create a MySQL database by importing `database/schema.sql`, then `database/seed.sql` (phpMyAdmin or command line).
3. Edit `config/config.php` and set the database host, database name, username and password.
4. Ensure Apache rewrite support is enabled. The included `.htaccess` routes requests to `public/index.php`.
5. Open `http://localhost/OnlineRealEstate/public/`.
6. Register a new account. For testing, seed data includes a demo agent account:

   * Email: `iratabayesamuel@gmail.com`
   * Password: `isa123455`
Change this password immediately in any non-demo environment.

## Built-in PHP server

For the built-in server, first change `BASE\_URL` in `config/config.php` to an empty string (`''`), then run from the project root:

```bash
php -S localhost:8000 -t public public/router.php
```

Then visit `http://localhost:8000`. Restore `BASE\_URL` to `/OnlineRealEstate/public` when returning to the XAMPP setup above.

## Routes

* `GET /` — home and property listings
* `GET /login`, `POST /login`
* `GET /register`, `POST /register`
* `POST /logout`
* `GET /properties/create`, `POST /properties`
* `GET /properties/{id}`
* `GET /properties/{id}/edit`, `POST /properties/{id}/update`, `POST /properties/{id}/delete`
* `GET /agents`, `GET /agents/{id}`, `GET /agents/{id}/edit`
* Agent profiles are created during the first property-publication workflow; `POST /agents/{id}/update` and `POST /agents/{id}/delete` manage the signed-in user’s own profile.
* `GET /enquiries`, `POST /enquiries`, `GET /enquiries/{id}/edit`
* `POST /enquiries/{id}/update`, `POST /enquiries/{id}/delete`
* `GET /api/properties?q=...` — JSON live-search endpoint

All mutating routes use POST and require a valid CSRF token. The `users` entity is managed through registration/login; agents, properties and enquiries have CRUD interfaces. A logged-in user can edit their own profile/agent record and manage their own listings/enquiries.

## Security notes

* Passwords are stored using `password\_hash()` and checked with `password\_verify()`.
* PDO prepared statements are used for database operations.
* Output is escaped with `htmlspecialchars()`.
* CSRF tokens are checked on every POST request.
* Server-side validation is performed; sessions use strict mode and regenerate the session ID on login.
* The demo seed account is for local testing only. Remove it before deployment.
* For production, add HTTPS, rate limiting, email verification, stronger role/ownership administration, secure backups, and environment-based secrets.

## Database

Four core entities are included: `users`, `agents`, `properties`, and `enquiries`. Foreign keys and indexes are defined in `database/schema.sql`. `agents.user\_id` links an agent profile to a login account. `properties.agent\_id` links listings to agents, and `enquiries.property\_id` links enquiries to properties.

## Test evidence

Use the test plan in `docs/TEST\_PLAN.md`. The PHP files and JavaScript have passed syntax checks in the build environment. The ZIP structure, seed login hash, and required files were checked. Full browser-to-MySQL integration testing still needs to be performed in your local PHP/MySQL environment using the test plan below.

## Demo

Record a 2–3 minute screen demonstration showing registration/login, adding/editing a property, live search, submitting an enquiry, and viewing/managing enquiries.

## Property photo uploads (added)

* Agents can upload up to 10 photos when creating a property or editing an existing property.
* Supported formats: JPG/JPEG, PNG and WEBP; maximum 5 MB per image.
* Existing photos are displayed on the edit form and can be individually removed.
* The property details page displays the saved gallery, and the first uploaded image is used as the listing card cover.
* Uploaded files are stored in `public/uploads/properties/`; image metadata is stored in the `property\_images` table.

### Existing database upgrade

If you already have `online\_real\_estate` and do not want to recreate it, open phpMyAdmin, select the database, choose **Import**, and run `database/migration\_add\_property\_images.sql` once. Do not re-import `schema.sql` into an existing database because it drops and recreates the tables.

