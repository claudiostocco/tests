Segue o rascunho do `prd.md`. Antes de fechar, dois alertas de analista que já deixei registrados no documento: (1) **GET com body** funciona em muitos clientes, mas contraria a semântica do HTTP (RFC 9110) e pode ser descartado por proxies/cache — recomendo manter o GET conforme pedido **e** expor um `POST /query/search` equivalente como alternativa; (2) como o endpoint é genérico, **segurança e governança** (whitelist de recursos, `where` obrigatório em PUT/DELETE, limites e auditoria) precisam ser requisitos de primeira classe, não detalhes.

Copie tudo entre as linhas para o arquivo:

---

# PRD — Query API (Acesso a Dados via Payloads JSON Declarativos)

| Campo | Valor |
|---|---|
| **Documento** | prd.md |
| **Versão** | 0.1 — rascunho para revisão |
| **Status** | Em elaboração (decisões pendentes na Seção 15) |
| **Produto** | Query API (nome provisório) |

---

## 1. Visão geral do produto

**Definição:** serviço REST que expõe operações de leitura e escrita em um banco de dados por meio de **um endpoint único de execução (`/query`)** e payloads JSON declarativos. O cliente descreve *o quê* (recurso, campos, condições, dados) e a API valida, autoriza, traduz para a operação no banco e audita.

**Problema que resolve:** criar e manter endpoints CRUD dedicados para cada entidade é repetitivo, atrasa o desenvolvimento de telas/integrações e espalha regras de acesso a dados pelo backend. A cada tela nova, é preciso alterar o servidor.

**Proposta de valor:**
- Contrato único e estável: novos recursos/telas não exigem novos endpoints.
- Controle centralizado de permissão, validação, limite e auditoria em um só lugar.
- Nenhum SQL textual trafega ou é aceito — menor superfície de ataque.
- Descoberta de dados via catálogo (`/metadata`), permitindo que clientes montem consultas dinâmicas com segurança.

**Não objetivos (fora de escopo):**
- Não é uma interface SQL aberta (nunca aceitar SQL textual, DDL ou comandos administrativos).
- Não substitui ferramentas de BI, ETL ou administração de banco de dados.
- Não executa lógica de negócio complexa/cadeias de eventos — é uma camada de acesso a dados.

---

## 2. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica alvo |
|---|---|---|
| O1 | Reduzir tempo de criação de telas/integrações | Novo recurso disponível para consumo em ≤ 1 dia (registro de metadado, sem deploy) |
| O2 | Consolidar acesso a dados em contrato único | ≥ 70% das operações CRUD dos consumidores via `/query` em 6 meses |
| O3 | Garantir confiança | Erros 5xx < 0,5%; p95 leitura < 300 ms; p95 escrita < 500 ms |
| O4 | Governança e rastreabilidade | 100% das operações de escrita auditadas com autor, payload e resultado |

---

## 3. Usuários e personas

| Persona | Descrição | Necessidade principal |
|---|---|---|
| P1 — Desenvolvedor(a) front-end/mobile | Consome a API para construir telas | Consultar/inserir/alterar dados sem esperar endpoint novo no backend |
| P2 — Integrador(a)/parceiro(a) | Sistema externo que integra via API | Contrato documentado, autenticação por chave, comportamento previsível de erros |
| P3 — Analista/QA | Valida dados, monta cenários de teste | Consultas flexíveis com filtros, paginação e contagem |
| P4 — Administrador/Ops & Segurança | Governança da API | Controlar quais recursos são expostos, quem acessa o quê, auditar escritas |

---

## 4. Escopo

### 4.1 Escopo do MVP
- Endpoint `/query` com métodos **GET (leitura), POST (inserção), PUT (atualização) e DELETE (exclusão condicional)** — todos recebendo body JSON.
- Endpoints base: `/auth`, `/metadata`, `/health`, `/ready`, `/version`, `/openapi.json`.
- Modelo de permissões por recurso e por ação (ler/inserir/alterar/excluir).
- Validação estrita contra catálogo de metadados; formato de erro padronizado; auditoria de escritas; rate limiting.

