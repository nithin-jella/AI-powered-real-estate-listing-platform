# 🏠 Real Estate Management System

A full-featured real estate web application built with **PHP** and **MySQL**, where sellers can list properties, buyers can browse, favorite, and book appointments or make offers, and admins manage the whole platform from a dedicated dashboard. It also includes **Stripe** payments, **Gmail SMTP** email/OTP verification, and an **AI chatbot** (Python + Flask + Google Gemini) that answers natural-language questions about property listings.

## ✨ Features

- **Property listings** — create, edit, delete, and browse properties for sale or rent, with images, location, price, and amenities (pool, dog-friendly, nearest school, transit access, etc.)
- **User accounts** — registration, login, email OTP verification, and password reset via email
- **Buyer tools** — favorites, appointment scheduling, offers, and rental interest requests
- **Payments** — Stripe checkout for both property purchases and rentals
- **Admin dashboard** — manage users, agents, properties, offers, appointments, rentals, and support tickets, plus reporting
- **AI chatbot** — ask questions about listings in plain English; a Flask + Gemini service translates them into SQL and returns answers
- **Contact & support** — contact form and ticket-raising system

## 🛠️ Tech Stack

| Layer      | Technology                                   |
|------------|-----------------------------------------------|
| Backend    | PHP (mysqli), Python (Flask)                  |
| Database   | MySQL                                         |
| Payments   | Stripe API (`stripe/stripe-php`)              |
| Email      | PHPMailer via Gmail SMTP                      |
| AI Chatbot | Google Gemini (`google-generativeai`)         |
| Frontend   | HTML, CSS, JavaScript, Bootstrap, Font Awesome|

## 📁 Project Structure

```
├── admin/                  # Admin dashboard (users, properties, offers, reports...)
├── include/                # Shared header/footer + PHPMailer library
├── css/ js/ images/ fonts/ webfonts/   # Front-end assets
├── vendor/                 # Composer dependencies (not committed — see setup)
├── DATABASE FILE/          # SQL dump to import into MySQL
├── config.php              # Database connection
├── secrets.example.php     # Template for API keys / SMTP credentials (copy to secrets.php)
├── chatbot_server.py       # Flask + Gemini AI chatbot backend
├── requirements.txt        # Python dependencies for the chatbot server
├── composer.json            # PHP dependencies (Stripe SDK)
└── *.php                   # Public-facing pages (index, login, property, appointment, etc.)
```

## 🚀 Getting Started

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (or any PHP 7.4+ / MySQL stack) with Apache + MySQL
- [Composer](https://getcomposer.org/)
- Python 3.9+ (only needed for the AI chatbot server)
- A Stripe account, a Gmail account with an [App Password](https://myaccount.google.com/apppasswords), and a [Google Gemini API key](https://aistudio.google.com/app/apikey)

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd <repo-folder>
```
On XAMPP, place (or symlink) the folder inside `htdocs/`, e.g. `C:/xampp/htdocs/real-estate/`.

### 2. Install PHP dependencies
```bash
composer install
```
This creates the `vendor/` folder (used for the Stripe SDK) — it's git-ignored, so this step is required after cloning.

### 3. Set up the database
1. Start Apache and MySQL in XAMPP.
2. Open `http://localhost/phpmyadmin` and create a new database named **`realestatephp`**.
3. Go to **Import** and select the `.sql` file inside `DATABASE FILE/`.

### 4. Configure secrets
Copy the example file and fill in your own credentials — **never commit the real `secrets.php`**:
```bash
cp secrets.example.php secrets.php
```
Edit `secrets.php`:
```php
define('STRIPE_SECRET_KEY', 'sk_test_...');   // Stripe secret key
define('GEMINI_API_KEY', '...');              // only needed for the chatbot
define('MAIL_USERNAME', 'you@gmail.com');     // Gmail address used to send OTP/reset emails
define('MAIL_APP_PASSWORD', '...');           // Gmail App Password (not your login password)
```
If your MySQL setup uses a non-default host/user/password, update `config.php` and `admin/config.php` accordingly.

### 5. Run the site
Visit:
```
http://localhost/<project-folder-name>/
```
Register a new account, or set up an admin user directly in the `user` table of the database (role: `Admin`).

### 6. (Optional) Run the AI chatbot server
```bash
pip install -r requirements.txt
cp .env.example .env   # fill in DB + GEMINI_API_KEY values
python chatbot_server.py
```

## 🔐 Security Notes

- All API keys and email credentials live in `secrets.php` / `.env`, which are **git-ignored**. Only `secrets.example.php` / `.env.example` (with placeholder values) are committed.
- If you're setting this up from a copy of this project that previously had real keys hardcoded in the source, **rotate/revoke those keys** (Stripe, Gemini, Gmail App Password) before going further — treat any key that was ever committed or shared as compromised.
- `config.php` uses a local MySQL root user with no password, which is standard for local XAMPP development only. Use a dedicated, least-privileged DB user with a real password in any shared or production environment.

## 📄 License

This project is provided for educational purposes. Add a license of your choice (e.g., MIT) if you plan to open-source it.
