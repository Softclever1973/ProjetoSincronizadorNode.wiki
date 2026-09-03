# Guia de Uso — Sirius Web

Este documento ensina, passo a passo, como instalar o programa de sincronização, acessar o painel web e utilizar o sistema. Nenhum conhecimento técnico é necessário.

---

## O que é o Sirius Web?

O Sirius Web é formado por **duas partes que trabalham juntas:**

| Parte | O que faz |
|---|---|
| **client.exe** | Roda no computador da filial. Lê os dados do banco local (Firebird) e envia para o servidor central. Deve ficar sempre aberto em segundo plano. |
| **Painel Web** | Site acessado pelo navegador. Permite visualizar produtos, clientes, pedidos, faturamento e mais, com dados atualizados em tempo real. |

---

## Parte 1 — Instalar e configurar o client.exe

### Passo 1 — Baixar o programa

1. Abra o navegador e acesse:
   **`https://github.com/Softclever1973/ProjetoSincronizadorNode/releases/latest`**

2. Clique na seção **Releases** (coluna da direita, ou menu lateral)

3. Na versão mais recente, clique em **Assets** para expandir os arquivos

4. Baixe o arquivo chamado **`client.exe`**

---

### Passo 2 — Executar pela primeira vez

1. Abra a pasta onde baixou o arquivo **`client.exe`**

2. Dê um duplo clique em **`client.exe`**

3. O Windows pode exibir um aviso de segurança ("Windows protegeu seu PC"). Clique em **Mais informações** e depois em **Executar assim mesmo**

4. Uma janela preta (terminal) vai abrir com o **Assistente de Configuração**

---

### Passo 3 — Preencher o Assistente de Configuração

O assistente fará uma série de perguntas. As **obrigatórias** precisam ser preenchidas; as demais já têm valores padrão — basta pressionar **Enter** para aceitar.

> **Dica:** Use Ctrl+V para colar textos copiados.

---

**Pergunta 1 — Token de sincronização** *(obrigatório)*

```
<TOKEN_FORNECIDO_PELO_ADMINISTRADOR>
```

Cole o token fornecido pelo administrador do servidor no campo e pressione **Enter**.

---

**Pergunta 2 — URL do servidor** *(obrigatório)*

```
<URL_DO_SERVIDOR>
```

Cole o endereço fornecido pelo administrador do servidor e pressione **Enter**. O programa vai testar a conexão automaticamente e exibir as filiais já registradas no servidor.

---

**Pergunta 3 — Caminho do banco de dados Firebird** *(obrigatório)*

Informe o caminho completo do arquivo `.FDB` no computador da filial.

Exemplos comuns:
- `C:\FDBS\FILIAL.FDB`
- `C:\Sirius\banco\KR_CENTRAL.FDB`
- `D:\Firebird\dados\empresa.FDB`

> **Como encontrar:** Consulte o técnico responsável ou procure arquivos `.FDB` no computador usando o Explorador de Arquivos.

---

**Pergunta 4 — Senha do Firebird** *(obrigatório)*

Digite a senha do banco de dados Firebird (fornecida pelo técnico) e pressione **Enter**.

> **Atenção:** A senha **não aparece** enquanto você digita — isso é normal.

---

**Perguntas 5 a 8 — Configurações opcionais**

As próximas perguntas têm valores padrão adequados para a maioria dos casos. Pressione **Enter** em cada uma para aceitar:

| Pergunta | Padrão |
|---|---|
| Host do Firebird | `localhost` |
| Porta do Firebird | `3050` |
| Usuário do Firebird | `SYSDBA` |
| Intervalo entre ciclos | `30000` (30 segundos) |

---

**Pergunta 9 — Nome desta filial** *(opcional)*

Digite um nome para identificar esta filial (ex: `Loja Centro`) e pressione **Enter**, ou apenas pressione **Enter** para deixar em branco.

---

**Pergunta 10 — ID desta loja**

O assistente sugerirá um número automaticamente com base no servidor. Pressione **Enter** para aceitar o valor sugerido, ou informe um número diferente se o técnico indicar.

---

### Passo 4 — Aguardar a inicialização

Após preencher o assistente, a janela preta exibirá mensagens de configuração automática. Aguarde até ver as linhas:

```
[WEBUI] Interface de conflitos: http://localhost:3001
...
Ciclo concluído.
```

O ícone do Sirius aparecerá na **bandeja do sistema** (canto inferior direito, próximo ao relógio) logo no início da inicialização. Quando `Ciclo concluído.` aparecer no terminal, o primeiro ciclo de sincronização terminou e o programa está plenamente operacional.

---

### Passo 5 — Enviar a carga inicial de dados

As tabelas essenciais (Produtos, Clientes, Pedidos e outras) já vêm **ativas por padrão**. Se quiser adicionar mais tabelas antes do envio, acesse **`http://localhost:3001/configuracoes`** e ative-as individualmente.

Para enviar os dados existentes ao servidor:

1. Acesse **`http://localhost:3001/configuracoes`**

   > **Atalho:** clique com o botão direito no ícone do Sirius na bandeja → **Abrir Web UI** → **Configurações**.

2. Clique no botão laranja **Forçar Carga Inicial**.

3. Na janela que abrir, as tabelas ativas já aparecem marcadas — confirme e clique em **Iniciar Carga**.

4. Acompanhe o progresso em dois painéis:
   - **Painel laranja** — enfileirando os registros do banco local
   - **Painel azul** — acompanha o envio ao servidor (atualiza a cada 3 segundos)

> **Atenção:** O envio é feito em ciclos automáticos de 30 segundos. Para bancos com muitos dados, pode levar **de alguns minutos até algumas horas**. Você pode fechar o navegador — o programa continua enviando em segundo plano.

---

### Passo 6 — Deixar o programa sempre ativo

Com a carga inicial em andamento, ative a inicialização automática para que o Sirius sempre sincronize quando o computador ligar:

1. Clique com o botão direito no ícone do Sirius na bandeja do sistema
2. Clique em **Iniciar com o Windows** — uma marca de seleção confirmará que foi ativado

A partir de agora, o programa roda em segundo plano e sincroniza automaticamente a cada 30 segundos. Para verificar se está funcionando, use o menu da bandeja:
- **Abrir Console** — mostra o log em tempo real (procure por `Ciclo concluído.` a cada ~30 s)
- **Abrir Web UI** → aba **Status** — exibe o estado de cada tabela (verde = sincronizado)

---

### Solução de problemas comuns

| Situação | O que fazer |
|---|---|
| A janela preta fecha imediatamente | Abra o Gerenciador de Arquivos, navegue até a pasta do `client.exe`, e execute por lá. O erro aparecerá no terminal. |
| "Não foi possível conectar ao servidor" | Verifique se o computador tem acesso à internet |
| "Caminho do banco não encontrado" | Verifique o caminho do arquivo `.FDB` informado |
| "Senha inválida" | Confirme a senha do Firebird com o técnico |
| Ícone não aparece na bandeja | Abra o `client.exe` novamente; pode estar minimizado |

---

## Parte 2 — Acessar o Painel Web

O painel web funciona em qualquer navegador (Chrome, Edge, Firefox).

### Passo 1 — Abrir o painel

Acesse pelo navegador:

**`https://sirius-web-frontend-tau.vercel.app`**

---

### Passo 2 — Fazer login

1. Digite seu **e-mail** e **senha**
2. Clique em **Entrar**

**Credenciais:** peça ao administrador do sistema o e-mail e senha do seu usuário.

> O login de **Super-admin** usa a mesma tela, mas o acesso é diferente: em vez do painel principal, ele cai direto no painel administrativo (`admin.html`), sem passar pela seleção de empresa do Passo 3. É usado para criar/gerenciar empresas e usuários (ver `docs/manual-configuracao-cliente.md`), não para operar produtos/pedidos/clientes do dia a dia.

---

### Passo 3 — Selecionar a empresa

Se o seu usuário tiver acesso a mais de uma empresa, uma tela de seleção aparecerá. Clique na empresa desejada.

> Selecione a empresa que o administrador indicou.

---

### Passo 4 — Navegar pelo sistema

Após selecionar a empresa, você verá o **painel principal** com o menu lateral à esquerda.

---

## Parte 3 — O que cada perfil pode fazer

### Perfil Dono

Acesso completo ao sistema:

- Vê dados de **todas as lojas** ao mesmo tempo
- Pode filtrar por loja usando o seletor no topo da página
- Acessa: Produtos, Clientes, Pedidos, **Faturamento**, **Financeiro**, **Auditoria**, **Usuários** e **Configurações**
- Pode criar, editar e gerenciar registros e usuários
- Pode criar usuários com perfil **Gerente** ou **Vendedor**
- Visualiza relatórios e gráficos de faturamento e fluxo de caixa

### Perfil Gerente

Acesso de gestão, limitado à loja vinculada:

- Vê apenas dados da **sua loja**
- Acessa: Produtos, Clientes, Pedidos, **Faturamento**, **Financeiro**, **Auditoria** e **Usuários**
- Pode criar e editar registros — novos clientes são automaticamente atribuídos à sua loja
- Pode criar novos usuários, mas apenas com perfil **Vendedor**
- **Não acessa** Configurações

### Perfil Vendedor

Acesso operacional restrito:

- Vê apenas dados da **sua loja**
- Vê apenas registros **ativos** (produtos e clientes inativos ficam ocultos)
- Acessa: Produtos, Clientes e Pedidos
- **Não acessa** Faturamento, Financeiro, Auditoria, Usuários nem Configurações

---

## Parte 4 — Principais telas

### Produtos / Clientes