### 4.2 Fora do MVP (fases futuras)
- Joins entre recursos, agregações e agrupamento; operações em lote com transação (`/query/batch`); upsert; locks otimistas; cache de leitura; exportação; webhooks/assinaturas.

---

## 5. Visão geral dos recursos (endpoints)

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| POST | `/auth/login` | Autentica e emite token de acesso + refresh token | Não |
| POST | `/auth/refresh` | Renova o token de acesso | Refresh token |
| POST | `/auth/logout` | Revoga o token atual | Sim |
| GET | `/auth/me` | Retorna identidade, papéis e permissões do chamante | Sim |
| **GET** | **`/query`** | **Leitura: body JSON com schema da consulta (recurso, campos, filtros, ordenação, paginação)** | Sim |
| **POST** | **`/query`** | **Inserção: body JSON com recurso e dados (1 ou N registros)** | Sim |
| **PUT** | **`/query`** | **Atualização: body JSON com recurso, dados e condições (`where`)** | Sim |
| **DELETE** | **`/query`** | **Exclusão: body JSON com recurso e condições de deleção** | Sim |
| POST | `/query/search` | Alternativa de leitura com payload idêntico ao `GET /query` (compatibilidade HTTP) | Sim |
| GET | `/metadata` | Lista recursos expostos e suas capacidades | Sim |
| GET | `/metadata/{recurso}` | Detalha campos, tipos, chave primária, campos legíveis/editáveis por papel | Sim |
| GET | `/health` | Liveness (serviço no ar) | Não |
| GET | `/ready` | Readiness (dependências ok) | Não |
| GET | `/version` | Versão da API/build — detecção de quebra de contrato | Não |
| GET | `/openapi.json` | Contrato OpenAPI vivo (documentação) | Não |
| POST | `/query/batch` | *(Fase 2)* Múltiplas operações em transação all-or-nothing | Sim |
| GET | `/audit` | *(Fase 2/3)* Consulta administrativa ao histórico de escritas | Sim (admin) |

---

## 6. Requisitos funcionais

Legenda de prioridade: **(M)** essencial no MVP · **(S)** importante · **(C)** poderá ficar para depois.

### 6.1 Contrato comum a todos os endpoints

- **RF-COM-01 (M)** — Todas as requisições e respostas usam JSON (`Content-Type: application/json`).
- **RF-COM-02 (M)** — Corpo inválido/malformado retorna `400` com erro padronizado, sem executar operação.
- **RF-COM-03 (M)** — Formato único de erro (inspirado em RFC 7807): `type`, `title`, `status`, `code`, `detail`, `requestId` e lista `errors[]` com campo e motivo. Ver Seção 9.
- **RF-COM-04 (M)** — Toda resposta inclui `requestId` (corpo e header) para rastreio ponta a ponta.
- **RF-COM-05 (S)** — `POST /query` aceita header `Idempotency-Key` para reexecução segura em caso de retry.
- **RF-COM-06 (M)** — Campos e recursos **desconhecidos ou não expostos** são rejeitados com `400/404` (fail-fast, nunca ignorados silenciosamente).
- **RF-COM-07 (S)** — Versionamento por caminho (`/v1/query`...) com política de compatibilidade retroativa e deprecação comunicada via `/version`.

### 6.2 GET `/query` — Leitura

- **RF-GET-01 (M)** — Aceita body JSON com o schema da consulta, contendo no mínimo: `from` (recurso, obrigatório), `select`, `where`, `orderBy`, `limit`, `offset`.
- **RF-GET-02 (M)** — Campos opcionais do schema: `distinct`, `count` (retorna total além da página), `select` com alias.
- **RF-GET-03 (M)** — Operadores de filtro suportados: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `notIn`, `like`, `ilike`, `between`, `isNull`, `isNotNull`; combinadores `and`/`or` aninháveis.
- **RF-GET-04 (M)** — Paginação obrigatória: `limit` padrão 50, máximo configurável (proposta: 500); `offset` para navegação.
- **RF-GET-05 (M)** — Resposta `200` com envelope: `data[]`, `pagination { total, limit, offset }` e `meta { requestId, elapsedMs }`.
- **RF-GET-06 (M)** — Todo campo/recurso citado é validado contra `/metadata`; campo fora da whitelist de leitura do papel do chamante retorna `403`.
- **RF-GET-07 (S)** — Ordenação múltipla com direção (`asc`/`desc`) por campo.
- **RF-GET-08 (S)** — Consulta que exceder limite de linhas ou tempo de execução retorna erro específico (`422 LIMIT_EXCEEDED` / `504 QUERY_TIMEOUT`), nunca resultado parcial silencioso.
- **RF-GET-09 (M)** — **Compatibilidade HTTP:** além do `GET` com body, expor `POST /query/search` com payload idêntico, para clientes/proxies que descartam body em GET. (Ver Risco R1 e Pergunta Q1.)
- **RF-GET-10 (C)** — Agregações (`count`, `sum`, `avg`, `min`, `max`) e `groupBy`/`having`.
- **RF-GET-11 (C)** — Joins entre recursos (`join: [{ to, type, on }]`) validados pelo catálogo de relacionamentos.

