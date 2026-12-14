# YukMam

YukMam is a Laravel 11 web application prototype for a healthy meal catering platform with an Indonesian-language interface. Inside the application, the navigation bar, banners, and footer display the brand name `YukMam!`, while the HTML `<title>` tags use `FitMeal Catering`.

## Overview

The codebase implements session-based user authentication, an AJAX add-to-cart flow backed by Eloquent models, a shopping cart view, and a healthy-meal photo upload workflow that awards user points. Homepage listings, customer reviews, and the user profile page are currently static Blade templates without backend persistence.

## Features

### Implemented backend flows

- User registration (`GET /register`, `POST /register/action`) creates a new `User` record with a hashed password and flashes a confirmation message.
- User login and logout (`GET /`, `GET /login`, `POST /actionlogin`, `GET /actionlogout`) validate login credentials against the `users` table using `Auth::attempt` and redirect authenticated users to `/index`.
- Adding items to the cart (`POST /add-to-cart`) accepts `id_menu` and `kuantitas` from the catering page via `fetch`, checks that `id_menu` exists in the `menu` table, inserts or updates the user's row in `carts`, and recalculates `total_harga`.
- Viewing the shopping cart (`GET /cart`) loads the authenticated user's `carts` rows with their related `menu` items and renders a table with unit prices (in `Rp`), quantities, line totals, and the grand total.
- Uploading healthy meal photos (`POST /upload-photo`) validates uploaded images (`jpeg`, `png`, `jpg`, `gif`, up to 2 MB), saves them to the `public` filesystem disk under `photos/`, increments `users.point` by 1, and records the submission in `challenges`.

### Static prototype pages

- `GET /index` (protected by `auth` middleware) renders a hero banner, five hardcoded sample catering cards, and a link to the reward upload page.
- `GET /catering` displays two hardcoded cards (`Catering Ahja` with `data-product-id="1"` and `Catering Bintang` with `data-product-id="2"`) wired to `POST /add-to-cart`.
- `GET /review` displays four hardcoded testimonials with star ratings, with no submission form or database table behind it.
- `GET /profile` displays an HTML form for username, email, residence, age, weight, and height, with no form action, CSRF token, input `name` attributes, controller, or matching database columns.

## Technology stack

| Layer | Technology | Version / Notes |
| :--- | :--- | :--- |
| Language | PHP | `^8.2` (`composer.json`) |
| Backend framework | Laravel | `^11.0` (`composer.json`) |
| REPL | Laravel Tinker | `^2.9` (`composer.json`) |
| Views and client scripts | Laravel Blade, inline CSS, vanilla JavaScript (`fetch`) | Loads `Lexend` and `Poppins` from Google Fonts |
| Frontend build tooling | Vite, `laravel-vite-plugin`, Axios | Declared in `package.json` (`^5.0`, `^1.0`, `^1.6.4`), not loaded via `@vite` in custom views |
| Database | Eloquent ORM with migrations | Defaults to `sqlite` in `.env.example`; MySQL, MariaDB, PostgreSQL, and SQL Server drivers are configured in `config/database.php` |
| Dev and test tools | PHPUnit (`^11.0.1`), Laravel Pint, Laravel Sail, Faker, Mockery | Declared in `composer.json` under `require-dev` |

## Repository structure

```text
YukMam/
├── app/
│   ├── Http/Controllers/
│   │   ├── CartController.php        # Add-to-cart JSON endpoint and cart table view
│   │   ├── HomeController.php        # Renders index view
│   │   ├── LoginController.php       # Login form, authentication, logout
│   │   ├── RegisterController.php    # Registration form and user creation
│   │   └── RewardController.php      # Meal photo upload and point increment
│   └── Models/
│       ├── Cart.php                  # carts table model
│       ├── Challenge.php             # challenges table model
│       ├── Menu.php                  # menu table model (PK: id_menu)
│       └── User.php                  # users table model (includes point column)
├── database/
│   ├── migrations/
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 2024_05_21_193157_create_menu_table.php
│   │   ├── 2024_05_21_194810_create_cart_table.php
│   │   ├── 2024_05_22_012542_add_point_to_users_table.php
│   │   └── 2024_05_22_015925_create_challenges_table.php
│   └── seeders/
│       └── DatabaseSeeder.php        # Seeds sample User records only
├── public/
│   └── Assets/                       # Food_1.png, LOGO.png, Profile.svg, STAR.png
├── resources/
│   └── views/                        # Blade templates (index, catering, cart, reward, review, profile, login, register)
└── routes/
    └── web.php                       # Web route definitions
```

