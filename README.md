# DespHub — Backend

API REST do **DespHub**, uma plataforma SaaS multi-tenant para **despachantes e oficinas**
gerenciarem clientes, veículos, serviços, orçamentos, ordens de serviço e finanças, com
integrações para consulta de veículos no DETRAN (via RPA), importação de dados de NF-e e
geração de documentos (procurações, declarações) a partir de modelos.

Cada **escritório** é um tenant isolado: usuários, permissões e dados de negócio pertencem ao
escritório e nunca se misturam entre tenants.

---

## Funcionalidades

- **Multi-tenancy por escritório** — isolamento de dados por `office_id` aplicado automaticamente
  via filtro do Hibernate.
- **Autenticação e autorização** — login JWT (stateless), papéis (`DESPHUB_ADMIN`, `OFFICE_OWNER`,
  `EMPLOYEE`) e permissões granulares por módulo (ex.: `CLIENTS_READ`, `VEHICLES_WRITE`,
  `FINANCIAL_READ`, `VEHICLE_QUERY`, `TEMPLATES_WRITE`, `DOCUMENTS_WRITE`…).
- **Cadastros** — clientes, veículos, serviços, orçamentos, ordens de serviço e despesas.
- **Consulta veicular (DETRAN)** — intermediada por um microsserviço **RPA**; o backend nunca
  fala direto com o DETRAN. Sessão gov.br por escritório (courier de pareamento).
- **Importação de NF-e** — extrai dados do veículo de um DANFE (PDF) para pré-preencher o cadastro.
- **Modelos de documentos** — procurações/declarações **modulares** (blocos fixos + grupos de
  blocos opcionais), com geração por cliente, histórico e reimpressão em PDF; opcionalmente com
  **assistente de IA** para criar/estruturar modelos.
- **Troca de senha** — fluxo de redefinição por e-mail (Resend) disparado pelo dono do escritório.
- **Criptografia em repouso** — dados sensíveis (ex.: tokens de sessão gov.br) cifrados na aplicação.
- **Documentação da API** — OpenAPI/Swagger gerado automaticamente.

---

## Tecnologias

| Camada | Stack |
|---|---|
| Linguagem / runtime | **Java 21** |
| Framework | **Spring Boot 4.1** (Web MVC, Data JPA, Security, Validation) |
| Banco de dados | **PostgreSQL 17** |
| Migrations | **Flyway** (`ddl-auto=validate` — o schema é definido pelas migrations) |
| Mapeamento | **MapStruct** + **Lombok** |
| Autenticação | **JWT** (jjwt 0.12) |
| Documentação | **springdoc-openapi** (Swagger UI) |
| PDF | **Apache PDFBox** |
| IA (opcional) | **Anthropic Claude** (autoria de modelos de documento) |
| Build | **Maven** (via wrapper `./mvnw`) |

---

## Pré-requisitos

- **JDK 21**
- **PostgreSQL 17** em execução (ou use o `docker-compose` descrito abaixo)
- Maven **não** precisa estar instalado — use o wrapper `./mvnw` (`mvnw.cmd` no Windows)
- (Opcional) Microsserviço **RPA** rodando, para a consulta veicular do DETRAN

---

## Como rodar

### Opção A — Local (desenvolvimento)

1. **Suba um PostgreSQL** com um banco `desphub`. Via Docker, por exemplo:
   ```bash
   docker run --name desphub-postgres -e POSTGRES_DB=desphub \
     -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=desphub \
     -p 5432:5432 -d postgres:17
   ```

