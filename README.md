Student: IRATABAYE SAMUEL  
Registration number: 224009373  
Repository : `BIT-Y3-G1-224009373-OnlineRealEstate`

A PHP and MySQL web application for browsing, advertising and managing
real estate properties. Visitors can search listings, view property
details and send enquiries. Registered agents can manage their listings
and property photos.

Main features
User registration, login, and logout
Property listing by category: House, Apartment, Land, and Commercial
Property listing types: For Sale and For Rent
Property search and category filtering
Property details and descriptions
Multiple property photo uploads
Add, view, update, and remove property photos
Property listing management by the signed-in agent
Agent profiles
Customer enquiries and enquiry management
Property availability status
Room and bathroom information can be written in the property Description field.
Technologies
PHP 8+
MySQL or MariaDB
HTML5
CSS3
JavaScript
Apache web server (XAMPP, WAMP, or LAMP)
Requirements
PHP 8.1 or later
PHP extensions: PDO, PDO MySQL, Fileinfo, and mbstring
MySQL 8.0+ or a compatible MariaDB version
Apache with URL rewriting enabled
A modern web browser
Installation with XAMPP
Install and open XAMPP.
Start Apache and MySQL.
Extract the project folder into the XAMPP `htdocs` directory.
Make sure the folder is named `OnlineRealEstate`.
Open phpMyAdmin at `http://localhost/phpmyadmin`.
Create a database named `online_real_estate`.
Select the database and import `database/schema.sql`.
Import `database/seed.sql` to add the sample records.
Open `config/config.php` and confirm the database settings.
Visit `http://localhost/OnlineRealEstate/public/`.
Database configuration
The default local XAMPP configuration is:
```php
define('BASE_URL', '/OnlineRealEstate/public');
define('DB_HOST', '127.0.0.1');
define('DB_NAME', 'online_real_estate');
define('DB_USER', 'root');
define('DB_PASS', '');
```
If your MySQL username or password is different, update `DB_USER` and `DB_PASS` to match your local MySQL configuration.
Existing database installation
If the `online_real_estate` database already contains your project data, do not import `database/schema.sql` again because it drops and recreates the application tables.
For an existing database that does not yet have the property photo table:
Open phpMyAdmin.
Select `online_real_estate`.
Choose Import.
Import `database/migration_add_property_images.sql`.
Demo account
The sample database includes this local demonstration account:
Email: `iratabayesamuel@gmail.com`
Password: `isa12345678`
Use the account for local demonstration. Change the password before using the application in any shared or public environment.
Managing properties
Add a property
Sign in.
Select Add property.
Enter the property title, category, listing type, price, location, and description.
Select one or more property photos.
Publish the listing.
Update a property
Sign in with the account that owns the listing.
Open the property and choose Edit.
Update the property information.
Add more photos if needed.
Select Save changes.
Manage property photos
Upload up to 10 photos in one submission.
Supported formats: JPG/JPEG, PNG, and WEBP.
Maximum file size: 5 MB per image.
Existing photos are shown on the edit form.
Use Remove image to delete an individual photo.
The first uploaded photo is used as the listing cover image when available.
Uploaded image files are stored in `public/uploads/properties/`. Their records are stored in the `property_images` database table.
Project structure
```text
OnlineRealEstate/
├── app/
│   ├── Controllers/
│   ├── Core/
│   ├── Models/
│   └── Views/
├── config/
│   └── config.php
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── migration_add_property_images.sql
├── docs/
├── public/
│   ├── assets/
│   │   ├── css/
│   │   └── js/
│   ├── uploads/
│   │   └── properties/
│   ├── index.php
│   └── router.php
└── README.md
```
Security and deployment notes
Passwords are stored as password hashes.
Database operations use PDO prepared statements.
Form submissions use CSRF protection.
User-provided output is escaped before display.
Property management is restricted to the owner of the listing.
Keep database credentials private.
Use HTTPS, strong passwords, regular backups, and appropriate server permissions when deploying online.
Do not use the sample demonstration account on a public production website.