## Database schema

Aside from Laravel's default `password_reset_tokens`, `sessions`, `cache`, and `jobs` tables, four tables hold application data:

| Table | Columns | Relationships |
| :--- | :--- | :--- |
| `users` | `id`, `name`, `email` (unique), `email_verified_at`, `password`, `remember_token`, `timestamps`, `point` (integer, default `0`) | Referenced by `carts.id_user` and `challenges.id_user` |
| `menu` | `id_menu` (PK), `nama_makanan`, `harga` (`decimal(8, 2)`) | Referenced by `carts.id_menu` |
| `carts` | `id`, `id_user`, `id_menu`, `kuantitas`, `total_harga` (`decimal(8, 2)`) | `id_user` cascades on `users.id`; `id_menu` cascades on `menu.id_menu` |
| `challenges` | `id`, `id_user`, `foto_makanan` | `id_user` cascades on `users.id` |

## Installation and setup

### Prerequisites

- PHP 8.2 or higher with standard Laravel extensions (`pdo_sqlite` or `pdo_mysql`, `mbstring`, `openssl`, `fileinfo`)
- Composer
- SQLite (default in `.env.example`) or another database supported by Laravel
- Node.js and npm (optional; `package.json` includes Vite, though custom views do not use `@vite`)

### Local setup steps

1. Clone the repository and move into the project folder:

```bash
git clone <repository-url>
cd YukMam
```

2. Install PHP dependencies:

```bash
composer install
```

3. Create your environment file and generate an application key:

```bash
cp .env.example .env
php artisan key:generate
```

4. Prepare the database. With the default SQLite configuration (`DB_CONNECTION=sqlite` in `.env`), create the database file:

```bash
touch database/database.sqlite
```

If you use MySQL instead, update `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` in `.env` and create the database before running migrations.

5. Run database migrations:

```bash
php artisan migrate
```

6. Link public storage so uploaded challenge photos in `storage/app/public/photos/` are accessible under `public/storage`:

```bash
php artisan storage:link
```

7. Insert menu rows for `id_menu` 1 and 2. `DatabaseSeeder` only creates sample `User` records, while `resources/views/catering.blade.php` sends `id_menu` values `1` and `2` to `POST /add-to-cart` (`exists:menu,id_menu`). Without these rows, adding items to the cart fails validation. You can insert sample rows with Tinker (adjust the example prices as needed, staying within `decimal(8, 2)`):

```bash
php artisan tinker --execute="App\Models\Menu::create(['nama_makanan' => 'Catering Ahja', 'harga' => 25000]); App\Models\Menu::create(['nama_makanan' => 'Catering Bintang', 'harga' => 30000]);"
```

8. Start the local development server:

```bash
php artisan serve
```

## Usage

After starting the server, open `http://127.0.0.1:8000` in a browser.

| Method | Path | Middleware | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | none | Login page (redirects to `/index` if already logged in) |
| `GET` | `/login` | none | Renders login view directly |
| `POST` | `/actionlogin` | none | Authenticates user and redirects to `/index` |
| `GET` | `/register` | none | Registration form |
| `POST` | `/register/action` | none | Creates a new user account |
| `GET` | `/actionlogout` | `auth` | Logs out the current session and redirects to `/login` |
| `GET` | `/index` | `auth` | Main landing page after login |
| `GET` | `/catering` | none | Catering cards with AJAX "Add to Cart" buttons |
| `POST` | `/add-to-cart` | `auth` | Adds quantity `1` of a menu item to `carts` and returns JSON |
| `GET` | `/cart` | none | Displays the current user's cart table and total |
| `GET` | `/reward` | none | Shows user name, point counter (`X/10`), and meal photo upload form |
| `POST` | `/upload-photo` | none | Saves uploaded image, increments `users.point`, inserts `challenges` row |
| `GET` | `/review` | none | Static customer review mockup |
| `GET` | `/profile` | none | Static user profile form mockup |

