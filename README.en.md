<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,55:4F5B93,100:777BB4&height=150&section=header&text=PHP%20Support%20System&fontSize=38&fontColor=ffffff&fontAlignY=40&desc=Didactic%20Project%20%E2%80%A2%20Vanilla%20PHP%20MVC%20%2B%20MySQL%20%2B%20PHPMailer&descSize=16&descAlignY=64" width="100%" alt="PHP Course Final Project Banner" />
</div>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/🇧🇷_Português-Ler_em_Português-1f2937?style=for-the-badge" alt="Ler em Português" /></a>
  <a href="./README.en.md"><img src="https://img.shields.io/badge/🇺🇸_English-Active-777BB4?style=for-the-badge" alt="English (Active)" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PDO-0F172A?style=flat-square&logo=php&logoColor=white" alt="PDO" />
  <img src="https://img.shields.io/badge/Composer-885630?style=flat-square&logo=composer&logoColor=white" alt="Composer" />
  <img src="https://img.shields.io/badge/Apache_.htaccess-D22128?style=flat-square&logo=apache&logoColor=white" alt="Apache" />
</p>

---

## 📌 About the Project

Didactic project built as a **PHP Course Final Project**: a **Custom Support Ticket System (Helpdesk)** written in **vanilla PHP (no framework)** following a hand-crafted **MVC** architecture.

Users can open support tickets, receive a **unique tracking token**, exchange messages with support agents, and receive e-mail notifications via **PHPMailer**, while admins manage and reply to open tickets through a dedicated panel.

---

## 📚 What I Learned

This project consolidated core **PHP back-end fundamentals** before moving to full frameworks:

- **Hand-crafted MVC Architecture:** separating concerns across routing (`Router.php`), controllers (`controllers/`), view rendering (`views/mainView.php` + `views/pages/`), and database access (`MySql.php`).
- **Clean URL Routing:** Apache `.htaccess` URL rewriting paired with a custom HTTP router (`Router::get` / `Router::post`) in `index.php`.
- **Autoloading & Namespaces:** automatic class loading with `spl_autoload_register` alongside **Composer** autoloading.
- **Secure Database Access with PDO:** Singleton connection in `MySql::conectar()` using **Prepared Statements** (`prepare` / `execute`) to prevent SQL Injection.
- **Token-based Ticket Flow:** authenticating ticket threads via unique URL tokens (`?token=...`) and storing customer/admin replies (`interacao_chamado`).
- **Transactional Emails:** dependency management with **Composer** and e-mail delivery via **PHPMailer**.

---

## ✨ Routes & Features

| Route | Controller | Description |
| :--- | :--- | :--- |
| `/` | `homeController` | Landing page to submit a new support ticket |
| `/chamado?token={token}` | `chamadoController` | Validates the ticket token and displays the conversation thread |
| `/admin` | `adminController` | Admin dashboard to view and reply to open tickets |

---

## 🗄️ Database Schema (`suporte_personalizado.sql`)

- **`chamados`**: `id`, `pergunta`, `email`, `token`
- **`interacao_chamado`**: `id`, `id_chamado` (token), `mensagem`, `admin`, `status`

---

## 📂 Project Structure

```text
Projeto-Final-Curso-PHP/
├── index.php                       # Front controller, DB constants & route registration
├── Router.php                      # Custom HTTP router (GET / POST)
├── MySql.php                       # Singleton PDO MySQL connection
├── .htaccess                       # Clean URL rewriting to index.php
├── suporte_personalizado.sql       # MySQL schema & sample seed dump
├── composer.json                   # PHPMailer dependency
├── controllers/
│   ├── homeController.php          # Ticket creation flow
│   ├── chamadoController.php       # Token validation & ticket lookup
│   └── adminController.php         # Admin panel flow
└── views/
    ├── mainView.php                # View renderer
    └── pages/
        ├── home.php                # Home view
        ├── chamado.php             # Ticket thread view
        └── admin.php               # Admin view
```

---

## 🚀 Getting Started

### Prerequisites
- **PHP** (7.4+ / 8.x) with `pdo_mysql` enabled
- **Apache** (XAMPP, WAMP, or Laragon) with `mod_rewrite` enabled
- **MySQL / MariaDB**

### Run Locally

```bash
# 1. Clone into your local web server root (e.g., htdocs/)
git clone https://github.com/Lucas-Baumann/Projeto-Final-Curso-PHP.git sistema_suporte
```

2. Create the **`suporte_personalizado`** database in MySQL and import [`suporte_personalizado.sql`](./suporte_personalizado.sql).
3. Update `HOST`, `DATABASE`, `USER`, `PASSWORD`, and `BASE` in `index.php` for your local setup.
4. Open `http://localhost/sistema_suporte/` in your browser (or `/admin` for the admin panel).

---

## 👨‍💻 Author

Built by **[Lucas Baumann](https://github.com/Lucas-Baumann)** · [LinkedIn](https://www.linkedin.com/in/lucas-baumann1/)