### 6.3 POST `/query` — Inserção

- **RF-POST-01 (M)** — Body: `insert` (recurso), `data` (objeto único **ou** array para inserção em lote) e `returning` (campos a retornar, ex.: chave gerada).
- **RF-POST-02 (M)** — Resposta `201` com `data[]` (registros criados, incluindo campos gerados como `id`, `criado_em`) e `insertedCount`.
- **RF-POST-03 (M)** — Validação contra metadados: campos obrigatórios ausentes, tipos incompatíveis, campos não editáveis e desconhecidos → `400` com detalhe por campo.
- **RF-POST-04 (M)** — Lote limitado (proposta: 1.000 registros por chamada); acima disso, `413/422`.
- **RF-POST-05 (S)** — Em lote, comportamento atômico configurável: tudo-ou-nada (padrão) ou `onError: "skip"`.
- **RF-POST-06 (S)** — Violação de unicidade retorna `409` identificando o campo conflitante.

### 6.4 PUT `/query` — Atualização

- **RF-PUT-01 (M)** — Body: `update` (recurso), `data` (apenas campos a alterar), `where` (**obrigatório**) e `returning` (opcional).
- **RF-PUT-02 (M)** — **Sem `where`, a operação é rejeitada com `400`** (proteção contra atualização em massa acidental). Alteração de todos os registros só via procedimento administrativo.
- **RF-PUT-03 (M)** — Resposta `200` com `updatedCount` e, se solicitado, `data[]` com os registros pós-atualização.
- **RF-PUT-04 (M)** — `where` sem correspondência retorna `200` com `updatedCount: 0` (idempotente) — não erro.
- **RF-PUT-05 (S)** — Campos não editáveis (ex.: `criado_em`) rejeitados no `data`.
- **RF-PUT-06 (S)** — Upsert opcional via `upsert: true` (atualiza se existir, insere se não) — validar duplicidade de contrato com POST.
- **RF-PUT-07 (C)** — Concorrência otimista: campo `version` no recurso; divergência retorna `409 CONFLICT`.

### 6.5 DELETE `/query` — Exclusão

- **RF-DEL-01 (M)** — Body: `delete` (recurso) e `where` (**obrigatório**) com as condições de deleção.
- **RF-DEL-02 (M)** — **Sem `where`, a operação é rejeitada com `400`** (proteção contra deleção em massa).
- **RF-DEL-03 (M)** — Resposta `200` com `deletedCount`.
- **RF-DEL-04 (M)** — Limite de linhas por chamada (proposta: 5.000); excedido, retorna `422 LIMIT_EXCEEDED` sem executar, orientando fracionar.
- **RF-DEL-05 (S)** — Soft delete configurável por recurso (`deleted_at`): se ativo, resposta indica `softDeletedCount` e registros permanecem filtrados por padrão nas leituras.
- **RF-DEL-06 (M)** — Toda deleção gera registro de auditoria (autor, condições, quantidade, timestamp).

### 6.6 `/auth` — Autenticação e identidade

