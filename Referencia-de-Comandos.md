# Referência de Comandos

Guia completo dos scripts CLI e npm scripts do ProjetoSincronizadorNode.

Para os endpoints HTTP (servidor de sincronização, API REST do SiriusWebFrontend e web UI do cliente), veja [[Endpoints da API]].

---

## Sumário

1. [npm scripts](#1-npm-scripts)
2. [Scripts CLI](#2-scripts-cli)
   - [create-empresa](#create-empresajs)
   - [create-usuario](#create-usuariojs)
   - [reset-empresa](#reset-empresajs)
   - [migrate-data](#migrate-datajs)
   - [migrate-public-to-schema](#migrate-public-to-schemajs)
   - [export-schema](#export-schemajs)
3. [Variáveis de ambiente](#3-variáveis-de-ambiente)

---

## 1. npm scripts

Execute a partir do diretório `ProjetoSincronizadorNode/`.

| Comando | O que faz |
|---------|-----------|
| `npm start` | Inicia o servidor em modo produção |
| `npm run dev` | Inicia o servidor com nodemon (auto-reload ao salvar) |
| `npm run client` | Inicia o cliente Firebird |
| `npm run client:dev` | Inicia o cliente Firebird com nodemon |
| `npm run build:server` | Compila `dist/server.exe` (Windows x64, Node 22, autônomo) |
| `npm run build:client` | Compila `dist/client.exe` (Windows x64, Node 22, autônomo) |
| `npm run generate-secret` | Gera string hex aleatória de 64 caracteres (uso: JWT_SECRET, ADMIN_TOKEN) |

---

## 2. Scripts CLI

Todos rodam com `node scripts/<nome>.js` a partir do diretório `ProjetoSincronizadorNode/`.  
Por padrão leem `DATABASE_URL` do arquivo `.env` na raiz.

---

### create-empresa.js

Cria uma nova empresa (tenant) no sistema multi-tenant. Provisiona o schema no PostgreSQL com toda a infraestrutura de sync e registra o token. **O servidor detecta o novo token automaticamente** — não precisa reiniciar.

**Pré-requisito:** o servidor deve ter sido iniciado ao menos uma vez (para que `public.sync_tenants` exista).

```bash
node scripts/create-empresa.js --schema=empresa_jb --token=TOKEN_NOVO [--nome="JB Atacado"]
```

| Parâmetro | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `--schema=NAME` | Sim | Nome do schema PostgreSQL. Apenas letras minúsculas, números e underscore. Ex: `empresa_jb` |
| `--token=STRING` | Sim | Token de sincronização. Deve ser único no sistema. |
| `--nome=TEXT` | Não | Nome de exibição da empresa. Padrão: mesmo que `--schema` |

**O que é criado no PostgreSQL:**

- Schema isolado com o nome informado
- Sequências: `seq_atualizacao_matriz`, `seq_srv_id`
- Tabelas: `filiais_bloqueadas`, `registros_deletados`, `sync_filiais`, `sync_config`, `srv_id_map`
- Funções de trigger: `fn_seq_atualizacao()`, `fn_registrar_delecao()`
- Registro em `public.sync_tenants`

---

### create-usuario.js

Cria credenciais de acesso à API REST e ao painel web. **Não há endpoint público de registro** — novos usuários só são criados por este script.

```bash
# Usuário sem vínculo de empresa
node scripts/create-usuario.js --email=admin@empresa.com --senha=senha123

# Usuário dono vinculado a uma empresa
node scripts/create-usuario.js --email=admin@empresa.com --senha=senha123 \
  --schema=empresa_kr --role=dono

# Gerente de loja específica
node scripts/create-usuario.js --email=ger@empresa.com --senha=senha123 \
  --schema=empresa_kr --role=gerente --loja=2
```

| Parâmetro | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `--email=ADDR` | Sim | E-mail do usuário (deve ser único) |
| `--senha=PASS` | Sim | Senha em texto plano (armazenada como hash bcrypt) |
| `--schema=NAME` | Não | Vincula o usuário a este schema existente |
| `--role=ROLE` | Não | `dono` \| `gerente` \| `vendedor`. Padrão: `dono` |
| `--loja=ID` | Condicional | ID da loja (inteiro). **Obrigatório para `gerente` e `vendedor`** |

---

### reset-empresa.js

Restaura um schema ao estado imediatamente após o `create-empresa`. Remove todas as tabelas de dados sincronizados, limpa as tabelas de infraestrutura, reinicia as sequências e, opcionalmente, zera o estado de sync no Firebird do cliente.

**Atenção:** operação irreversível. Pare o servidor antes de executar.

```bash
# Apenas PostgreSQL (usa DATABASE_URL do .env)
node scripts/reset-empresa.js --schema=empresa_jb

# PostgreSQL + Firebird + JSON (reset completo)
node scripts/reset-empresa.js --schema=empresa_jb ^
  --fb-database=C:\FDBS\filial.fdb ^
  --fb-password=masterkey

# Com todos os parâmetros explícitos, sem confirmação interativa
node scripts/reset-empresa.js --schema=empresa_jb ^
  --pg-url=postgresql://postgres:senha@localhost:5432/matriz ^
  --fb-database=C:\FDBS\filial.fdb ^
  --fb-password=masterkey ^
  --fb-host=192.168.1.10 ^
  --fb-port=3050 ^
  --fb-user=SYSDBA ^
  --json-dir=C:\Projetos\ProjetoSincronizadorNode ^
  --force
```

| Parâmetro | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `--schema=NAME` | Sim | Schema a resetar |
| `--pg-url=URL` | Não | String de conexão PostgreSQL. Padrão: `DATABASE_URL` do `.env` |
| `--fb-database=PATH` | Não | Caminho completo do `.fdb` do cliente. Se omitido, pula o reset Firebird |
| `--fb-password=PASS` | Condicional | **Obrigatório se `--fb-database` for informado** |
| `--fb-host=ADDR` | Não | Host Firebird. Padrão: `localhost` |
| `--fb-port=PORT` | Não | Porta Firebird. Padrão: `3050` |
| `--fb-user=USER` | Não | Usuário Firebird. Padrão: `SYSDBA` |
| `--json-dir=PATH` | Não | Diretório dos arquivos `.json` de runtime. Padrão: diretório atual |
| `--force` | Não | Pula a confirmação interativa (útil em automação) |

**O que é resetado:**

| Parte | Ação |
|-------|------|
| PostgreSQL — tabelas de dados | `DROP TABLE ... CASCADE` para todas as tabelas fora da infraestrutura (PRODUTOS, CLIENTES, etc.) |
| PostgreSQL — infraestrutura | `TRUNCATE` de `filiais_bloqueadas`, `registros_deletados`, `sync_filiais`, `sync_config`, `srv_id_map` |
| PostgreSQL — sequências | `seq_atualizacao_matriz` e `seq_srv_id` reiniciadas em 1 |
| Firebird | `DELETE` de `SYNC_ALTERACOES_PENDENTES`, `SYNC_VERSOES_SERVIDOR`, `SYNC_ERROS` |
| Firebird | `ULTIMOS_REGISTROS_MATRIZ` cursores zerados |
| JSON | `conflitos.json` e `erros.json` resetados para `{}` |

---

### migrate-data.js

Importa em massa dados do Firebird (KR_CENTRAL.FDB) para o PostgreSQL. Destinado ao setup inicial. Processa 500 linhas por vez no Firebird e grava 200 por vez no PostgreSQL.

```bash
# Todas as tabelas
node scripts/migrate-data.js

# Apenas tabelas específicas
node scripts/migrate-data.js --tables=PRODUTOS,CLIENTES

# Excluir tabelas específicas
node scripts/migrate-data.js --skip=SYNC_ERROS,PARAMETROS
```

| Parâmetro | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `--tables=T1,T2,...` | Não | Migra somente estas tabelas (case-insensitive). Padrão: todas |
| `--skip=T1,T2,...` | Não | Exclui estas tabelas da migração. Padrão: nenhuma |

**Comportamento:** usa `ON CONFLICT DO NOTHING` — PKs duplicadas são ignoradas silenciosamente. Tabelas inexistentes no PostgreSQL são puladas. Erros são gravados em `migrate-errors.log`.

---

### migrate-public-to-schema.js

Migração de schema único para multi-tenant. Move todas as tabelas de negócio do schema `public` para um schema nomeado e registra o token. Operação de setup único — não use após a estrutura multi-tenant já estar ativa.

```bash
node scripts/migrate-public-to-schema.js \
  --schema=empresa_kr \
  --token=TOKEN_INICIAL \
  --nome="KR Supermercados"
```

| Parâmetro | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `--schema=NAME` | Sim | Schema de destino (mesmo formato que `create-empresa`) |
| `--token=STRING` | Sim | Token a registrar para este tenant |
| `--nome=TEXT` | Não | Nome de exibição. Padrão: mesmo que `--schema` |

**Idempotente:** tabelas já existentes no destino são puladas. Seguro re-executar.

---

### export-schema.js

Lê a estrutura do Firebird matriz (KR_CENTRAL.FDB) e gera um arquivo SQL com `CREATE TABLE IF NOT EXISTS` equivalentes em PostgreSQL. Usado para criar a estrutura inicial antes de migrar dados.

```bash
node scripts/export-schema.js
# Gera: schema-matriz.sql na raiz do projeto

# Em seguida, aplique no PostgreSQL:
psql -U postgres -d matriz -f schema-matriz.sql
```

Sem parâmetros. As credenciais do Firebird estão embutidas no script.


---

## 3. Variáveis de ambiente

### Servidor — `.env` (raiz do projeto)

```env
DATABASE_URL=postgresql://postgres:senha@localhost:5432/matriz
PORT=8080
JWT_SECRET=<hex-64-chars>
ADMIN_TOKEN=<hex-32-chars>
SYNC_TOKEN=seu-token-aqui
```

| Variável | Obrigatória | Descrição |
|----------|:-----------:|-----------|
| `DATABASE_URL` | Sim | String de conexão PostgreSQL |
| `PORT` | Não | Porta HTTP do servidor. Padrão: `8080` |
| `JWT_SECRET` | Sim | Segredo para assinar JWTs (gerado pelo wizard ou `npm run generate-secret`) |
| `ADMIN_TOKEN` | Sim | Token para endpoints `/admin/*` |
| `SYNC_TOKEN` | Sim | Token compartilhado com os clientes Firebird |

### Cliente — `src/client/.env`

```env
SYNC_TOKEN=seu-token-aqui
FIREBIRD_HOST=localhost
FIREBIRD_PORT=3050
FIREBIRD_DATABASE=C:\FDBS\FILIAL.FDB
FIREBIRD_USER=SYSDBA
FIREBIRD_PASSWORD=masterkey
INTERVALO_MS=30000
```

| Variável | Obrigatória | Descrição |
|----------|:-----------:|-----------|
| `SYNC_TOKEN` | Sim | Deve ser idêntico ao do servidor |
| `FIREBIRD_DATABASE` | Sim | Caminho completo do arquivo `.fdb` |
| `FIREBIRD_PASSWORD` | Sim | Senha do Firebird (sem fallback) |
| `FIREBIRD_HOST` | Não | Host Firebird. Padrão: `localhost` |
| `FIREBIRD_PORT` | Não | Porta Firebird. Padrão: `3050` |
| `FIREBIRD_USER` | Não | Usuário Firebird. Padrão: `SYSDBA` |
| `INTERVALO_MS` | Não | Intervalo do ciclo de sync em milissegundos. Padrão: `30000` |


---

*Página migrada de `docs/referencia-de-comandos.md`. Seções de endpoints HTTP movidas para [[Endpoints da API]].*
