<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,55:4F5B93,100:777BB4&height=150&section=header&text=Sistema%20de%20Suporte%20PHP&fontSize=38&fontColor=ffffff&fontAlignY=40&desc=Projeto%20Did%C3%A1tico%20%E2%80%A2%20MVC%20Manual%20%2B%20MySQL%20%2B%20PHPMailer&descSize=16&descAlignY=64" width="100%" alt="Projeto Final Curso PHP Banner" />
</div>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/🇧🇷_Português-Ativo-777BB4?style=for-the-badge" alt="Português (Ativo)" /></a>
  <a href="./README.en.md"><img src="https://img.shields.io/badge/🇺🇸_English-Read_in_English-1f2937?style=for-the-badge" alt="Read in English" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PDO-0F172A?style=flat-square&logo=php&logoColor=white" alt="PDO" />
  <img src="https://img.shields.io/badge/Composer-885630?style=flat-square&logo=composer&logoColor=white" alt="Composer" />
  <img src="https://img.shields.io/badge/Apache_.htaccess-D22128?style=flat-square&logo=apache&logoColor=white" alt="Apache" />
</p>

---

## 📌 Sobre o Projeto

Material didático desenvolvido como **Projeto Final de Curso de PHP**: um **Sistema de Suporte Personalizado (Helpdesk / Chamados)** construído em **PHP puro (sem framework)** seguindo o padrão **MVC manual**.

O sistema permite que usuários abram chamados de suporte, recebam um **token único** de acompanhamento, troquem mensagens com a equipe e tenham notificações enviadas por e-mail via **PHPMailer**, enquanto o administrador gerencia e responde os chamados em um painel dedicado.

---

## 📚 O que foi Aprendido

Este projeto foi fundamental para consolidar a base de **PHP Back-end** antes do uso de frameworks modernos:

- **Arquitetura MVC na prática (sem framework):** separação de responsabilidades entre roteamento (`Router.php`), controladores (`controllers/`), camada de visualização (`views/mainView.php` + `views/pages/`) e acesso a dados (`MySql.php`).
- **Roteamento amigável (URL Rewriting):** uso de `.htaccess` no Apache combinado com um roteador próprio (`Router::get` / `Router::post`) em `index.php`.
- **Autoloading & Namespaces:** carregamento automático de classes com `spl_autoload_register` e integração com o autoloader do **Composer**.
- **Banco de Dados seguro com PDO:** padrão Singleton em `MySql::conectar()` usando **Prepared Statements** (`prepare` / `execute`) para prevenir SQL Injection.
- **Fluxo de chamados por Token:** validação de acesso a cada chamado via token único (`?token=...`) e histórico de interações cliente/admin (`interacao_chamado`).
- **Envio de e-mails transacionais:** gerenciamento de dependências via **Composer** e integração com **PHPMailer**.

---

## ✨ Rotas & Funcionalidades

| Rota | Controller | Descrição |
| :--- | :--- | :--- |
| `/` | `homeController` | Página inicial para abertura de novos chamados de suporte |
| `/chamado?token={token}` | `chamadoController` | Valida o token do chamado e exibe o histórico de interações para resposta |
| `/admin` | `adminController` | Painel administrativo para visualização e resposta aos chamados abertos |

---

## 🗄️ Banco de Dados (`suporte_personalizado.sql`)

- **`chamados`**: `id`, `pergunta`, `email`, `token`
- **`interacao_chamado`**: `id`, `id_chamado` (token), `mensagem`, `admin`, `status`

---

## 📂 Estrutura do Projeto

```text
Projeto-Final-Curso-PHP/
├── index.php                       # Front controller, constantes de conexão e definição de rotas
├── Router.php                      # Roteador HTTP próprio (GET / POST)
├── MySql.php                       # Conexão Singleton PDO com MySQL
├── .htaccess                       # Reescrita de URLs amigáveis para index.php
├── suporte_personalizado.sql       # Dump do banco de dados MySQL com dados de exemplo
├── composer.json                   # Dependência PHPMailer
├── controllers/
│   ├── homeController.php          # Fluxo de abertura de chamado
│   ├── chamadoController.php       # Validação de token e leitura do chamado
│   └── adminController.php         # Painel administrativo
└── views/
    ├── mainView.php                # Renderizador de views
    └── pages/
        ├── home.php                # Tela inicial
        ├── chamado.php             # Tela de acompanhamento do chamado
        └── admin.php               # Tela do administrador
```

---

## 🚀 Como Rodar Localmente

### Pré-requisitos
- **PHP** (7.4+ / 8.x) com extensão `pdo_mysql`
- **Apache** (XAMPP, WAMP ou Laragon) com `mod_rewrite` habilitado
- **MySQL / MariaDB**

### Passo a passo

```bash
# 1. Clone o repositório dentro da pasta do seu servidor local (ex: htdocs/)
git clone https://github.com/Lucas-Baumann/Projeto-Final-Curso-PHP.git sistema_suporte
```

2. Crie o banco **`suporte_personalizado`** no MySQL e importe [`suporte_personalizado.sql`](./suporte_personalizado.sql).
3. Ajuste as constantes `HOST`, `DATABASE`, `USER`, `PASSWORD` e `BASE` em `index.php` conforme seu ambiente.
4. Acesse no navegador: `http://localhost/sistema_suporte/` (ou `/admin` para o painel administrativo).

---

## 👨‍💻 Autor

Desenvolvido por **[Lucas Baumann](https://github.com/Lucas-Baumann)** · [LinkedIn](https://www.linkedin.com/in/lucas-baumann1/)