- **RF-AUTH-01 (M)** — `POST /auth/login` valida credenciais e retorna `accessToken` (curta duração) + `refreshToken`.
- **RF-AUTH-02 (M)** — Tokens carregam identidade, papéis e escopos por ação: `query:read`, `query:insert`, `query:update`, `query:delete`, `metadata:read`, `admin`.
- **RF-AUTH-03 (M)** — `POST /auth/refresh` renova o access token; `POST /auth/logout` revoga.
- **RF-AUTH-04 (M)** — `GET /auth/me` retorna identidade, papéis e lista de recursos/ações permitidos (útil para o cliente montar payloads).
- **RF-AUTH-05 (M)** — Proteção do login: rate limiting e bloqueio temporário após tentativas repetidas.
- **RF-AUTH-06 (S)** — Suporte a chave de API para integrações sistema-a-sistema, com escopos restritos.

### 6.7 `/metadata` — Catálogo e descoberta

- **RF-META-01 (M)** — `GET /metadata` lista recursos expostos, ações disponíveis e limites aplicáveis.
- **RF-META-02 (M)** — `GET /metadata/{recurso}` detalha: campos, tipos, obrigatórios, chave primária, únicos, somente leitura, relacionamentos e permissões do papel chamante (o que pode ler/escrever).
- **RF-META-03 (S)** — Catálogo é a fonte única de validação: nenhuma operação é aceita fora do que o catálogo declara.
- **RF-META-04 (S)** — Registro/atualização de recursos no catálogo sem novo deploy da API (meta O1).

### 6.8 Infraestrutura de contrato e operação

- **RF-OPS-01 (M)** — `GET /health` (liveness) e `GET /ready` (readiness, checando dependências) sem autenticação.
- **RF-OPS-02 (M)** — `GET /version` retorna versão da API, build e versão do contrato — clientes podem detectar mudanças incompatíveis.
- **RF-OPS-03 (M)** — `GET /openapi.json` expõe o contrato completo e atualizado (documentação viva).
- **RF-OPS-04 (C)** — `POST /query/batch`: array de operações executadas em transação única, all-or-nothing, com resultado por operação.

---

## 7. Referência rápida de payloads

**GET `/query` — leitura**
```json
{
  "from": "clientes",
  "select": ["id", "nome", "email", "criado_em"],
  "where": {
    "and": [
      { "field": "ativo", "op": "eq", "value": true },
      { "field": "criado_em", "op": "gte", "value": "2025-01-01" },
      { "or": [
        { "field": "uf", "op": "in", "value": ["SP", "RJ"] },
        { "field": "nome", "op": "ilike", "value": "%silva%" }
      ]}
    ]
  },
  "orderBy": [{ "field": "criado_em", "dir": "desc" }],
  "limit": 50,
  "offset": 0,
  "count": true
}
```

**POST `/query` — inserção**
```json
{
  "insert": "clientes",
  "data": { "nome": "Maria Silva", "email": "maria@exemplo.com", "uf": "SP" },
  "returning": ["id", "criado_em"]
}
```

**PUT `/query` — atualização**
```json
{
  "update": "clientes",
  "data": { "email": "novo@exemplo.com" },
  "where": { "field": "id", "op": "eq", "value": 42 },
  "returning": ["id", "email"]
}
```

**DELETE `/query` — exclusão**
```json
{
  "delete": "clientes",
  "where": { "field": "ativo", "op": "eq", "value": false }
}
```

**Resposta de leitura (envelope)**
```json
{
  "data": [ { "id": 42, "nome": "Maria Silva", "email": "maria@exemplo.com" } ],
  "pagination": { "total": 238, "limit": 50, "offset": 0 },
  "meta": { "requestId": "b7d2-...", "elapsedMs": 12 }
}
```

---

## 8. Regras de negócio transversais

| ID | Regra |
|---|---|
| BR-01 | Só operam recursos **registrados no catálogo** (whitelist); nunca acesso arbitrário ao banco. |
| BR-02 | PUT e DELETE **exigem `where`**; PUT/DELETE sem condição = `400`. |
| BR-03 | Nenhum SQL textual é aceito em nenhum campo do payload. |
| BR-04 | Campos desconhecidos, não expostos ou sem permissão rejeitam a operação (fail-fast). |
| BR-05 | Permissões por recurso **e** por ação (ler/inserir/alterar/excluir), podendo restringir colunas (ex.: papel X lê `clientes` mas não `salario`). |
| BR-06 | Limites numéricos configuráveis: `limit` máximo de leitura, tamanho de lote de escrita, máximo de linhas por DELETE, profundidade máxima de condições aninhadas, timeout de execução. |
| BR-07 | Operações de escrita são auditadas de forma imutável: quem, quando, recurso, payload, resultado e `requestId`. |
| BR-08 | Leitura respeita paginação; nunca retorna dataset ilimitado. |
| BR-09 | Erros nunca expõem detalhes internos do banco (nomes técnicos, mensagens nativas). |

