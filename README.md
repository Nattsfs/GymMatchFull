# GymMatch

GymMatch e um projeto academico de TCC para ADS com foco em uma plataforma estilo "Tinder de academia". A proposta e conectar alunos da mesma academia ou unidade para amizade, parceria de treino, objetivos em comum e possiveis interesses romanticos.

## Objetivo do projeto

Construir um MVP funcional, simples de explicar em banca e organizado para evoluir em fases. O sistema tera app mobile para alunos, painel administrativo web, backend/API e documentacao de apoio para modelagem, fluxos e arquitetura.

## Stack base atual

O repositorio esta configurado com uma base simples para evolucao do MVP:

- Monorepo com `pnpm` workspaces.
- Base compartilhada com TypeScript em modo `strict`.
- ESLint na raiz, com suporte a JavaScript e TypeScript.
- Prettier para formatacao consistente.
- Vitest como runner inicial de testes.
- Estrutura centralizada de variaveis de ambiente para o backend.
- Backend HTTP inicial com Fastify.
- Prisma configurado como ORM para PostgreSQL.
- Modelo inicial `User` com roles, status e soft delete.
- Modelos iniciais `Gym` e `GymUnit` para academias e unidades.
- Endpoint inicial `POST /auth/register` para cadastro publico de aluno.
- Login inicial com JWT access token e rota protegida `GET /auth/me`.

O backend ja esta inicializado. O painel administrativo web agora usa Next.js com TypeScript e App Router dentro de `admin/`. O app mobile ainda nao foi inicializado.

## Estrutura atual

```txt
/
├── admin/
├── backend/
├── docs/
│   ├── architecture/
│   ├── database/
│   ├── flows/
│   ├── requirements/
│   └── tcc/
├── mobile/
├── .env.example
├── .gitignore
├── .prettierignore
├── .prettierrc
├── AGENTS.md
├── eslint.config.js
├── package.json
├── pnpm-workspace.yaml
├── README.md
├── tsconfig.base.json
└── tsconfig.json
```

## Workspaces

Os workspaces preparados no `pnpm-workspace.yaml` sao:

- `backend`
- `mobile`
- `admin`
- `packages/*`

A pasta `mobile/` ainda possui apenas `package.json` minimo para preparar a evolucao futura. O `admin/` agora possui a base do painel web com rota de login visual, shell administrativo inicial, client HTTP para futuras integracoes e pagina interna placeholder em `/dashboard`. O `backend/` possui configuracao tipada, servidor HTTP inicial, rota `GET /health`, tratamento basico de erros, base de persistencia com Prisma, modelos iniciais de `User`, `Gym` e `GymUnit`, cadastro publico, login com JWT access token, refresh token com rotacao simples e recuperacao de senha por e-mail com envio simulado, mas ainda sem perfil completo ou demais entidades de dominio.

## Instalacao

Use `pnpm` como gerenciador padrao do projeto.

```bash
pnpm install
```

## Rodando o backend

```bash
pnpm dev:backend
```

## Rodando o painel administrativo

O painel administrativo fica em `admin/`, usa Next.js e sobe na porta `3001` para evitar conflito com a API local.

```bash
pnpm dev:admin
```

Ou, se preferir rodar diretamente no workspace:

```bash
pnpm --filter @gymmatch/admin dev
```

### URL da API no admin

O client base do admin usa `NEXT_PUBLIC_API_BASE_URL` quando a variavel existir. Se ela nao for definida, o fallback local e `http://localhost:3000`.

Exemplo para desenvolvimento local em `admin/.env.local`:

```bash
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000
```

### Validacoes do admin

Os comandos principais do app web sao:

```bash
pnpm lint:admin
pnpm typecheck:admin
pnpm test:admin
pnpm build:admin
```

## Variaveis de ambiente

O arquivo canonico de exemplo fica na raiz do repositorio:

```bash
cp .env.example .env
```

O backend carrega esse `.env` da raiz por meio de `backend/src/config/index.ts`. Nao existe `backend/.env.example` nesta fase para evitar duplicacao.