2. **Crie o arquivo `.env`** na raiz do projeto a partir do modelo:
   ```bash
   cp .env.example .env
   ```
   Depois edite o `.env` e preencha os segredos (veja a seção [Configuração](#configuração)).
   O `.env` é lido automaticamente pela aplicação e **não** é versionado.

3. **Rode a aplicação** (as migrations do Flyway são aplicadas no start):
   ```bash
   ./mvnw spring-boot:run
   ```

4. A API sobe em **http://localhost:8080**.

### Opção B — Docker Compose (sobe backend + banco)

A pasta `deploy/` contém um `docker-compose.yml` que builda a imagem (a partir do `Dockerfile`)
e sobe o Postgres junto.

```bash
cp deploy/.env.example deploy/.env   # preencha os segredos
docker compose -f deploy/docker-compose.yml up --build
```

> As variáveis do `deploy/.env` são injetadas como variáveis de ambiente no container e têm
> precedência sobre qualquer valor padrão.

### Comandos úteis

```bash
./mvnw clean compile     # compila
./mvnw test              # roda os testes
./mvnw clean package     # gera o JAR em target/
```

---

## Configuração

O `application.properties` guarda apenas config **estrutural** (comportamento do app) e importa os
valores de ambiente/segredos de um `.env` na raiz (`spring.config.import=optional:file:.env`).
Em produção, essas variáveis vêm do ambiente (ex.: `docker-compose`).

Principais chaves (veja `.env.example` para a lista completa):

| Chave | Descrição |
|---|---|
| `spring.datasource.url` / `username` / `password` | Conexão com o PostgreSQL |
| `desphub.jwt.secret` | Segredo de assinatura do JWT (gere com `openssl rand -hex 32`) |
| `desphub.jwt.expiration-minutes` | Validade do token de acesso |
| `desphub.crypto.secret` / `desphub.crypto.salt` | Chave/salt da criptografia em repouso |
| `desphub.cors.allowed-origins` | Origens permitidas (frontend/extensão) |
| `rpa.base-url` / `rpa.session-token-apikey` | Endereço e segredo do microsserviço RPA |
| `desphub.app.reset-url-base` | URL base do link de redefinição de senha |
| `resend.api-key` / `resend.from` | Envio de e-mail (Resend) |
| `desphub.ai.anthropic.api-key` / `.model` | IA de autoria de modelos (opcional; sem chave, as rotas de IA retornam 503) |

> **Segurança:** nunca versione segredos reais. O `.env` está no `.gitignore`; use o `.env.example`
> como modelo.

### Acesso inicial (admin)

Uma migration (`V4`) cria o administrador da plataforma:

- **E-mail:** `admin@desphub.com`
- **Senha:** `admin123` — **troque em produção.**

O admin cria os escritórios e seus donos; cada dono gerencia os próprios funcionários e permissões.

---

## Banco de dados

- O schema é gerenciado por **migrations Flyway** em `src/main/resources/db/migration`
  (`V1__init.sql`, `V2__auth_tenancy.sql`, …).
- `spring.jpa.hibernate.ddl-auto=validate`: o Hibernate **valida** que as entidades batem com o
  schema, mas **não** altera o banco — toda mudança de schema é uma nova migration.

---

## Documentação da API

Com a aplicação rodando:

- **Swagger UI:** http://localhost:8080/swagger-ui.html
- **OpenAPI (JSON):** http://localhost:8080/v3/api-docs

A maioria das rotas exige um **Bearer token** (obtido em `POST /api/auth/login`). No Swagger, use o
botão **Authorize** para informar o token.

---

## Estrutura do projeto

```
src/main/java/desphub/pds/backend/
├── controllers/     # endpoints REST (auth, clientes, veículos, consulta DETRAN, NF-e, templates, documentos…)
├── services/        # regras de negócio
├── repositories/    # Spring Data JPA
├── models/          # entidades JPA
├── dtos/            # objetos de entrada/saída da API
├── mappers/         # MapStruct
├── enums/           # papéis, permissões, categorias…
├── security/        # JWT, filtro de autenticação, tenancy (@Filter), usuário atual
├── integrations/    # clientes HTTP externos (RPA, e-mail, IA)
├── exceptions/      # tratamento de erros
└── config/          # CORS, segurança, etc.
src/main/resources/
├── db/migration/    # migrations Flyway
└── application.properties
deploy/              # docker-compose + .env.example para produção
```

### Documentação adicional

- [`TEMPLATES.md`](TEMPLATES.md) — contrato dos modelos de documento (blocos, variáveis, geração, IA).
- [`RPA_MULTITENANCY_HANDOFF.md`](RPA_MULTITENANCY_HANDOFF.md) — integração multi-tenant com o RPA/gov.br.