---

## 9. Catálogo de erros

| HTTP | `code` | Situação |
|---|---|---|
| 400 | `MALFORMED_JSON` | Body não é JSON válido |
| 400 | `VALIDATION_ERROR` | Campo desconhecido, tipo inválido, obrigatório ausente, operador não suportado |
| 400 | `MISSING_CONDITION` | PUT/DELETE sem `where` |
| 401 | `UNAUTHENTICATED` | Token ausente, inválido ou expirado |
| 403 | `FORBIDDEN` | Sem permissão para o recurso, ação ou coluna |
| 404 | `RESOURCE_NOT_FOUND` | Recurso não exposto no catálogo |
| 409 | `CONFLICT` | Violação de unicidade ou concorrência otimista |
| 413 | `PAYLOAD_TOO_LARGE` | Body ou lote acima do limite |
| 422 | `LIMIT_EXCEEDED` | Quantidade de linhas/complexidade acima do permitido |
| 422 | `BUSINESS_RULE_VIOLATION` | Violação de regra declarada no metadado |
| 429 | `RATE_LIMITED` | Cota de requisições excedida |
| 500 | `INTERNAL_ERROR` | Falha não tratada (sem detalhes internos no corpo) |
| 504 | `QUERY_TIMEOUT` | Consulta excedeu o tempo máximo |

---

## 10. Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF-SEC-01 | Autenticação obrigatória em todos os endpoints, exceto `/health`, `/ready`, `/version` e `/openapi.json`. |
| RNF-SEC-02 | Payloads são traduzidos para comandos **parametrizados**; estruturalmente impossível injetar SQL via valores de filtro/dados. |
| RNF-SEC-03 | Transporte sempre cifrado (TLS); credenciais nunca em logs. |
| RNF-SEC-04 | Rate limiting por identidade/chave, com cotas distintas por perfil (ex.: integrador vs. usuário interno). |
| RNF-SEC-05 | Dados pessoais/sensíveis marcados no metadado e mascarados automaticamente para papéis sem permissão; acesso a eles é auditado (LGPD). |
| RNF-PERF-01 | p95: leitura simples < 300 ms; escrita < 500 ms (cargas de referência a definir). |
| RNF-PERF-02 | Consultas com custo acima do orçamento de execução são abortadas com `504/422`, protegendo o banco. |
| RNF-AVL-01 | Disponibilidade alvo 99,5% mensal; degradação de `/ready` impede roteamento de tráfego. |
| RNF-OBS-01 | Métricas por endpoint/método (volume, latência, erros), logs estruturados com `requestId` e alertas para picos de erro, timeout e deleções em volume. |
| RNF-COMP-01 | Compatibilidade retroativa dentro de uma versão maior; quebras exigem nova versão e período de deprecação sinalizado em `/version`. |
| RNF-DOC-01 | Contrato OpenAPI sempre sincronizado com o comportamento real. |

---

## 11. Segurança e governança (destaque de produto)

Por centralizar o acesso a dados em um endpoint genérico, este produto eleva o risco de abuso — os controles abaixo são requisitos, não opções:

| Ameaça | Controle correspondente |
|---|---|
| Exfiltração de dados em massa | Paginação obrigatória + limite de linhas + rate limit + permissão por coluna + mascaramento de PII |
| Deleção/atualização em massa acidental ou maliciosa | `where` obrigatório (BR-02) + limite de linhas por operação + auditoria imutável |
| Injeção de código/SQL | Payload estritamente declarativo + tradução parametrizada + rejeição de campos desconhecidos |
| Escalação de acesso | Catálogo como única fonte de verdade + escopos por ação no token + verificação por requisição |
| Queries custosas derrubando o banco | Timeout + limites de complexidade/profundidade + quotas por perfil |

---