### Variaveis obrigatorias agora

- `NODE_ENV`
- `API_PORT`
- `DATABASE_URL`
- `JWT_SECRET`
- `JWT_EXPIRES_IN`
- `REFRESH_TOKEN_SECRET`
- `REFRESH_TOKEN_EXPIRES_IN`
- `CORS_ORIGIN`

### Variaveis documentadas para fases futuras

- `APP_NAME`
- `API_BASE_URL`
- `PASSWORD_RESET_TOKEN_EXPIRES_IN_MINUTES`
- `SMS_PROVIDER`, `SMS_API_KEY`, `SMS_FROM`
- `EMAIL_PROVIDER`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASSWORD`, `EMAIL_FROM`
- `STORAGE_PROVIDER`, `STORAGE_BUCKET`, `STORAGE_REGION`, `STORAGE_ACCESS_KEY_ID`, `STORAGE_SECRET_ACCESS_KEY`
- `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_ID_PREMIUM`
- `MOBILE_APP_URL`, `ADMIN_WEB_URL`
- `LOG_LEVEL`

Nunca versione segredos reais, tokens, senhas ou chaves em `.env`, `.env.local` ou qualquer outro arquivo de ambiente.

## Banco e ORM

O backend usa PostgreSQL com Prisma como ORM. O schema do Prisma fica em `backend/prisma/schema.prisma` e a primeira migration desta fase cria apenas a tabela tecnica `AppMetadata` para validar o fluxo de schema, client e migrations sem antecipar entidades de negocio.

O banco agora tambem possui:

- `Gym`: representa uma academia ou rede de academias;
- `GymUnit`: representa uma unidade fisica vinculada obrigatoriamente a uma academia;
- `User.gymId` e `User.gymUnitId`: vinculam o aluno cadastrado a academia e unidade do QR Code.

Regras atuais dessa modelagem:

- uma `Gym` pode ter varias `GymUnit`;
- uma `GymUnit` nao existe sem `Gym`;
- `GymUnit` possui `qrCodeToken` publico para o fluxo de cadastro do aluno;
- ambas possuem `status`, `createdAt`, `updatedAt` e `deletedAt`;
- buscas padrao do modulo interno ocultam registros com `deletedAt`;
- o cadastro publico usa o `qrCodeToken` para derivar `gymId` e `gymUnitId` do aluno;
- o banco protege o fluxo novo com FKs para `Gym` e `GymUnit`, indices por `gymId` e `gymUnitId` e uma constraint para impedir novos `STUDENT` sem unidade.

## Modelo inicial de usuario

O backend agora possui um modelo inicial `User` com:

- identificacao basica: `id`, `name`, `email`, `phone`, `cpf`
- base para autenticacao futura: `passwordHash`
- controle basico: `role` e `status`
- vinculacao inicial do aluno: `gymId` e `gymUnitId`
- verificacoes e auditoria: `emailVerifiedAt`, `phoneVerifiedAt`, `termsAcceptedAt`, `lastLoginAt`, `createdAt`, `updatedAt`, `deletedAt`

Roles atuais:

- `STUDENT`
- `ADMIN`

Status atuais:

- `ACTIVE`
- `PENDING`
- `SUSPENDED`
- `BANNED`
- `DELETED`

Decisoes desta fase:

- `deletedAt` sera usado para soft delete.
- `email`, `cpf` e `phone` possuem unicidade simples, mesmo para registros com soft delete.
- `passwordHash` existe apenas como campo de persistencia; login, refresh token e recuperacao de senha ja foram implementados de forma inicial.
- o endpoint publico `POST /auth/register` cria apenas `STUDENT`; tentativas de criar `ADMIN` continuam bloqueadas.
- novos alunos precisam informar `qrCodeToken` valido de uma `GymUnit` ativa para serem criados.

## Academias e unidades

O backend agora possui um modulo interno `gyms` para preparar a Fase 02 do produto.

Modelos atuais:

- `Gym`: `id`, `name`, `legalName`, `document`, `email`, `phone`, `status`, `createdAt`, `updatedAt`, `deletedAt`
- `GymUnit`: `id`, `gymId`, `name`, `addressLine`, `number`, `complement`, `neighborhood`, `city`, `state`, `zipCode`, `latitude`, `longitude`, `status`, `createdAt`, `updatedAt`, `deletedAt`

Status atuais:

- `ACTIVE`
- `INACTIVE`
- `DELETED`

Constraints e indices principais:

- `Gym.document` e unico quando preenchido;
- `GymUnit` possui unicidade por `gymId + name`;
- `GymUnit.qrCodeToken` e unico para validacao publica do cadastro;
- indices existem para `status`, `deletedAt`, `createdAt` e `gymId`;
- `GymUnit` tambem possui indice em `city + state` para filtros futuros.

O backend agora tambem expoe rotas administrativas de `Gym` e `GymUnit`, protegidas por JWT e role `ADMIN`, alem da validacao publica de QR Code por token. Ainda nao existem tela administrativa web, leitura mobile por camera ou geracao de imagem do QR Code.

## Endpoints administrativos de academias

Rotas atuais:

```bash
POST /admin/gyms
GET /admin/gyms
GET /admin/gyms/:id
PATCH /admin/gyms/:id
PATCH /admin/gyms/:id/activate
PATCH /admin/gyms/:id/deactivate
```

Regras atuais:

- todas exigem `Authorization: Bearer <token>`;
- todas exigem role `ADMIN`;
- usuarios `STUDENT` recebem `403 Insufficient permissions.`;
- usuarios sem token ou com token invalido recebem `401 Invalid or missing access token.`;
- a listagem e paginada, com `page`, `limit`, `search` e `status`;
- `search` procura em `name` e `legalName`;
- a ordenacao padrao da listagem e `createdAt desc`;
- academias com `deletedAt` preenchido nao aparecem nas buscas padrao;
- desativar uma academia nao altera o status das unidades vinculadas nesta fase.

## Endpoints administrativos de unidades

Rotas atuais:

```bash
POST /admin/gym-units
GET /admin/gym-units
GET /admin/gym-units/:id
PATCH /admin/gym-units/:id
PATCH /admin/gym-units/:id/activate
PATCH /admin/gym-units/:id/deactivate
```

Regras atuais:

- todas exigem `Authorization: Bearer <token>`;
- todas exigem role `ADMIN`;
- usuarios `STUDENT` recebem `403 Insufficient permissions.`;
- usuarios sem token ou com token invalido recebem `401 Invalid or missing access token.`;
- a listagem e paginada, com `page`, `limit`, `search`, `status`, `gymId`, `city` e `state`;
- `search` procura em `GymUnit.name`;
- a ordenacao padrao da listagem e `createdAt desc`;
- unidades com `deletedAt` preenchido nao aparecem nas buscas padrao;
- cada resposta inclui `gym: { id, name, status }` para facilitar o painel administrativo;
- a unidade sempre precisa estar vinculada a uma `Gym` valida;
- criar ou ativar unidade exige que a academia vinculada esteja `ACTIVE`;
- desativar uma unidade altera apenas o `status` da propria unidade.

Payload de criacao:

```json
{
  "gymId": "gym_1",
  "name": "Unidade Centro",
  "addressLine": "Rua Exemplo",
  "number": "123",
  "complement": "2o andar",
  "neighborhood": "Centro",
  "city": "Sao Paulo",
  "state": "SP",
  "zipCode": "01001000",
  "latitude": -23.55052,
  "longitude": -46.633308
}
```

Exemplo de listagem:

```bash
GET /admin/gym-units?page=1&limit=10&gymId=gym_1&status=ACTIVE&city=Sao%20Paulo&state=SP
```

Resposta esperada:

```json
{
  "data": [
    {
      "id": "gym_unit_1",
      "gymId": "gym_1",
      "name": "Unidade Centro",
      "addressLine": "Rua Exemplo",
      "number": "123",
      "complement": "2o andar",
      "neighborhood": "Centro",
      "city": "Sao Paulo",
      "state": "SP",
      "zipCode": "01001000",
      "latitude": -23.55052,
      "longitude": -46.633308,
      "status": "ACTIVE",
      "createdAt": "2026-01-01T00:00:00.000Z",
      "updatedAt": "2026-01-01T00:00:00.000Z",
      "deletedAt": null,
      "gym": {
        "id": "gym_1",
        "name": "Academia Exemplo",
        "status": "ACTIVE"
      }
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 1,
    "totalPages": 1
  }
}
```

Payload de criacao:

```json
{
  "name": "Academia Exemplo",
  "legalName": "Academia Exemplo LTDA",
  "document": "12345678000199",
  "email": "contato@academiaexemplo.com",
  "phone": "11999999999"
}
```

Exemplo de listagem:

```bash
GET /admin/gyms?page=1&limit=10&search=exemplo&status=ACTIVE
```

Resposta esperada:

```json
{
  "data": [
    {
      "id": "gym_1",
      "name": "Academia Exemplo",
      "legalName": "Academia Exemplo LTDA",
      "document": "12345678000199",
      "email": "contato@academiaexemplo.com",
      "phone": "11999999999",
      "status": "ACTIVE",
      "createdAt": "2026-01-01T00:00:00.000Z",
      "updatedAt": "2026-01-01T00:00:00.000Z",
      "deletedAt": null
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 1,
    "totalPages": 1
  }
}
```

## Cadastro basico de usuario

O backend expõe um primeiro endpoint de cadastro publico:

```bash
POST /auth/register
```

Payload esperado:

```json
{
  "name": "Aluno Teste",
  "email": "aluno@example.com",
  "cpf": "12345678909",
  "phone": "11999999999",
  "password": "Senha123",
  "qrCodeToken": "token-publico-da-unidade"
}
```

Regras atuais:

- `name`: obrigatorio, com `trim` e minimo de 3 caracteres.
- `email`: obrigatorio, validado e normalizado para lowercase.
- `cpf`: obrigatorio, sem mascara no armazenamento e com validacao de digitos verificadores.
- `phone`: obrigatorio, sem mascara no armazenamento e com validacao basica de formato.
- `password`: obrigatoria, minimo de 8 caracteres, com pelo menos uma letra e um numero.
- `qrCodeToken`: obrigatorio para o cadastro publico; o backend valida a unidade e a academia associada como `ACTIVE` e sem `deletedAt`.
- `role`: opcional apenas por compatibilidade. Quando ausente, o cadastro usa `STUDENT`.
- `gymId` e `gymUnitId` enviados manualmente pelo cliente sao ignorados; o backend deriva esses valores apenas do `qrCodeToken`.
- `ADMIN` nao pode ser criado por esse endpoint publico nesta fase.
- a leitura do QR Code por camera sera implementada depois; por enquanto o endpoint recebe apenas o token ja lido.
- ainda nao existe validacao real de matricula com a academia.
- `password` nunca e persistida em texto puro; o backend salva apenas `passwordHash`.

Resposta segura de sucesso:

```json
{
  "id": "user_1",
  "name": "Aluno Teste",
  "email": "aluno@example.com",
  "role": "STUDENT",
  "status": "ACTIVE",
  "gym": {
    "id": "gym_1",
    "name": "Academia Exemplo"
  },
  "unit": {
    "id": "unit_1",
    "name": "Unidade Centro",
    "city": "Sao Paulo",
    "state": "SP"
  },
  "createdAt": "2026-01-01T00:00:00.000Z"
}
```

O retorno nao inclui `passwordHash`, `cpf` ou `phone`.

## Login com JWT

O backend tambem expõe:

```bash
POST /auth/login
POST /auth/forgot-password
POST /auth/reset-password
POST /auth/refresh
POST /auth/logout
GET /auth/me
GET /auth/admin-check
```

Payload esperado no login:

```json
{
  "email": "aluno@example.com",
  "password": "Senha123"
}
```

Resposta de sucesso:

```json
{
  "accessToken": "jwt_access_token",
  "refreshToken": "jwt_refresh_token",
  "user": {
    "id": "user_1",
    "name": "Aluno Teste",
    "email": "aluno@example.com",
    "role": "STUDENT",
    "status": "ACTIVE"
  }
}
```

Regras atuais do login:

- apenas usuarios `ACTIVE` podem autenticar;
- `SUSPENDED`, `BANNED`, `DELETED` e `PENDING` sao bloqueados com mensagem especifica por status;
- o JWT usa `JWT_SECRET` e `JWT_EXPIRES_IN` do ambiente;
- o refresh token usa `REFRESH_TOKEN_SECRET` e `REFRESH_TOKEN_EXPIRES_IN`;
- o payload do access token contem apenas `sub`, `role` e `status`;
- o payload do refresh token contem `sub` e um `jti` nao sensivel para permitir rotacao;
- `passwordHash`, `cpf` e `phone` nunca sao retornados nem incluidos no token;
- `refreshTokenHash` nunca e retornado e nunca e salvo em texto puro;
- `lastLoginAt` e atualizado apos login valido;
- o login retorna `accessToken` e `refreshToken`;
- `POST /auth/refresh` rotaciona o refresh token e invalida o anterior;
- `POST /auth/logout` invalida o refresh token ativo do usuario;
- `POST /auth/forgot-password` sempre retorna a mesma mensagem segura, exista ou nao um usuario com o e-mail informado;
- o token de recuperacao e um valor opaco aleatorio, salvo apenas como hash SHA-256 em `User.passwordResetTokenHash`;
- o token de recuperacao expira por padrao em 30 minutos e tokens anteriores do mesmo usuario sao invalidados ao gerar um novo;
- `POST /auth/reset-password` exige token valido, senha forte e invalida o token logo apos o uso;
- a redefinicao de senha tambem limpa o `refreshTokenHash`, revogando a sessao anterior;
- `GET /auth/me` exige `Authorization: Bearer <token>`.
- `GET /auth/admin-check` exige JWT valido e role `ADMIN`.
- os endpoints `/admin/gyms/*` e `/admin/gym-units/*` exigem JWT valido e role `ADMIN`.

## Recuperacao de senha por e-mail

Fluxo atual:

```bash
POST /auth/forgot-password
POST /auth/reset-password
```

Payload esperado para solicitar recuperacao:

```json
{
  "email": "aluno@example.com"
}
```

Resposta segura:

```json
{
  "message": "If the email is registered, recovery instructions will be sent."
}
```

Payload esperado para redefinir a senha:

```json
{
  "token": "opaque_reset_token",
  "password": "NovaSenha123"
}
```

Resposta de sucesso:

```json
{
  "message": "Password reset completed successfully."
}
```

Regras atuais do fluxo:

- o backend nunca informa se o e-mail existe ou nao;
- o token nao e salvo em texto puro no banco;
- o token e de uso unico e e invalidado logo apos a troca de senha;
- tokens expirados ou invalidos retornam erro `400`;
- a senha nova segue a mesma politica do cadastro: minimo de 8 caracteres, com pelo menos uma letra e um numero;
- `passwordHash`, `refreshTokenHash`, `passwordResetTokenHash` e `passwordResetTokenExpiresAt` nunca sao retornados nas respostas.

## Envio de e-mail simulado

Nesta fase nao existe provider real obrigatorio. O backend possui um `MailService` inicial que:

- usa `EMAIL_PROVIDER`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASSWORD` e `EMAIL_FROM` apenas como configuracao futura;
- faz envio simulado por log;
- em `development` e `test`, registra `previewUrl` e `previewToken` para facilitar testes manuais;
- em `production`, nao registra o token nem a URL completa de recuperacao.

O link enviado usa esta ordem de fallback:

1. `MOBILE_APP_URL`
2. `ADMIN_WEB_URL`
3. `API_BASE_URL`

Todos usam o caminho provisório `/reset-password?token=...` ate o frontend existir.

## Como testar manualmente

1. Inicie a API com `pnpm dev:backend`.
2. Crie um usuario com `POST /auth/register`.
3. Solicite a recuperacao com `POST /auth/forgot-password`.
4. Em ambiente de desenvolvimento, copie o `previewToken` ou a `previewUrl` do log.
5. Envie o token para `POST /auth/reset-password` com uma nova senha forte.
6. Verifique que `POST /auth/login` falha com a senha antiga e funciona com a nova.

## Autenticacao vs autorizacao

- autenticacao: valida o token JWT e identifica o usuario autenticado.
- autorizacao: verifica se o usuario autenticado possui a role exigida pela rota.

No backend atual:

- use `createJwtAuthGuard(...)` para exigir autenticacao;
- use `createRolesGuard([UserRole.ADMIN])` para exigir role especifica;
- use `getCurrentUser(...)` ou `getCurrentUserContext(...)` para acessar o usuario autenticado de forma padronizada.

Exemplo conceitual:

```ts
app.get(
  '/auth/admin-check',
  {
    preHandler: [authenticate, createRolesGuard([PrismaUserRole.ADMIN])],
  },
  async (request) => {
    return {
      status: 'ok',
      user: getCurrentUserContext(request),
    };
  },
);
```

### Configurar DATABASE_URL

Use o `.env` da raiz com uma URL PostgreSQL valida. Exemplo de formato:

```bash
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE?schema=public
```

### Scripts de banco

No workspace `backend`:

```bash
pnpm --filter @gymmatch/backend db:generate
pnpm --filter @gymmatch/backend db:migrate
pnpm --filter @gymmatch/backend db:deploy
pnpm --filter @gymmatch/backend db:studio
pnpm --filter @gymmatch/backend db:reset
pnpm --filter @gymmatch/backend db:validate
```

### Quando usar cada comando

- `db:generate`: gera ou atualiza o Prisma Client local.
- `db:migrate`: cria e aplica migrations em desenvolvimento.
- `db:deploy`: aplica migrations ja existentes em ambiente de deploy ou producao.
- `db:studio`: abre a interface visual do Prisma.
- `db:reset`: reseta o banco de desenvolvimento e reaplica as migrations.
- `db:validate`: valida o schema do Prisma sem depender de uma conexao ativa.

### Observacao sobre health check

O endpoint `GET /health` continua verificando apenas a saude da API. A validacao do banco nesta fase deve ser feita pelos comandos do Prisma e por uma `DATABASE_URL` configurada corretamente.

## Backend local

O backend usa Fastify e le a porta a partir de `API_PORT`.

### Subir em desenvolvimento

```bash
pnpm --filter @gymmatch/backend dev
```

Atalho pela raiz:

```bash
pnpm dev:backend
```

### Build e start

```bash
pnpm --filter @gymmatch/backend build
pnpm --filter @gymmatch/backend start
```

### Testar o health check manualmente

Com o backend rodando, acesse:

```bash
curl http://localhost:3000/health
```

Se `API_PORT` tiver outro valor no `.env`, troque a porta na URL. A resposta deve conter `status`, `service`, `environment`, `timestamp` e `uptime`.

### Testar o cadastro manualmente

Com o backend rodando, envie:

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "content-type: application/json" \
  -d '{
    "name": "Aluno Teste",
    "email": "aluno@example.com",
    "cpf": "12345678909",
    "phone": "11999999999",
    "password": "Senha123",
    "qrCodeToken": "token-publico-da-unidade"
  }'
```

Se `API_PORT` tiver outro valor no `.env`, troque a porta na URL.

Fluxo manual atual:

1. Crie uma `Gym` e uma `GymUnit` ativa pelas rotas administrativas.
2. Obtenha o `qrCodeToken` da unidade criada ou valide o token em `GET /public/gym-units/qr/:token`.
3. Envie o token em `POST /auth/register`.
4. Verifique na resposta que `gym` e `unit` correspondem ao QR informado.

### Testar login e rota protegida manualmente

Fazer login:

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "content-type: application/json" \
  -d '{
    "email": "aluno@example.com",
    "password": "Senha123"
  }'
```

Usar o token retornado:

```bash
curl http://localhost:3000/auth/me \
  -H "authorization: Bearer SEU_ACCESS_TOKEN"
```

Renovar a sessao com o refresh token:

```bash
curl -X POST http://localhost:3000/auth/refresh \
  -H "content-type: application/json" \
  -d '{
    "refreshToken": "SEU_REFRESH_TOKEN"
  }'
```

Fazer logout:

```bash
curl -X POST http://localhost:3000/auth/logout \
  -H "authorization: Bearer SEU_ACCESS_TOKEN"
```

Para testar a rota administrativa, use um token de um usuario com role `ADMIN`:

```bash
curl http://localhost:3000/auth/admin-check \
  -H "authorization: Bearer TOKEN_DE_ADMIN"
```

Se o usuario autenticado tiver role `STUDENT`, a resposta esperada e `403 Forbidden`.

## Comandos disponiveis na raiz

```bash
pnpm dev:backend
pnpm start:backend
pnpm lint
pnpm format
pnpm format:check
pnpm typecheck
pnpm test
pnpm build
```

### O que cada comando faz hoje

- `pnpm dev:backend`: sobe o backend em modo desenvolvimento com reload.
- `pnpm start:backend`: executa o backend compilado.
- `pnpm lint`: valida a configuracao compartilhada e os arquivos JavaScript/TypeScript presentes no repositorio.
- `pnpm format`: aplica Prettier aos arquivos suportados.
- `pnpm format:check`: verifica se os arquivos estao formatados.
- `pnpm typecheck`: valida a configuracao TypeScript da raiz e do workspace `backend`.
- `pnpm test`: executa os testes do backend, incluindo `GET /health`, `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `GET /auth/me`, `GET /auth/admin-check`, a validacao publica de QR Code e as rotas administrativas de `Gym`.
- `pnpm build`: valida tipos e gera o build do backend em `backend/dist`.

## Uso futuro por workspace

Quando os apps reais forem criados, sera possivel expandir os comandos por workspace com `pnpm --filter`.

Exemplos:

```bash
pnpm --filter @gymmatch/backend lint
pnpm --filter @gymmatch/backend build
pnpm --filter @gymmatch/backend start
pnpm --filter @gymmatch/backend db:generate
pnpm --filter @gymmatch/backend db:migrate
pnpm --filter @gymmatch/mobile test
pnpm --filter @gymmatch/admin build
```

## Ordem geral de desenvolvimento

1. Preparar a estrutura do repositorio.
2. Definir e configurar a stack principal.
3. Modelar banco de dados e autenticacao base.
4. Implementar cadastro, perfil e descoberta.
5. Implementar curtidas, matches, chat, denuncias e bloqueios.
6. Construir o painel administrativo.
7. Evoluir metricas, relatorios, premium, testes e deploy.

## Observacao desta etapa

Esta base cobre tooling, configuracao segura de ambiente, servidor HTTP inicial, infraestrutura de persistencia com Prisma, a base inicial dos modelos `User`, `Gym` e `GymUnit`, a validacao publica do QR Code da unidade, o cadastro publico de aluno vinculado a academia/unidade via `qrCodeToken`, o login com access token JWT, o refresh token com rotacao simples, a recuperacao de senha por e-mail com envio simulado, a primeira camada de autorizacao por role e o CRUD administrativo basico de `Gym` e `GymUnit`. Ainda nao foram implementados leitura mobile por camera, validacao real de matricula, perfil completo de aluno, SMS real, e-mail real, storage real, Stripe real, telas mobile ou painel web.
