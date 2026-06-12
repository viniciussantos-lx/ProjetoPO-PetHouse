# 🐾 Pet House — Sistema de Gestão Veterinária

Sistema completo de gestão para clínicas veterinárias, desenvolvido como **Projeto Integrador** da disciplina de **Programação Orientada a Objetos** — 4º semestre de Análise e Desenvolvimento de Sistemas.

O sistema permite o controle de tutores, animais, consultas, atendimentos, serviços e pagamentos, com autenticação por perfil de usuário e relatórios gerenciais.

---

## 👥 Integrantes do Grupo

- **Ailton Dantas**
- **João Pedro**
- **Maria Eduarda**
- **Vinícius Leandro**

---

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologia |
|--------|------------|
| **Backend** | Java 17 · Spring Boot · Spring Data JPA |
| **Frontend** | React · Vite · TailwindCSS |
| **Banco de Dados** | MySQL 8.0 |
| **Containerização** | Docker · Docker Compose |

---

## 🔑 Usuários de Acesso (para avaliação)

A senha de todos os usuários é **`123456`**.

| Email | Senha | Perfil | Acesso |
|-------|-------|--------|--------|
| `admin@pethouse.com` | `123456` | **Administrador** | Acesso total ao sistema |
| `roberto@pethouse.com` | `123456` | **Recepcionista** | Cadastros, sem exclusões críticas |
| `carlos@pethouse.com` | `123456` | **Veterinário** | Consultas, atendimentos e animais |
| `fernanda@pethouse.com` | `123456` | **Veterinário** | Consultas, atendimentos e animais |

> 🔐 **Credencial do banco de dados (MySQL):**
> Usuário: `root` · Senha: `root`
> Caso o MySQL da máquina use outra senha, basta ajustar em
> `backend/src/main/resources/application.properties` (linha `spring.datasource.password`)
> ou definir a variável de ambiente `MYSQLPASSWORD`.

---

## 🚀 Como Executar

Existem **duas formas** de rodar o projeto. Escolha a que for mais conveniente.

### ▶️ Opção 1 — Com Docker (mais simples)

**Pré-requisito:** apenas o [Docker Desktop](https://www.docker.com/products/docker-desktop) instalado e aberto.

Na pasta raiz do projeto, execute um único comando:

```bash
docker-compose up --build
```

Aguarde a inicialização (na primeira vez leva alguns minutos). Depois acesse:

- **Sistema:** http://localhost
- **API:** http://localhost:8080

O banco de dados é criado e populado automaticamente. Para parar: `docker-compose down`

---

### 💻 Opção 2 — Manualmente (sem Docker)

**Pré-requisitos:** Java 17+, Maven, Node.js 18+ e MySQL instalados.

#### 1. Criar o banco de dados
Abra o MySQL e execute o script abaixo (use barras normais `/` no caminho):

```sql
source backend/src/main/resources/banco.sql
```

#### 2. Iniciar o Backend
```bash
cd backend
mvn spring-boot:run
```
A API ficará disponível em **http://localhost:8080**

#### 3. Iniciar o Frontend
Em **outro terminal**:
```bash
cd frontend
npm install
npm run dev
```
O sistema abrirá em **http://localhost:5173**

---

## 🧩 Conceitos de POO Aplicados

| Conceito | Onde está no projeto |
|----------|----------------------|
| **Herança** | `Usuario` (abstrata) → `Administrador`, `Recepcionista`, `Veterinario` |
| **Polimorfismo** | Método `getCargo()` resolvido em tempo de execução |
| **Override** | `@Override` de `getCargo()` e `exibirInformacoes()` nas subclasses |
| **Encapsulamento** | Atributos `private` com getters/setters; regras encapsuladas no `model` |
| **Construtores** | Construtor padrão (JPA) e construtor completo em todas as classes |
| **Abstração** | Classe `Usuario` abstrata; interfaces de `Repository` |

---

## 🗂️ Estrutura do Projeto

```
Pet House/
├── docker-compose.yml          # Orquestração dos containers
├── README.md
│
├── backend/                    # API REST — Java + Spring Boot
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/pethouse/clinica/
│       │   ├── model/          # Entidades (10 classes de domínio)
│       │   ├── repository/     # Acesso ao banco (Spring Data JPA)
│       │   ├── service/        # Regras de negócio
│       │   ├── controller/     # Endpoints REST
│       │   └── config/         # Configuração de CORS
│       └── resources/
│           ├── application.properties
│           └── banco.sql       # Script de criação do banco
│
└── frontend/                   # Interface — React + Vite
    ├── Dockerfile
    ├── nginx.conf
    └── src/
        ├── pages/              # Telas do sistema
        ├── components/         # Componentes reutilizáveis
        ├── context/            # Estado global e permissões
        └── services/           # Comunicação com a API
```

---

## 📋 Funcionalidades

- ✅ Autenticação com **3 perfis** de usuário (Administrador, Recepcionista, Veterinário)
- ✅ Sistema de **permissões** por cargo
- ✅ CRUD completo de Tutores, Animais, Funcionários e Serviços
- ✅ Agendamento de Consultas com controle de status
- ✅ Registro de Atendimentos com cálculo automático de valores
- ✅ Controle de Pagamentos
- ✅ **Dashboard** com gráficos e indicadores
- ✅ **Relatórios** gerenciais
- ✅ Interface responsiva (desktop e mobile)

---

## 🗄️ Banco de Dados

O sistema utiliza **MySQL** com 8 tabelas relacionadas:

`usuarios` · `tutores` · `animais` · `servicos` · `consultas` · `atendimentos` · `atendimento_servicos` · `pagamentos`

A herança das classes de usuário é mapeada com a estratégia **`SINGLE_TABLE`**, usando a coluna `cargo` como discriminador.

---

*Projeto desenvolvido para fins acadêmicos — Programação Orientada a Objetos.*