## 12. Premissas e dependências

- Existe (ou será criado) um **catálogo de metadados** governado pelo time responsável pela API, com processo de revisão para expor novos recursos.
- Existe um **provedor de identidade** para emitir/validar credenciais (interno ou externo — ver Q3).
- O banco alvo do MVP é relacional; o contrato declarativo é agnóstico ao dialeto (a tradução é responsabilidade interna do serviço).
- Consumidores têm acesso ao `/metadata` para construir payloads corretos.

---

## 13. Roadmap sugerido

| Fase | Entregas |
|---|---|
| **Fase 1 — MVP** | `/auth` completo; `/query` GET/POST/PUT/DELETE; `/query/search`; `/metadata`; `/health`, `/ready`, `/version`, `/openapi.json`; catálogo de erros; permissões; auditoria; rate limiting |
| **Fase 2** | `/query/batch` transacional; agregações e `groupBy`; joins entre recursos; upsert; locks otimistas; soft delete configurável por recurso; `/audit` consultável |
| **Fase 3** | Cache de leitura; webhooks/assinaturas de mudanças; exportação; sandbox e portal de chaves para parceiros externos |

---

## 14. Riscos de produto

| ID | Risco | Impacto | Mitigação |
|---|---|---|---|
| R1 | `GET` com body pode ser descartado por proxies, CDNs, caches e alguns clientes HTTP | Perda silenciosa de filtros; resultados errados | Manter `POST /query/search` equivalente (RF-GET-09); documentar restrição |
| R2 | Endpoint genérico se tornar vetor de vazamento de dados | Alto (jurídico/reputacional) | Whitelist + RBAC por coluna + limites + auditoria (Seção 11) |
| R3 | Clientes acoplados ao modelo de dados; mudanças de schema quebram integrações | Médio | Versionamento de recursos no catálogo + política de deprecação + `/version` |
| R4 | Uso como "banco de dados remoto" com lógica de negócio espalhada nos clientes | Médio | Diretrizes de uso; validações no metadado; evolução para regras declarativas |
| R5 | Consultas ad hoc custosas degradando o ambiente | Alto | Timeout, limites de complexidade, quotas, cache (Fase 3) |

---

## 15. Perguntas abertas (decisões pendentes)

| ID | Pergunta | Recomendação |
|---|---|---|
| Q1 | Manter `GET /query` com body **e** adicionar `POST /query/search`? | Sim — cobre compatibilidade HTTP (R1) |
| Q2 | Banco(s) alvo no MVP: apenas relacional? | Sim, um relacional; expandir depois |
| Q3 | Autenticação: JWT próprio, OIDC/OAuth2 externo ou chaves de API? | OIDC para usuários + API key para serviços |
| Q4 | Multi-tenant? Isolamento por claim no token (row-level security)? | Sim, se houver mais de um cliente/organização |
| Q5 | `PUT` parcial (só campos enviados) ou total? Suporte a `upsert` no MVP? | Parcial; upsert na Fase 2 |
| Q6 | Soft delete padrão ou por recurso? | Configurável por recurso |
| Q7 | Joins e agregações no MVP? | Não — Fase 2 |
| Q8 | Quem e como se registra um recurso novo no catálogo? | Registro versionado com revisão (meta O1) |
| Q9 | Valores dos limites: `limit` máximo, lote máximo, DELETE máximo, timeout? | Proposta: 500 / 1.000 / 5.000 / 10 s — confirmar |
| Q10 | Consumidores: apenas internos ou também externos/parceiros? | Define portal de chaves e sandbox (Fase 3) |
| Q11 | Versionamento por caminho (`/v1/...`) ou header? | Caminho |
| Q12 | Auditoria precisa ser consultável via API (`GET /audit`) já no MVP? | Não — Fase 2/3 |

---

**Perguntas prioritárias pra você** — as que mais mudam o desenho dos requisitos, na minha visão: **Q1** (GET com body + fallback POST), **Q2** (banco alvo), **Q3** (modelo de autenticação), **Q4** (multi-tenant) e **Q9** (limites). Se me responder essas, eu ajusto o PRD e, na sequência, posso detalhar os schemas JSON completos de cada payload (contrato no formato OpenAPI) como próximo artefato.