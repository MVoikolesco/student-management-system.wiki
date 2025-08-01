# Documentação da Arquitetura - Sistema de Gerenciamento de Estudantes

## Visão Geral

O Sistema de Gerenciamento de Estudantes é uma aplicação web moderna que utiliza uma arquitetura distribuída baseada em microsserviços, com frontend e backend separados. A aplicação é containerizada usando Docker, facilitando o desenvolvimento e implantação.

## Arquitetura Técnica

### Frontend (Vue.js)

O frontend é construído utilizando tecnologias modernas do ecossistema Vue.js:

- **Framework Principal**: Vue.js 3 com Composition API
- **Gerenciamento de Estado**: Pinia
- **Roteamento**: Vue Router
- **UI Framework**: Vuetify 3
- **Build Tool**: Vite
- **Linguagem**: TypeScript
- **HTTP Client**: Axios

#### Estrutura de Diretórios Frontend

```
frontend/
├── src/
│   ├── components/      # Componentes reutilizáveis
│   ├── composables/     # Composables Vue para lógica reutilizável
│   ├── layouts/         # Layouts da aplicação
│   ├── router/          # Configuração de rotas
│   ├── services/        # Serviços de API
│   ├── stores/          # Stores Pinia
│   ├── types/           # Definições de tipos TypeScript
│   ├── utils/           # Utilitários (máscaras, validadores)
│   └── views/           # Componentes de página
```

### Backend (Node.js)

O backend é construído com Node.js e Express, utilizando uma arquitetura em camadas:

- **Runtime**: Node.js
- **Framework**: Express.js
- **ORM**: Prisma
- **Banco de Dados**: PostgreSQL
- **Autenticação**: JWT (JSON Web Tokens)
- **Linguagem**: TypeScript
- **Testes**: Jest

#### Estrutura de Diretórios Backend

```
backend/
├── prisma/
│   ├── migrations/     # Migrações do banco de dados
│   └── schema.prisma  # Schema do Prisma
├── src/
│   ├── config/        # Configurações
│   ├── controllers/   # Controladores
│   ├── errors/        # Tratamento de erros
│   ├── middlewares/   # Middlewares Express
│   ├── routes/        # Rotas da API
│   ├── services/      # Camada de serviços
│   └── utils/         # Utilitários
```

## Banco de Dados

### Modelo de Dados

O sistema utiliza PostgreSQL como banco de dados relacional, com as seguintes entidades principais:

#### Student
- `id`: Int (Primary Key, Auto-increment)
- `ra`: String (Unique, Nullable)
- `name`: String
- `email`: String (Unique)
- `cpf`: String (Unique)
- `birthDate`: DateTime
- `createdAt`: DateTime
- `updatedAt`: DateTime

#### User
- `id`: Int (Primary Key, Auto-increment)
- `email`: String (Unique)
- `password`: String (Hashed)
- `name`: String
- `createdAt`: DateTime

## Containerização

A aplicação é containerizada usando Docker e orquestrada com Docker Compose:

- **Frontend Container**: Nginx para servir a aplicação Vue.js
- **Backend Container**: Node.js runtime
- **Database Container**: PostgreSQL

## Segurança

- Autenticação baseada em JWT
- Senhas hash com bcrypt
- Middleware de autenticação para rotas protegidas
- CORS configurado para segurança
- Validação de dados de entrada
- Tratamento de erros centralizado

## Funcionalidades Principais

1. **Gestão de Estudantes**
   - Cadastro de novos estudantes
   - Listagem de estudantes
   - Atualização de dados
   - Remoção de estudantes
   - Geração automática de RA

2. **Autenticação e Autorização**
   - Login de usuários
   - Registro de novos usuários
   - Proteção de rotas
   - Gerenciamento de sessão

## Fluxo de Dados

1. O cliente (frontend) faz requisições HTTP para o backend
2. O backend valida a autenticação através do middleware
3. Os controllers recebem as requisições e delegam para os services
4. Os services executam a lógica de negócio e interagem com o banco através do Prisma
5. Os dados são retornados através da API em formato JSON

## Desenvolvimento

### Requisitos

- Node.js 18+
- Docker e Docker Compose
- PostgreSQL (ou via Docker)

### Scripts Principais

Frontend:
```bash
npm run dev      # Desenvolvimento
npm run build    # Build de produção
npm run lint     # Lint do código
```

Backend:
```bash
npm run dev      # Desenvolvimento
npm run build    # Build de produção
npm run test     # Executa testes
```

## Considerações de Escalabilidade

- Arquitetura modular permitindo crescimento
- Containerização facilitando deploy e escalabilidade
- ORM com pool de conexões para gerenciamento eficiente do banco
- Frontend otimizado com code-splitting
- Testes automatizados para garantir qualidade