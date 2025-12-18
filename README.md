# 📊 Backend SGR (Sistema de Gestão de Recursos)

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)

Este é o núcleo do **Sistema de Gestão de Recursos**, uma API construída com Laravel para gerenciar o inventário, alocação e monitoramento de recursos.

---

## 🛠 Tecnologias & Stack

O projeto utiliza o que há de mais moderno no ecossistema PHP:

* **Linguagem:** PHP 8.2+
* **Framework:** Laravel 11.x
* **Banco de Dados:** PostgreSQL (Produção) / MySQL
* **Containerização:** Docker & Docker Compose
* **Gerenciador de Dependências:** Composer 2.0+

---

## 📋 Pré-requisitos

Antes de começar, verifique se você possui as seguintes ferramentas instaladas:

| Ferramenta | Versão Recomendada |
| :--- | :--- |
| **Docker** | 20.10+ |
| **PHP** | 8.2+ |
| **Composer** | 2.x |
| **PostgreSQL** | 14+ |

---

## 🚀 Como Executar o Projeto

Escolha a forma que melhor se adapta ao seu ambiente de desenvolvimento:

### 🐋 Opção 1: Via Docker (Recomendado)

O ambiente Docker já configura o servidor web, o PHP e o banco de dados automaticamente.

```bash
# Sobe os containers
docker-compose up -d --build

# Instala as dependências do PHP
docker-compose exec app composer install

# Configura o ambiente
docker-compose exec app cp .env.example .env
docker-compose exec app php artisan key:generate

# Executa as migrações e popula o banco
docker-compose exec app php artisan migrate --seed
```

### 💻 Opção 2: Instalação Local

Se preferir rodar sem containers, certifique-se de que seu serviço de banco de dados esteja ativo.

```bash
# 1. Instalar dependências
composer install

# 2. Configurar variáveis de ambiente
cp .env.example .env
php artisan key:generate

# 3. Preparar banco de dados
php artisan migrate --seed

# 4. Iniciar servidor
php artisan serve
```
Acesso: http://localhost:8000

## 📁 Estrutura do Projeto

```
backend-sgr/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   ├── Models/
│   └── Providers/
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
├── docker/
│   ├── nginx/
│   └── php/
├── public/
│   └── index.php
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
├── routes/
│   ├── web.php
│   ├── api.php
│   └── console.php
├── storage/
│   ├── app/
│   ├── framework/
│   └── logs/
├── tests/
│   ├── Feature/
│   └── Unit/
├── vendor/
├── .env.example
├── artisan
├── composer.json
├── docker-compose.yml
├── phpunit.xml
└── README.md
```
