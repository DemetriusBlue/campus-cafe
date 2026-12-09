# Campus Cafe – LAMP Ordering System

A staff-facing web app for running a campus cafe: menu, customers, orders, payments, and sales reports. Built with PHP and MariaDB on a self-hosted Debian LAMP server, with security handled from the start (prepared statements, hashed passwords, CSRF tokens, output escaping).

Originally built as a team project for CMPSC 395 at Saint Xavier University (Fall 2026).

![Dashboard](screenshots/dashboard-v2.jpg)

## Stack

- **Linux:** Debian VM (VirtualBox)
- **Apache:** web server
- **MariaDB:** six-table relational database
- **PHP:** app logic using PDO

## Features

- Staff login with hashed passwords and session-protected pages
- Menu management: add, edit, and delete items, and set prices and availability
- Customer management with email validation
- Orders: create an order, add items, update its status, record a payment (Cash, Card, or Meal Plan), cancel it
- Sales report showing paid revenue by day and best-selling items
- Database rules show up in the app: a customer with orders can't be deleted, an order can only be paid once, and paid or cancelled orders are locked

## Security

| Threat | How it's handled |
| --- | --- |
| SQL injection | Every query uses PDO prepared statements, with emulated prepares turned off |
| XSS | All user input is escaped with `htmlspecialchars` before it's displayed |
| Password theft | Staff passwords are stored as bcrypt hashes and checked with `password_verify()` |
| Session hijacking | Session ID is regenerated on login, and cookies are `HttpOnly` and `SameSite=Lax` |
| CSRF | Every form has a random token, checked with `hash_equals()` on every POST |
| Leaked credentials | DB credentials live in `config.php`, which is in `.gitignore` and never committed |
| Bad input | Server-side validation: required fields, trimmed input, email format, numeric non-negative prices, IDs cast to integers |

## Database

Six tables, using InnoDB so foreign keys are enforced:

| Table | Tracks |
| --- | --- |
| `staff` | Logins and password hashes |
| `customers` | Customer names and contact info |
| `menu_items` | Items, categories, prices, availability |
| `cafe_orders` | Orders, dates, status |
| `order_items` | Items in each order (links orders and menu items) |
| `payments` | One payment per order (enforced with `UNIQUE`) |

`order_items.unit_price` saves the price at the time of the order, so changing a menu price later doesn't change old orders.

![ER diagram](screenshots/CMPSC-395_Project_Mermaid_ER_Diagram.png)

## Screenshots

| Orders | Order details |
| --- | --- |
| ![Orders](screenshots/orders.png) | ![Order detail](screenshots/order-detail.png) |
| **Menu** | **Customers** |
| ![Menu](screenshots/menu.png) | ![Customers](screenshots/customers.png) |

## Running it

1. On a LAMP server, import `database/schema.sql` in phpMyAdmin. You can also import `database/sample_data.sql` for test data.
2. Copy the `app/` folder to the web root, for example `/var/www/html/campus-cafe/`.
3. In `app/`, copy `config.example.php` to `config.php` and enter your MariaDB username and password.
4. Open `http://<server-ip>/campus-cafe/` in a browser.

The sample data creates a test login (`admin` / `password`). Change or delete it before using the app anywhere real.

## Known limitations

- Order status, payment method, and payment status are only checked in PHP, not by the database
- It's a staff tool only; there's no customer-facing ordering page

## Team

Built with Jarvis Partee, Naseem Haleem, and Alberto Vega.
