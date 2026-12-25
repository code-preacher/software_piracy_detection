# Software Piracy Detection System

Sells software with licence keys and records where each key is activated.

## Features

- Users order software and receive a licence key
- Licence activation is logged by computer name
- Admins manage software, orders, usage and complaints

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables
- Chart.js

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/software_piracy_detection.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `piracy` and import `sql/piracy.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `inc/config.php`.
6. Start Apache and MySQL, then open `http://localhost/software_piracy_detection/`.

## Database tables

`admin`, `complain`, `software`, `software_order`, `software_usage`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `inc/` | Shared includes |
| `sql/` | Database file |
| `user/` | User pages |
