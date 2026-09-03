# Endpoints da API

Guia completo de todos os endpoints HTTP do ProjetoSincronizadorNode: rotas de sincronização do servidor (usadas pelo `client.exe`), rotas administrativas, a API REST usada pelo SiriusWebFrontend (JWT) e os endpoints locais da web UI do cliente.

Para os scripts de linha de comando (CLI) e npm scripts, veja [[Referencia de Comandos]].

---

## Sumário

1. [Endpoints HTTP — Servidor](#1-endpoints-http--servidor)
   - [Sync (DataSnap)](#sync-datasnap--datasnap-rest-tsmsincronizacao)
   - [Admin](#admin--adminreload-empresas)
   - [API REST (JWT)](#api-rest-jwt--apischema)
2. [Endpoints HTTP — Web UI do Cliente](#2-endpoints-http--web-ui-do-cliente-localhost3001)
   - [Carga inicial completa](#carga-inicial-completa)
   - [Carga parcial (últimos X registros)](#carga-parcial--ltimos-x-registros)
   - [Progresso de envio](#progresso-de-envio)
   - [Configuração de tabelas](#configuração-de-tabelas)

---

## 1. Endpoints HTTP — Servidor

Base URL padrão: `http://localhost:8080`  
Todos os endpoints de sync exigem `?token=<SYNC_TOKEN>` na query string.

---

### Sync (DataSnap) — `/datasnap/rest/TSMSincronizacao`

#### `GET /RegistrosParaAtualizar`

Busca registros alterados no servidor para download pelo cliente (pull). Retorna no máximo 50 registros por chamada, ordenados por `ID_ULTIMA_ATUALIZACAO_MATRIZ`.

| Parâmetro | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `token` | Sim | Token de sync |
| `nomeTabela` | Sim | Nome da tabela (ex: `PRODUTOS`) |
| `idUltimaAtualizacaoMatriz` | Não | Cursor — busca registros com ID maior que este. Padrão: `0` |
| `idLoja` | Não | Número da loja para filtro por filial |
| `nomeFilial` | Não | Nome da filial (registrado em `sync_filiais`) |
| `filtroFilial` | Não | Coluna para filtrar por loja (ex: `ID_LOJA`). Requer `idLoja` |
| `filtroFilialViaFK` | Não | Para tabelas filhas sem `ID_LOJA`: coluna de FK para PEDIDOS (ex: `ID_PEDIDO`) |
| `colunaData` | Não | Coluna de data para política de retenção de 2 anos (ex: `DATA_HORA`) |

```bash
curl "http://localhost:8080/datasnap/rest/TSMSincronizacao/RegistrosParaAtualizar?token=xyz&nomeTabela=PRODUTOS&idUltimaAtualizacaoMatriz=100&idLoja=1"
```

---

#### `GET /RegistrosParaDeletar`

Busca registros deletados no servidor para remoção pelo cliente.

| Parâmetro | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `token` | Sim | Token de sync |
| `nomeTabela` | Sim | Nome da tabela |
| `idUltimoRegistroDeletado` | Não | Cursor. Padrão: `0` |

```bash
curl "http://localhost:8080/datasnap/rest/TSMSincronizacao/RegistrosParaDeletar?token=xyz&nomeTabela=PRODUTOS&idUltimoRegistroDeletado=50"
```

---

#### `GET /StatusTabelas`

Retorna status de sync de todas as tabelas do tenant: total de registros e ID máximo de atualização.

```bash
curl "http://localhost:8080/datasnap/rest/TSMSincronizacao/StatusTabelas?token=xyz"
```

Resposta:
```json
[
  { "tabela": "PRODUTOS", "total": 1523, "maxId": 98741 },
  { "tabela": "CLIENTES", "total": 832,  "maxId": 97200 }
]
```

---

#### `GET /RegistrosPaginados`

Retorna registros paginados de uma tabela para auditoria manual.

| Parâmetro | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `token` | Sim | Token de sync |
| `nomeTabela` | Sim | Nome da tabela |
| `pk` | Sim | Coluna(s) PK. Pode repetir para PKs compostas: `&pk=CATEGORIA&pk=ID_ITEM` |
| `offset` | Não | Deslocamento de linhas. Padrão: `0` |
| `limit` | Não | Máximo de linhas. Padrão: `200`, máximo: `500` |

```bash
curl "http://localhost:8080/datasnap/rest/TSMSincronizacao/RegistrosPaginados?token=xyz&nomeTabela=PRODUTOS&pk=ID_PRODUTO&offset=0&limit=100"
```

---

#### `GET /FiliaisRegistradas`

Retorna lista de filiais que já conectaram ao servidor.

```bash
curl "http://localhost:8080/datasnap/rest/TSMSincronizacao/FiliaisRegistradas?token=xyz"
```

Resposta:
```json
[
  { "ID_LOJA": 1, "NOME": "Loja Centro" },
  { "ID_LOJA": 2, "NOME": "Loja Norte" }
]
```

---

#### `POST /ReceberRegistro`

Recebe um registro do cliente (filial → servidor). Cria a tabela no PostgreSQL automaticamente se for o primeiro push.

Query params: `token`, `idLoja`, `idPDV` (opcional), `nomeFilial` (opcional).

Body JSON:

```json
{
  "tabela": "PRODUTOS",
  "pk": "ID_PRODUTO",
  "registro": {
    "ID_PRODUTO": 123,
    "DESCRICAO": "Produto A",
    "PRECO_VENDA": 99.99
  },
  "ultimaVersaoConhecida": 456,
  "forcar": false,
  "deletar": false,
  "temSrvId": false
}
```

| Campo | Obrigatório | Descrição |
|-------|:-----------:|-----------|
| `tabela` | Sim | Nome da tabela |
| `pk` | Sim | Coluna(s) PK: string ou array `["COL1","COL2"]` |
| `registro` | Sim | Objeto com os campos (chaves em maiúsculas) |
| `ultimaVersaoConhecida` | Não | Última versão do servidor conhecida pelo cliente (para detecção de conflito). Padrão: `0` |
| `forcar` | Não | `true` para aplicar sem verificar conflito. Padrão: `false` |
| `deletar` | Não | `true` para deletar o registro no servidor. Padrão: `false` |
| `temSrvId` | Não | `true` para tabelas com PK gerada pelo servidor (`SRV_ID`). Padrão: `false` |

Resposta de sucesso:
```json
{ "ok": true, "novoId": 789, "srvId": 42 }
```

Resposta de conflito (quando `forcar=false` e servidor tem versão mais nova):
```json
{
  "conflito": true,
  "versaoServidor": { "ID_PRODUTO": 123, "DESCRICAO": "Versão do servidor", ... }
}
```

---

### Admin — `/admin/reload-empresas`

#### `POST /admin/reload-empresas`

Recarrega o cache de tenants em memória sem reiniciar o servidor. Use após adicionar uma empresa via `create-empresa.js` se a detecção automática não ocorrer.

```bash
curl -X POST http://localhost:8080/admin/reload-empresas \
  -H "x-admin-token: SEU_ADMIN_TOKEN"
```

Resposta: `{ "ok": true }`

---

### API REST (JWT) — `/api/:schema`

Requerem header `Authorization: Bearer <token>` (JWT obtido via `POST /auth/login`).

#### `POST /auth/login`

```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{ "email": "admin@empresa.com", "senha": "senha123" }'
```

Resposta:
```json
{ "token": "eyJ...", "schemas": ["empresa_kr", "empresa_jb"] }
```

---

#### `GET /api/:schema/admin/sync-config`

Lê as configurações de sync do schema.

```bash
curl -H "Authorization: Bearer $JWT" \
  http://localhost:8080/api/empresa_kr/admin/sync-config
```

---

#### `PUT /api/:schema/admin/sync-config`

Atualiza uma configuração de sync.

```bash
curl -X PUT http://localhost:8080/api/empresa_kr/admin/sync-config \
  -H "Authorization: Bearer $JWT" \
  -H "Content-Type: application/json" \
  -d '{ "chave": "filtro_filial_clientes", "valor": "ID_LOJA" }'
```

---

#### `GET /api/:schema/filiais`

Lista filiais registradas no schema.

```bash
curl -H "Authorization: Bearer $JWT" \
  http://localhost:8080/api/empresa_kr/filiais
```

---

## 2. Endpoints HTTP — Web UI do Cliente (`localhost:3001`)

Servidos pelo cliente Firebird. Acesso local apenas (sem autenticação).

---

### Carga inicial completa

#### `POST /configuracoes/carga-inicial`

Re-enfileira **todos** os registros do Firebird para envio ao servidor. Zera os cursores de sync, limpa pendentes, erros e conflitos. Retorna progresso via **Server-Sent Events (SSE)**.

Body JSON (opcional):
```json
{ "tabelas": ["PRODUTOS", "CLIENTES"] }
```

Se `tabelas` for omitido ou vazio, todas as tabelas são processadas e o histórico de erros/conflitos é limpo. Se informado, apenas as tabelas listadas são resetadas.

**Exemplo com curl (recebe SSE):**
```bash
curl -X POST http://localhost:3001/configuracoes/carga-inicial \
  -H "Content-Type: application/json" \
  -d '{}'
```

**Exemplo com fetch (JavaScript):**
```javascript
const res = await fetch('http://localhost:3001/configuracoes/carga-inicial', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ tabelas: ['PRODUTOS'] }),
});

const reader = res.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  process.stdout.write(decoder.decode(value));
}
```

**Eventos SSE emitidos:**

| Evento | Dados |
|--------|-------|
| `progresso` | `{ processadas, total, tabela, enfileiradosNaTabela, totalEnfileirados, porcentagem, restanteSegundos }` |
| `concluido` | `{ totalEnfileirados, duracaoSegundos }` |
| `erro` | `{ message }` |

---

### Carga parcial — últimos X registros

#### `POST /api/carga-parcial`

Enfileira apenas os **últimos `limite` registros** de cada tabela sem zerar o estado de sync completo. É o equivalente a "forçar carga inicial com X registros".

Body JSON:
```json
{
  "limite": 5000,
  "tabelas": ["PRODUTOS", "CLIENTES"]
}
```

| Campo | Obrigatório | Descrição |
|-------|:-----------:|-----------|
| `limite` | Sim | Número máximo de registros por tabela (inteiro positivo) |
| `tabelas` | Não | Array de nomes de tabelas. Se omitido, processa todas |

**Exemplo com curl:**
```bash
# Últimos 1000 registros de todas as tabelas
curl -X POST http://localhost:3001/api/carga-parcial \
  -H "Content-Type: application/json" \
  -d '{ "limite": 1000 }'

# Últimos 500 registros apenas de PRODUTOS e CLIENTES
curl -X POST http://localhost:3001/api/carga-parcial \
  -H "Content-Type: application/json" \
  -d '{ "limite": 500, "tabelas": ["PRODUTOS", "CLIENTES"] }'
```

**Resposta:**
```json
{
  "ok": true,
  "limite": 500,
  "tabelas": ["PRODUTOS", "CLIENTES"],
  "totalEnfileirados": 923,
  "tabelasProcessadas": [
    { "tabela": "PRODUTOS", "enfileirados": 500 },
    { "tabela": "CLIENTES", "enfileirados": 423 }
  ]
}
```

**Diferença em relação à carga inicial completa:**

| | `carga-inicial` | `carga-parcial` |
|-|:-:|:-:|
| Zera cursores de pull | Sim | Não |
| Limpa conflitos e erros | Sim (se sem filtro) | Não |
| Limpa `SYNC_VERSOES_SERVIDOR` | Sim | Não |
| Permite limitar quantidade | Não | **Sim (`limite`)** |
| Retorna progresso em tempo real (SSE) | Sim | Não |

---

### Progresso de envio

#### `GET /api/carga-inicial/progresso`

Retorna o progresso do envio em andamento após uma carga inicial ou parcial.

```bash
curl http://localhost:3001/api/carga-inicial/progresso
```

Resposta (enquanto ativo):
```json
{
  "ativo": true,
  "total": 50000,
  "enviados": 12345,
  "pendentes": 37655,
  "porcentagem": 25,
  "decorrido": 30
}
```

Resposta (quando inativo):
```json
{ "ativo": false }
```

---

### Configuração de tabelas

#### `POST /configuracoes/toggle`

Ativa ou desativa uma tabela específica no ciclo de sync.

```bash
curl -X POST http://localhost:3001/configuracoes/toggle \
  -H "Content-Type: application/json" \
  -d '{ "tabela": "PRODUTOS", "ativo": false }'
```

---

#### `POST /configuracoes/toggle-todos`

Ativa ou desativa todas as tabelas de uma vez.

```bash
curl -X POST http://localhost:3001/configuracoes/toggle-todos \
  -H "Content-Type: application/json" \
  -d '{ "ativo": true }'
```

---

### Resolução de conflitos

#### `POST /conflitos/:id/resolver`

Resolve um conflito com uma das três estratégias.

```bash
# Usar versão local (força push com forcar=true)
curl -X POST http://localhost:3001/conflitos/abc123/resolver \
  -H "Content-Type: application/json" \
  -d '{ "estrategia": "local" }'

# Usar versão do servidor (aplica localmente)
curl -X POST http://localhost:3001/conflitos/abc123/resolver \
  -H "Content-Type: application/json" \
  -d '{ "estrategia": "servidor" }'

# Mesclar campo a campo
curl -X POST http://localhost:3001/conflitos/abc123/resolver \
  -H "Content-Type: application/json" \
  -d '{ "estrategia": "mesclar", "campos": { "DESCRICAO": "local", "PRECO": "servidor" } }'
```

---

### Outros endpoints da Web UI

| Endpoint | Descrição |
|----------|-----------|
| `GET /` | Página de conflitos |
| `GET /status` | Dashboard de status de sync por tabela |
| `GET /auditoria` | Comparação servidor vs local para divergências |
| `POST /auditoria/corrigir` | Corrige divergências em lote |
| `POST /auditoria/resolver-unico` | Corrige uma única divergência |
| `GET /erros` | Log de erros de sync |
| `POST /erros/limpar` | Limpa o log de erros |
| `GET /eventos` | Stream SSE de erros e conflitos em tempo real |
| `GET /api/conflitos/count` | Contagem de conflitos ativos |
| `GET /api/erros/count` | Contagem de erros recentes |


---

*Página extraída de `Referência de Comandos` (que antes misturava scripts CLI, npm scripts e endpoints HTTP) para separar a referência de API do resto.*