- Use a **barra de busca** para encontrar registros
- Clique em uma linha para **editar** o registro
- Use os botões de filtro (Ativos / Inativos / Todos) para exibir apenas o necessário *(não disponível para Vendedor)*
- **Exportar CSV:** baixa todos os registros em planilha
- **Imprimir:** abre janela de impressão formatada

### Pedidos

- Filtre por período usando os campos **Data início** e **Data fim**
- Clique em um pedido para ver os **itens** e as **formas de pagamento**

**Ao criar ou editar um pedido**, os campos disponíveis incluem:

| Campo | Descrição |
|---|---|
| Cliente | Busca por ID, nome, CPF ou CNPJ |
| Vendedor | Preenchido automaticamente se o usuário for vendedor; editável para gerente e dono |
| Condição de Pagamento | Define como o pedido será parcelado |
| Desconto (%) | Percentual de desconto aplicado ao subtotal |
| Frete (R$) | Valor do frete em reais |
| **Modalidade de Frete** | Tipo de frete conforme tabela abaixo |
| **Outras Despesas (R$)** | Despesas adicionais somadas ao total do pedido |
| CEP de Entrega | Preenchimento automático de endereço via CEP |

**Modalidade de Frete — significado de cada opção:**

| Código | Significado |
|---|---|
| Em branco | Sem frete ou não informado |
| E — CIF | Frete por conta do **emitente** (quem vende paga o frete) |
| D — FOB | Frete por conta do **destinatário** (quem compra paga o frete) |
| T | Frete contratado por terceiros |
| R | Transporte próprio — custo do remetente |
| P | Transporte próprio — custo do destinatário |
| S | Sem ocorrência de frete |

> O sistema preenche automaticamente a modalidade padrão configurada para a empresa, mas o usuário pode alterá-la manualmente.

### Faturamento *(Gerente e Dono)*

- Selecione o **ano** e opcionalmente o **mês** nos filtros do topo
- Visualize 5 gráficos:
  - **Por Filial** — faturamento de cada loja
  - **Evolução Mensal** — crescimento ao longo do ano
  - **Top 10 Produtos** — produtos que mais venderam
  - **Pedidos por Status** — proporção de pedidos realizados, pendentes e cancelados
  - **Por Vendedor** — desempenho de cada vendedor
- Clique em **Imprimir** para gerar um relatório para impressão

### Financeiro *(Gerente e Dono)*

- Gerencie **Contas a Receber** e **Contas a Pagar** com filtros por status, período e busca por nome/descrição
- Crie, edite e exclua lançamentos — status disponíveis: *pendente*, *recebido/pago* e *cancelado*
- Visualize o **Fluxo de Caixa** do mês: gráfico de barras com entradas, saídas e saldo acumulado por dia
- Filtros por loja disponíveis para o perfil Dono

### Auditoria *(Gerente e Dono)*

- Mostra todas as alterações feitas no sistema (quem criou, editou ou excluiu o quê e quando)
- Filtre por tabela, tipo de operação ou período
- Clique em **Ver dados** para ver o detalhe do registro alterado — em edições e exclusões, o sistema exibe também o **valor anterior** de cada campo para facilitar comparação

### Usuários *(Gerente e Dono)*

- Lista todos os usuários cadastrados
- Permite ativar ou desativar o acesso de um usuário
- **Dono** pode alterar o perfil de qualquer usuário (exceto outros donos) e a loja vinculada
- **Gerente** pode criar novos usuários, mas apenas com perfil Vendedor

### Configurações *(somente Dono)*

A tela de Configurações possui atualmente uma opção disponível:

| Configuração | Descrição |
|---|---|
| **Filtro de Clientes por Filial** | Define se cada filial vê apenas os clientes vinculados a ela ou todos os clientes cadastrados no sistema |

> Outras configurações do sistema (como controle de estoque negativo e modalidade de frete padrão) são definidas diretamente no software da filial (Firebird/Sirius) e sincronizadas automaticamente — não precisam ser ajustadas aqui.

---

## Parte 5 — Dúvidas frequentes

**O painel não mostra dados novos.**
Verifique se o `client.exe` está rodando (ícone na bandeja). Dados novos chegam a cada 30 segundos.

**Esqueci minha senha.**
Entre em contato com o responsável pelo sistema para que ele redefina sua senha.

**Fiz login mas não vejo a empresa.**
Peça ao administrador para verificar se seu usuário está vinculado à empresa correta.

**Após atualização do sistema os gráficos de faturamento não aparecem.**
Faça **logout** (botão "Sair" no rodapé do menu) e **login novamente**. Isso atualiza as permissões.

**O client.exe parou de sincronizar.**
Abra a bandeja do sistema, clique com o botão direito no ícone do Sirius e escolha **Abrir Console** para ver o que aconteceu.

---

*Sirius Web — Sistema de Gestão Multi-Filial*


---

*Página migrada de `docs/guia-de-testes.md`. Token de sincronização, URL do servidor e credenciais de teste foram substituídos por placeholders — esta wiki é pública.*
