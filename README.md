# Arquitetura de Sistemas de Informação Integrada para a Gestão Operacional de Fotógrafos Autônomos

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Objetivos da Prova de Conceito](#objetivos-da-prova-de-conceito)
- [Funcionalidades implementadas](#funcionalidades-implementadas)
- [Stack Tecnológica](#stack-tecnológica)
- [Pré-requisitos](#pré-requisitos)
  - [Para rodar com Docker](#para-rodar-com-docker-recomendado)
  - [Para rodar localmente](#para-rodar-localmente-sem-docker-no-backendfrontend)
- [Configuração e Inicialização](#configuração-e-inicialização)
  - [Subir tudo com Docker Compose](#opção-1-subir-tudo-com-docker-compose-recomendado)
  - [Rodar localmente](#opção-2-rodar-localmente-modo-desenvolvimento)
- [Scripts Úteis](#scripts-úteis)
- [Estrutura do Repositório](#estrutura-do-repositório)

## Sobre o projeto

Este repositório contém a implementação de uma Prova de Conceito desenvolvida como parte do TCC em Sistemas de Informação.

A pesquisa foi conduzida com base na abordagem metodológica Design Science Research, que orienta a construção e a avaliação de artefatos destinados a responder a problemas identificados em determinado contexto

A partir de pesquisas bibliográficas, análise dos processos administrativos e financeiros relacionados à atividade do fotógrafo autônomo, levantamento de necessidades por meio de uma Persona e análise de soluções existentes no mercado, foi desenvolvido um Modelo de Referência de Gestão e Tecnologia (MRGT) voltado à organização desses processos.

## Objetivos da Prova de Conceito

A PoC foi desenvolvida para demonstrar a viabilidade técnica de materialização das diretrizes estabelecidas pelo MRGT.

Por meio de uma implementação funcional, buscou-se demonstrar como os domínios e relacionamentos definidos no MRGT puderam ser representados em uma solução tecnológica, permitindo observar a aplicação prática de seus requisitos.

## Funcionalidades implementadas

A implementação contempla os seguintes módulos:
- Autenticação: gerenciamento do acesso do usuário à aplicação.
- Clientes: cadastro, consulta, atualização e exclusão de informações dos clientes.

- Projetos: organização dos trabalhos fotográficos e acompanhamento de suas situações.

- Pacotes: cadastro e gerenciamento dos pacotes de serviços, com possibilidade de associação aos projetos.

- Financeiro: registro e organização de receitas e despesas vinculadas aos projetos.

- Dashboard: apresentação de informações consolidadas sobre as atividades administrativas e financeiras.

## Stack Tecnológica

- **Backend (`backend/`):** NestJS 11, TypeScript, TypeORM, PostgreSQL 16, Passport + JWT, Joi e `class-validator`.
- **Frontend (`frontend/`):** React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router DOM, React Hook Form + Zod e Axios.
- **Infraestrutura:** Docker, Docker Compose e Nginx (para servir o frontend em produção).

## Pré-requisitos

### Para rodar com Docker (recomendado)
- [Docker](https://docs.docker.com/get-docker/) e [Docker Compose](https://docs.docker.com/compose/)

### Para rodar localmente (sem Docker no backend/frontend)
- [Node.js](https://nodejs.org/) v22+ e npm
- [PostgreSQL](https://www.postgresql.org/) 16 (ou Docker apenas para subir o banco de dados)

## Configuração e Inicialização

### Opção 1: Subir tudo com Docker Compose (Recomendado)

Esta opção inicializa automaticamente o banco de dados PostgreSQL, o backend (NestJS) e o frontend (Nginx).

1. **Crie o arquivo `.env` na raiz do projeto** a partir do modelo:
   ```bash
   cp .env.example .env
   ```

2. **Revise as variáveis de ambiente no `.env`** (opcional para desenvolvimento local, recomendado alterar `JWT_SECRET` e senhas em produção):
   ```env
   # Banco de dados PostgreSQL
   POSTGRES_USER=postgres
   POSTGRES_PASSWORD=postgres
   POSTGRES_DB=tcc
   POSTGRES_PORT=5432

   # Backend (NestJS)
   BACKEND_PORT=3000
   DB_SYNC=1
   JWT_SECRET=change-me-in-production
   JWT_EXPIRES_IN=3600
   CORS_ORIGIN=http://localhost:5173

   # Frontend
   FRONTEND_PORT=5173
   VITE_API_URL=http://localhost:3000
   ```
   > **Observações:**
   > - `DB_SYNC` aceita `1` ou `2` (habilita sincronização automática das entidades do TypeORM; recomendado apenas em desenvolvimento).
   > - `JWT_EXPIRES_IN` deve ser informado em segundos (ex.: `3600` = 1 hora).
   > - `VITE_API_URL` é injetado durante o build da imagem do frontend. Se alterar essa URL depois, reconstrua o container do frontend.

3. **Construa e inicie os containers:**
   ```bash
   docker compose up --build -d
   ```

4. **Acesse a aplicação:**
   - **Frontend:** http://localhost:5173
   - **Backend (API):** http://localhost:3000
   - **PostgreSQL:** `127.0.0.1:5432`

5. **Comandos úteis do Docker Compose:**
   ```bash
   # Acompanhar logs
   docker compose logs -f

   # Parar os serviços
   docker compose down

   # Parar os serviços e remover o volume do banco de dados
   docker compose down -v
   ```

---

### Opção 2: Rodar localmente (Modo Desenvolvimento)

Ideal caso queira executar o backend e o frontend com hot-reload diretamente na sua máquina.

#### 1. Banco de dados (PostgreSQL)

Você pode usar um PostgreSQL local ou subir apenas o serviço do banco via Docker:

- **Usando o `docker-compose.yml` da raiz** (expõe na porta `5432`):
  ```bash
  cp .env.example .env
  docker compose up -d postgres
  ```
- **Ou usando o `backend/docker-compose.yml`** (expõe na porta `8080`):
  ```bash
  cd backend
  docker compose up -d
  ```

#### 2. Backend (`backend/`)

1. Acesse a pasta e instale as dependências:
   ```bash
   cd backend
   npm install
   ```

2. Configure o arquivo `backend/.env` de acordo com o banco que você iniciou:
   ```env
   DB_HOST=localhost
   DB_PORT=5432
   DB_USER=postgres
   DB_PASSWORD=postgres
   DB_DATABASE=tcc
   DB_SYNC=1

   JWT_SECRET=seu-segredo-jwt-aqui
   JWT_EXPIRES_IN=3600
   CORS_ORIGIN=http://localhost:5173
   ```
   > **Atenção:** Se você subiu o banco pelo `backend/docker-compose.yml`, use `DB_PORT=8080`. Se subiu pelo `docker-compose.yml` da raiz ou PostgreSQL padrão, use `DB_PORT=5432`.

3. Inicie a API em modo desenvolvimento:
   ```bash
   npm run start:dev
   ```
   A API estará disponível em `http://localhost:3000`.

#### 3. Frontend (`frontend/`)

1. Em outro terminal, acesse a pasta e instale as dependências:
   ```bash
   cd frontend
   npm install
   ```

2. *(Opcional)* Crie o arquivo `frontend/.env` caso a API não esteja no endereço padrão (`http://localhost:3000`):
   ```env
   VITE_API_URL=http://localhost:3000
   ```

3. Inicie o servidor de desenvolvimento do Vite:
   ```bash
   npm run dev
   ```
   Acesse o endereço exibido no terminal (por padrão, `http://localhost:5173`).

---

## Scripts Úteis

### Backend (`backend/`)
- `npm run start:dev` — Inicia a API em modo watch
- `npm run build` — Compila o projeto TypeScript para `dist/`
- `npm run start:prod` — Executa a versão compilada (`node dist/main`)
- `npm run test` — Executa os testes unitários (Jest)
- `npm run test:e2e` — Executa os testes end-to-end
- `npm run test:cov` — Gera relatório de cobertura de testes
- `npm run lint` — Executa ESLint com correção automática

### Frontend (`frontend/`)
- `npm run dev` — Inicia o servidor de desenvolvimento (Vite)
- `npm run build` — Verifica tipos (`tsc -b`) e gera build de produção
- `npm run preview` — Pré-visualiza o build de produção localmente
- `npm run lint` — Executa ESLint

## Estrutura do Repositório

```text
.
├── backend/            # API REST em NestJS + TypeORM
│   ├── docs/           # Arquivos .http de exemplo para testar os endpoints
│   ├── src/            # Módulos (auth, user, clients, package, project, financial, dashboard)
│   └── test/           # Testes E2E
├── frontend/           # SPA em React + TypeScript + Vite
│   └── src/            # Páginas, componentes, contexto de autenticação e chamadas de API
├── .env.example        # Modelo de variáveis de ambiente para a raiz
├── docker-compose.yml  # Orquestração completa (Postgres + Backend + Frontend)
└── DESIGN.md           # Diretrizes visuais e design tokens da interface
```