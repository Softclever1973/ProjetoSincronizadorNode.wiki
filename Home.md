# ProjetoSincronizadorNode

Sistema de sincronização de banco de dados entre um servidor central (**matriz** —
PostgreSQL) e bancos locais instalados em cada filial (**filial/PDV** — Firebird). É a
reescrita em Node.js do sistema Delphi/DataSnap original — todas as rotas HTTP espelham o
padrão de URL DataSnap original (`/datasnap/rest/{Classe}/{Método}`).

