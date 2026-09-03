# ProjetoSincronizadorNode

Sistema de sincronização de banco de dados entre um servidor central (**matriz** —
PostgreSQL) e bancos locais instalados em cada filial (**filial/PDV** — Firebird). É a
reescrita em Node.js do sistema Delphi/DataSnap original — todas as rotas HTTP espelham o
padrão de URL DataSnap original (`/datasnap/rest/{Classe}/{Método}`).

```
┌──────────────────────┐          HTTP          ┌──────────────────────┐
│   FILIAL (Cliente)   │  ──── pull ──────────► │  MATRIZ (Servidor)   │
│  node src/client/    │  ◄─── dados ────────── │  node src/server.js  │
│  index.js            │  ──── push ──────────► │  src/server/routes/  │
│  porta 3001 (WebUI)  │                        │  porta conforme .env │
└──────────────────────┘                        └──────────────────────┘
     Firebird (.fdb)                               PostgreSQL
```

A cada 30 segundos (configurável) a filial executa **Pull → Push** para cada tabela ativa —
o servidor nunca inicia contato, é sempre a filial que chama.

O sistema é **multi-tenant**: cada empresa cliente tem seu próprio schema PostgreSQL, isolado
das demais, identificado por um token de sincronização único por filial.

Este é um dos dois repositórios do projeto:

| Repositório | Conteúdo |
|---|---|
| **ProjetoSincronizadorNode** (este) | Servidor REST (matriz) + cliente de sincronização (filial), em Node.js |
| [SiriusWebFrontend](https://github.com/Softclever1973/SiriusWebFrontend) | Dashboard web (produtos, clientes, pedidos, faturamento, financeiro, auditoria, admin) |

---

## Páginas desta wiki

**Para quem vai instalar/operar um cliente:**
- [[Onboarding Novo Cliente]] — passo a passo técnico, do cadastro da empresa ao primeiro ciclo rodando
- [[Manual Configuracao Cliente]] — o mesmo fluxo, explicado tela a tela para quem não é desenvolvedor
- [[Guia de Uso]] — como baixar o `client.exe`, configurar e usar o painel web no dia a dia

**Para quem desenvolve no sistema:**
- [[Manual Tecnico]] — arquitetura, fluxos de pull/push, estrutura das tabelas de sync, convenções de código
- [[Funcionalidades]] — referência de tudo que já está implementado, funcionalidade por funcionalidade
- [[Endpoints da API]] — todos os endpoints HTTP (sync, admin, API REST/JWT, web UI do cliente), com parâmetros e exemplos de curl
- [[Referencia de Comandos]] — scripts CLI, npm scripts e variáveis de ambiente
- [[Guia Permissoes Nova Pagina]] — como adicionar uma página nova ao dashboard e liberar acesso só para planos/roles específicos

---

## Como o código está organizado

- **Servidor** (`src/server.js` + `src/server/`) — Express expondo a matriz PostgreSQL via REST. Interface HTTP em `src/server/interfaces/http/`, infraestrutura (banco, cache) em `src/server/infrastructure/`, regras de negócio puras em `src/server/domain/`.
- **Cliente** (`src/client/`) — processo de longa duração que faz polling no servidor; web UI de conflitos/status em `src/client/interfaces/webui/`.
- **Scripts** (`scripts/`) — ferramentas de linha de comando (criar empresa, criar usuário, resetar dados, migrações). Ver [[Referencia de Comandos]].

Para detalhes completos de arquitetura, consulte [[Manual Tecnico]].