Typical walkthrough:

1. Open `/register`, create an account, then sign in at `/` (or `/login`).
2. Visit `/catering` and click "Add to Cart" on a card. The page sends a JSON `POST` to `/add-to-cart` and shows a browser alert on success or failure.
3. Open `/cart` ("Keranjang Belanja") to see line items and the summed total.
4. Open `/reward`, choose an image (`jpeg`, `png`, `jpg`, or `gif`, max 2 MB), and submit to store the photo and increment your point balance by 1.

## Outputs and stored data

Running the application produces:

- Database entries in `users` (including `point`), `carts` (item quantities and calculated totals), and `challenges` (user ID and stored photo path).
- Uploaded meal images written to `storage/app/public/photos/` with Laravel-generated filenames.
- JSON responses from `POST /add-to-cart` containing `success`, `message`, and the created or updated `cart` object.

This repository does not contain datasets, notebooks, evaluation metrics, or pre-generated screenshots.

## Limitations

- `GET /reward`, `POST /upload-photo`, and `GET /cart` lack `auth` middleware. Visiting `/reward` or submitting `/upload-photo` while logged out throws an error because both read properties on `Auth::user()`.
- `RegisterController::actionregister` runs no validation (no unique email check, password length check, or `confirm_password` match) and passes `'active' => 1`, which is neither a column in `users` nor listed in `User::$fillable`.
- `routes/web.php` defines `GET /register` twice, and logout uses `GET /actionlogout` instead of `POST` (leaving logout open to CSRF).
- Users cannot edit quantities, remove cart items, check out, or redeem reward points for coupons. Reward points increment without a cap or moderation.
- `/profile` and `/review` have no backend logic. The profile navbar links to non-existent routes (`/menu`, `/about`, `/contact`), `cart.blade.php` has no navigation bar, and the "Lihat Lebih Banyak!" button on `/index` and "Unggah Sekarang" button on `/catering` have no handlers.
- Blade views link to a missing `public/css/index.css` stylesheet, render `<i class="fa fa-power-off"></i>` without importing Font Awesome, load catering photos from the deprecated `source.unsplash.com` service, and reference lowercase `Assets/food_1.png` and `Assets/profile.svg` while the actual files in `public/Assets/` are capitalized (`Food_1.png`, `Profile.svg`), causing 404 errors on case-sensitive Linux servers.
- `2024_05_21_194810_create_cart_table.php` creates `carts` in `up()` but drops `cart` (singular) in `down()`, and `2024_05_22_012542_add_point_to_users_table.php` has an empty `down()` method.
- `Cart::user()` and `Challenge::user()` call `belongsTo(User::class)` without specifying `'id_user'`, so accessing `$cart->user` or `$challenge->user` queries the default `user_id` column and fails to resolve the relation.
- `menu.harga` and `carts.total_harga` use `decimal(8, 2)`, which caps prices and totals at `999,999.99` and can overflow for Rupiah orders.
- `resources/views/reward.blade.php` places its session flash `<div>` outside `<body>` and is truncated before its closing tags, and three views (`index`, `catering`, `profile`) contain the CSS typo `justifyx-content`.
- Only Laravel's two default example tests exist in `tests/`, with no tests covering authentication, cart behavior, or reward uploads.

## Future improvements

- Add `auth` middleware to `/reward`, `/upload-photo`, `/cart`, `/catering`, and `/profile`, switch logout to `POST`, and remove duplicate route declarations.
- Add request validation to `RegisterController` (unique email, confirmed password, minimum length) and remove unused fields.
- Create a `MenuSeeder` and load catering cards dynamically from the `menu` table instead of hardcoding HTML cards.
- Add cart quantity updates, item deletion, and an order checkout workflow, along with coupon redemption logic for the 10-point reward target.
- Fix the `carts` and `users.point` migration `down()` methods, specify `'id_user'` in `Cart::user()` and `Challenge::user()`, and widen currency columns for Rupiah totals.
- Fix asset filename casing, replace deprecated Unsplash links, repair the truncated markup in `reward.blade.php`, extract shared navbar/footer Blade layouts, and add PHPUnit feature tests for auth, cart, and reward endpoints.
