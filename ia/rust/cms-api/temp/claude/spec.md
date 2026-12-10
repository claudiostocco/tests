# SPEC — cmsapi

| Campo | Valor |
|---|---|
| Produto | cmsapi |
| Versão do documento | 0.1 (rascunho para análise) |
| Data | 2026-12-10 |
| Documento de origem | `prd.md` |
| Status | Em análise. Sem implementação nesta etapa |

> **Convenções**
> - **[ASSUMIDO]**: premissa a confirmar. As referências `Q-xx` apontam para as questões em aberto do `prd.md` (seção 12).
> - **[PROPOSTA]**: sugestão fora do pedido original.
> - **[VALIDAR]**: afirmação técnica que depende de prova de conceito (PoC) ou da versão do SGBD.
> - Este documento descreve contratos, responsabilidades e decisões. **Não contém implementação.**

---

## 1. Escopo e objetivo

Especificar a arquitetura, os contratos HTTP, a abstração de banco de dados, a segurança e a estratégia de testes da v1 do **cmsapi**, conforme os requisitos RF-01 a RF-14 e RNF-01 a RNF-11 do PRD.

## 2. Decisões de arquitetura (resumo)

Cada decisão deve virar um ADR em `docs/adr/` antes da implementação.

| ADR | Decisão | Estado |
|---|---|---|
| ADR-001 | Linguagem e framework: Rust, Tokio, Axum | Proposta (Q-01) |
| ADR-002 | Estratégia de validação do SQL dinâmico: parser com AST e lista permitida, ou validador por tokens | Proposta (Q-02), **depende de PoC** |
| ADR-003 | Abstração de banco: portas no domínio + driver e dialeto por SGBD | Proposta |
| ADR-004 | Pools de conexão por cliente/filial, com limites e expiração | Proposta |
| ADR-005 | JWT: algoritmo, claims e validade | Proposta (Q-06) |
| ADR-006 | Execução de drivers síncronos (Firebird/Oracle) em pool de threads dedicado | Proposta, **depende de PoC** |
| ADR-007 | Formato de erros e catálogo de códigos | Proposta (seção 6.7) |
| ADR-008 | Origem única da versão da aplicação | Proposta (seção 6.3) |

## 3. Stack proposta **[ASSUMIDO]** (Q-01)

| Necessidade | Escolha proposta | Observação |
|---|---|---|
| Linguagem | Rust (edição estável mais recente) | Alto desempenho, sem coletor de lixo, segurança de memória |
| Runtime assíncrono | Tokio | |
| HTTP | Axum + Tower (timeouts, limites de corpo, compressão, rastreamento) | |
| Serialização | serde / serde_json | |
| JWT | biblioteca de JWT com algoritmo fixado na validação | `alg` nunca vindo do token |
| Parser SQL | candidata: `sqlparser` | Sem dialeto Firebird nativo **[VALIDAR]**. Ver ADR-002 |
| PostgreSQL | candidatas: `tokio-postgres` + pool, ou `sqlx` | **[VALIDAR]** |
| Firebird | candidata: `rsfbclient` | Cliente majoritariamente síncrono; pode exigir biblioteca nativa `fbclient` **[VALIDAR]** |
| Oracle (futuro) | candidata: crate `oracle` | Exige bibliotecas cliente da Oracle; síncrono |
| MySQL (futuro) | candidatas: `mysql_async` ou `sqlx` | |
| Logs/metrics/traces | `tracing`, `metrics`/Prometheus, OpenTelemetry | |
| Testes de integração | `testcontainers` | PostgreSQL e Firebird em contêiner |
| Carga | k6 ou equivalente | |

**Risco principal da stack:** a maturidade do driver Firebird. Por isso a PoC de Firebird (conexão, pool, `RETURNING`, `UPDATE OR INSERT`, tratamento de erros, charset) é a **primeira tarefa técnica** do plano.

## 4. Arquitetura (Clean Architecture)

### 4.1 Camadas e regra de dependência

```
        ┌─────────────────────────────────────────────┐
        │  bin/cmsapi  (composition root: config, DI) │
        └───────────────┬─────────────────────────────┘
                        │ conhece todos
   ┌────────────┐   ┌───▼──────────┐   ┌───────────────────────────┐
   │  http      │──►│ application  │──►│ domain                    │
   │ (Axum,     │   │ (casos de    │   │ (entidades, objetos de    │
   │  DTOs)     │   │  uso)        │   │  valor, erros, PORTAS)    │
   └────────────┘   └──────────────┘   └────────────▲──────────────┘
                                                    │ implementa
                        ┌───────────────────────────┴───────────────┐
                        │ infrastructure: db-core, db-firebird,      │
                        │ db-postgres, auth-jwt, credenciais...      │
                        └───────────────────────────────────────────┘
```

Regras:

1. Dependências apontam **sempre para dentro**: `http → application → domain` e `infrastructure → domain`.
2. `domain` não depende de nenhuma biblioteca de framework, banco ou HTTP.
3. `application` conhece apenas `domain` (portas). Nunca importa drivers ou Axum.
4. Somente o *composition root* conhece implementações concretas e liga tudo.
5. A regra é verificada automaticamente na CI (ver seção 11.6).

### 4.2 Estrutura de workspace proposta

```
cmsapi/
├── Cargo.toml                  # workspace; versão única em [workspace.package]
├── crates/
│   ├── cmsapi-domain/          # entidades, objetos de valor, erros, portas
│   ├── cmsapi-application/     # casos de uso
│   ├── cmsapi-http/            # rotas, DTOs, middleware, mapeamento de erros
│   ├── cmsapi-db-core/         # abstração comum: dialeto, validação SQL, pools
│   ├── cmsapi-db-firebird/     # driver + dialeto Firebird
│   ├── cmsapi-db-postgres/     # driver + dialeto PostgreSQL
│   ├── cmsapi-auth-jwt/        # emissão/validação JWT
│   └── cmsapi/                 # binário: config e injeção de dependências
├── tests/                      # testes de contrato e e2e (por driver)
├── docs/adr/                   # decisões de arquitetura
└── prd.md  spec.md  plan.md  AGENTS.md
```

Oracle e MySQL entrariam como `cmsapi-db-oracle` e `cmsapi-db-mysql`, sem alterar `domain` nem `application`.

### 4.3 Domínio

**Objetos de valor** (sempre válidos por construção):

| Objeto | Regra |
|---|---|
| `ClientId` | Texto não vazio (formato CNPJ não imposto, Q-20) |
| `Branch` (filial) | Inteiro positivo |
| `UserName` | Texto não vazio, tamanho máximo |
| `EntityName`, `Alias`, `FieldName` | Identificador seguro (letras, dígitos, `_`, `$`; opcionalmente qualificado `esquema.nome`) |
| `SqlExpression` | Fragmento já **validado** pela política da seção 7 |
| `Pagination` | `page ≥ 1`, `1 ≤ page_size ≤ máximo configurado` |
| `TenantContext` | `ClientId`, `Branch`, `UserName` e referência ao banco de trabalho |

**Modelos de comando/consulta:** `SelectQuery`, `InsertCommand` (com filhos), `UpdateCommand`, `CancelCommand`.

**Erros de domínio** (independentes de HTTP): tipados e mapeados para o catálogo da seção 6.7.

### 4.4 Portas (interfaces do domínio)

| Porta | Responsabilidade |
|---|---|
| `CredentialRepository` | Buscar credencial por `client_id` + `filial` no banco `credencial` e devolver chave e `CONNECTIONID` |
| `UserAuthenticator` | Validar `user`/`password` (Q-03) |
| `TokenService` | Emitir e validar JWT |
| `DatabaseGateway` | Executar consultas e comandos já construídos, em transação, contra o banco de trabalho de um `TenantContext` |
| `SqlDialect` | Gerar SQL e parâmetros para um SGBD (paginação, `RETURNING`, upsert, marcadores) |
| `SqlPolicy` | Validar e normalizar fragmentos SQL (seção 7) |
| `ConnectionRegistry` | Obter pool do tenant (cria, reaproveita, expira) |
| `Clock` / `AppInfo` | Hora atual e metadados da aplicação (nome, versão) |

### 4.5 Casos de uso (aplicação)

| Caso de uso | Entrada | Saída |
|---|---|---|
| `GetHomePage` | — | Nome e versão |
| `GetVersion` | — | Versão |
| `AuthenticateClient` | `client_id`, `client_key`, `filial`, `user`, `password` | Token JWT |
| `SelectRecords` | `TenantContext`, `SelectQuery` | Linhas e, se solicitado, paginação |
| `InsertRecords` | `TenantContext`, comando(s) | Linhas de `returning` e `affectedRows` |
| `UpdateRecords` | `TenantContext`, comando | Idem |
| `CancelRecords` | `TenantContext`, comando | Idem |

## 5. Abstração de banco de dados

### 5.1 Resolução do banco de trabalho

1. Na autenticação, `CredentialRepository` consulta `EMPRESACREDENCIAL` (banco `credencial`, Firebird) por `client_id` e `filial`.
2. A API compara `client_key` **em tempo constante**.
3. `CONNECTIONID` informa o banco de trabalho. O **esquema da URL** (ex.: `firebird://`, `postgres://`) seleciona o driver e o dialeto **[ASSUMIDO]** (Q-04).
4. O token **não** carrega a URL. A cada requisição `/query`, `ConnectionRegistry` resolve o pool a partir de `(client_id, filial)`, usando cache curto (TTL configurável) da credencial.
5. Mudança de `CONNECTIONID` ou falha de conexão invalida o cache e o pool daquele tenant.

### 5.2 Pools por tenant

| Parâmetro | Proposta |
|---|---|
| Chave do pool | `(client_id, filial)` + hash do `CONNECTIONID` |
| Tamanho máximo por tenant | Configurável (padrão baixo, ex.: 10) |
| Teto global de conexões | Configurável, para proteger o servidor e os bancos |
| Expiração por inatividade | Pool ocioso é fechado após período configurável |
| Limite de pools abertos | LRU: remove o menos usado ao atingir o teto |
| *Bulkhead* | Limite de requisições simultâneas por tenant, para evitar que um cliente lento esgote recursos |
| Verificação de conexão | Teste leve ao pegar da pool e reconexão com *backoff* limitado |

### 5.3 Execução e transações

- Toda requisição de escrita roda em **uma transação**; falha em qualquer parte (incluindo `children` e itens de lote) faz *rollback* de tudo **[ASSUMIDO]** (Q-09).
- `GET` roda em transação **somente leitura**.
- Drivers síncronos (Firebird, Oracle) executam em pool de threads **limitado**, com contrapressão: sem fila infinita, responder `503` quando saturado.
- Timeout por instrução (ver 5.6) e timeout total da requisição.

### 5.4 Dialetos e matriz de capacidades **[VALIDAR]**

| Capacidade | Firebird | PostgreSQL | Oracle | MySQL |
|---|---|---|---|---|
| Marcador de parâmetro | `?` | `$1, $2...` | `:1, :2...` | `?` |
| Paginação | `ROWS m TO n` (ou `OFFSET/FETCH` em 3.0+) | `LIMIT n OFFSET m` | `OFFSET m ROWS FETCH NEXT n ROWS ONLY` (12c+) | `LIMIT n OFFSET m` |
| `RETURNING` | Sim em `INSERT/UPDATE/DELETE`; multilinha depende da versão | Sim | `RETURNING ... INTO` (variáveis de saída) | Não nativo (emulação) |
| Upsert | `UPDATE OR INSERT ... MATCHING (...)` ou `MERGE` | `INSERT ... ON CONFLICT (...) DO UPDATE` (exige índice único nas colunas) | `MERGE` | `INSERT ... ON DUPLICATE KEY UPDATE` |
| Caixa de identificadores sem aspas | Maiúsculas | Minúsculas | Maiúsculas | Depende do SO/configuração |
| Aspas de identificador | `"` | `"` | `"` | `` ` `` |
| Boolean | Nativo a partir da 3.0 | Nativo | Nativo a partir da 23ai; antes, numérico | `TINYINT(1)` |
| Timeout de instrução | Nativo a partir da 4.0; antes, cancelamento pelo cliente | `statement_timeout` | Timeout de chamada no cliente | `max_execution_time` |

Observações de projeto:

- O nome `matching` do contrato corresponde diretamente ao `UPDATE OR INSERT ... MATCHING` do Firebird. Nos demais SGBDs, `matching` vira a chave de conflito (`ON CONFLICT`, `ON`, `ON DUPLICATE KEY`). No PostgreSQL, se não houver índice único nas colunas de `matching`, o dialeto precisa emular (atualizar e, se `affectedRows = 0`, inserir) dentro da mesma transação.
- Quando o SGBD não suporta `RETURNING` (ou a versão não suporta multilinha), o dialeto emula com consulta posterior dentro da mesma transação. A capacidade é declarada pelo dialeto; os casos de uso não conhecem a diferença.
- Identificadores `entity` e `alias` são validados por expressão regular e emitidos **sem aspas**, deixando cada SGBD aplicar sua regra de caixa.
- Literais de data `AAAA-MM-DDThh:mm:ss` são normalizados pelo dialeto (ex.: substituir `T` por espaço quando necessário) ou enviados como parâmetros tipados.

### 5.5 Mapeamento de tipos (JSON ↔ SGBD) **[ASSUMIDO]** (Q-14)

| Tipo SQL | JSON |
|---|---|
| Inteiros | número |
| `NUMERIC/DECIMAL` | texto (evita perda de precisão) |
| `FLOAT/DOUBLE` | número |
| `CHAR/VARCHAR/TEXT` | texto UTF-8 |
| `DATE` | `"AAAA-MM-DD"` |
| `TIMESTAMP` | `"AAAA-MM-DDThh:mm:ss"` (sem `Z` e sem fuso) |
| `TIME` | `"hh:mm:ss"` |
| `BOOLEAN` | `true`/`false` |
| `NULL` | `null` |
| `BLOB` | fora da v1 |

Nomes de colunas na resposta são normalizados para **minúsculas** (Firebird devolve em maiúsculas).

### 5.6 Mapeamento de erros de banco

Cada driver traduz o erro nativo para um erro de domínio tipado. Para PostgreSQL, por SQLSTATE:

| SQLSTATE | Erro de domínio |
|---|---|
| `23505` | `DB_PRIMARY_KEY_VIOLATION` se a constraint for PK; senão `DB_UNIQUE_VIOLATION` |
| `23503` | `DB_FOREIGN_KEY_VIOLATION` |
| `23502` | `DB_NOT_NULL_VIOLATION` |
| `23514` | `DB_CHECK_VIOLATION` |
| `40P01` | `DB_DEADLOCK` |
| `57014` | `DB_STATEMENT_TIMEOUT` |
| `42P01` | `ENTITY_NOT_FOUND` |
| `42703` | `DB_COLUMN_NOT_FOUND` |
| `42601` | `DB_SQL_SYNTAX_ERROR` |
| `42501` | `DB_PERMISSION_DENIED` |
| classe `08` | `DB_CONNECTION_FAILED` |

Para Firebird, o mapeamento usa os códigos GDS/SQLCODE; a tabela completa é um **entregável da PoC**. Para distinguir PK de unique, o driver consulta o catálogo (tipo da constraint pelo nome) e guarda o resultado em cache.

Mensagens de banco **não** são devolvidas cruas: `message` é uma frase controlada pela API; detalhes técnicos seguros vão em `details`; a mensagem original vai apenas para o log.

## 6. Contratos HTTP

### 6.1 Convenções gerais

- Corpo e respostas em `application/json; charset=utf-8` (exceto `/`, que devolve HTML).
- Autenticação: cabeçalho `Authorization: Bearer <jwt>`.
- Todas as respostas carregam `X-Request-Id` (gerado ou propagado).
- Campos desconhecidos no corpo: **rejeitados** com `REQUEST_VALIDATION_FAILED` (contrato estrito) **[ASSUMIDO]**.
- Campos opcionais não usados são omitidos (RN-06).
- Compressão de resposta habilitada quando solicitada (`Accept-Encoding`).
- Datas em ISO sem `Z` (RF-11).

### 6.2 `GET /` (sem auth)

| Item | Especificação |
|---|---|
| Resposta | `200 text/html` com nome da aplicação e versão |
| Origem dos dados | `AppInfo` (mesma fonte do `/version`) |
| Dependências | Nenhuma de banco. Deve responder mesmo com bancos indisponíveis |
| Conteúdo | Página estática mínima, sem recursos externos |

### 6.3 `GET /version` (sem auth)

```json
{ "version": "0.1.0" }
```

- A versão vem do **manifesto do build** (versão única em `[workspace.package]`), exposta à aplicação em tempo de compilação. **Nenhuma constante escrita à mão no código** (ADR-008).
- **[PROPOSTA]** Campos adicionais opcionais, como `name` e `commit` (hash do git injetado no build).

### 6.4 `POST /auth` (sem auth)

**Requisição**

```json
{
  "client_id": "12345678000100",
  "client_key": "",
  "filial": 1,
  "user": "",
  "password": ""
}
```

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `client_id` | texto | Sim | Não vazio |
| `client_key` | texto | Sim | Validado contra `EMPRESACREDENCIAL` |
| `filial` | inteiro | Sim | Positivo |
| `user` | texto | Sim | Validado conforme Q-03 |
| `password` | texto | Sim | Nunca logado, nunca devolvido |

**Resposta 200**

```json
{ "token": "<jwt>", "tokenType": "Bearer", "expiresIn": 3600 }
```

(O pedido original diz apenas "retorna o token JWT em json". Os campos `tokenType` e `expiresIn` são **[PROPOSTA]**; o mínimo é `token`.)

**Erros:** `AUTH_INVALID_CREDENTIALS` (401, mensagem genérica para não revelar qual campo falhou), `AUTH_CLIENT_DISABLED` (403), `REQUEST_VALIDATION_FAILED` (400), `DB_CONNECTION_FAILED` (503, banco `credencial` ou de trabalho indisponível).

### 6.5 `/query` (com auth)

Endpoint curinga: o **método HTTP** define a operação. Requer JWT válido; o `TenantContext` vem das claims do token.

#### 6.5.1 GET: consulta

**Requisição**

```json
{
  "entity": "table",
  "alias": "t",
  "fields": ["field1", "field2", "select x.fieldx from tablex x where x.key = t.key as field3"],
  "join": ["inner join jointable j on j.key = t.key"],
  "where": ["t.date >= '2026-12-01'", "field1 is not null"],
  "group": [],
  "order": ["field1"],
  "having": [],
  "pagination": { "page_size": 20, "page": 1 }
}
```

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `entity` | texto | Sim | Identificador seguro; não pode estar na lista de proibidas |
| `alias` | texto | Não | Identificador seguro |
| `fields` | texto[] | Não | Expressões de seleção. Vazio/ausente = todas as colunas **[ASSUMIDO]** |
| `join` | texto[] | Não | Cláusulas `join` completas; só tipos de join permitidos |
| `where` | texto[] | Não | Cada item vira uma condição; itens combinados com **AND** **[ASSUMIDO]** (cada um entre parênteses, `OR` dentro do item) |
| `group` | texto[] | Não | Expressões de agrupamento |
| `order` | texto[] | Não | Expressões de ordenação, com `asc`/`desc` |
| `having` | texto[] | Não | Combinados com AND |
| `pagination` | objeto | Não | `page_size` e `page`; presença ativa a paginação (Q-13 sobre `page_sise`) |

Pontos de atenção do exemplo:

1. O item de `fields` com subconsulta (`select ... as field3`) está sem parênteses. A API **exige** o formato `(select ...) as alias` **ou** normaliza esse formato antes de validar **[ASSUMIDO]**: confirmar na Q-02.
2. Os arrays são listas de strings: a API nunca interpreta objetos nesses campos.

**Resposta 200**

```json
{
  "data": [ { "field1": "a", "field2": 1, "field3": "x" } ],
  "pagination": { "page": 1, "totalPages": 10 }
}
```

- Sem `pagination` na requisição: não há `pagination` na resposta.
- Nunca há `affectedRows` em GET.
- `totalPages` exige uma consulta de contagem (`COUNT(*)` sobre a consulta sem ordenação e paginação). Ela roda na mesma transação de leitura e é parte do custo medido nos testes de carga.
- `page` é base 1. `page` acima do último devolve `data: []` (não é erro).
- Teto de linhas por resposta mesmo sem paginação (Q-18).

#### 6.5.2 POST: inserção

Aceita um objeto ou um **array de objetos** (lote).

```json
{
  "entity": "",
  "values": { "field1": "value", "field2": 0 },
  "matching": [],
  "returning": [],
  "up_sert": false,
  "children": [{}]
}
```

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `entity` | texto | Sim | Idem GET |
| `values` | objeto | Sim | Chave = coluna (identificador seguro); valor = texto, número, booleano ou `null`; datas em ISO sem `Z` |
| `matching` | texto[] | Não | Colunas usadas para localizar registro existente quando `up_sert = true` |
| `returning` | texto[] | Não | Colunas devolvidas (emulado quando o SGBD não suporta) |
| `up_sert` | booleano | Não (padrão `false`) | `true` exige `matching` não vazio; insere ou atualiza |
| `children` | objeto[] | Não | Registros filhos com o mesmo esquema (recursivo); gravados na mesma transação |

Semântica proposta **[ASSUMIDO]** (Q-09):

- Item de lote (array na raiz) não tem `up_sert` próprio no pedido original; a v1 segue o pedido (apenas `entity`, `values`, `matching`, `returning`, `children`). Confirmar se `up_sert` deve valer também por item.
- Como o filho recebe a chave do pai é a principal lacuna do contrato. Proposta: cada filho declara, em `values`, referências a colunas do pai no formato de marcador a definir (ex.: valor `"$parent.id"`). **Precisa de decisão antes do plano.**
- Lote é atômico: falha em um item reverte tudo.

**Resposta 201** (ou 200 se `up_sert` apenas atualizou): `data` com as linhas de `returning` (uma por registro, na ordem de entrada) e `affectedRows`. Sem `pagination`.

```json
{ "data": [ { "id": 10 } ], "affectedRows": 1 }
```

#### 6.5.3 PUT: alteração

```json
{
  "entity": "",
  "values": { "field1": "value", "field2": 0 },
  "where": [],
  "returning": []
}
```

- `where` **obrigatório e não vazio** **[ASSUMIDO]** (Q-11): sem ele, `QUERY_WHERE_REQUIRED` (400).
- `values` não pode estar vazio.
- **Resposta 200:** `data` (linhas de `returning`) e `affectedRows`.
- Alterar registro com `status = 'C'`: comportamento a decidir (Q-12). Padrão: permitido.

#### 6.5.4 DELETE: exclusão lógica

```json
{
  "entity": "",
  "where": [],
  "returning": []
}
```

- Executa `UPDATE <entity> SET status = 'C' WHERE <where>`. **Nunca** emite `DELETE` físico (RN-01).
- A entidade precisa ter a coluna `status`; se não tiver, `ENTITY_NOT_SOFT_DELETABLE` (422) **[ASSUMIDO]**.
- `where` obrigatório e não vazio (como no PUT).
- Registros já cancelados não são contados em `affectedRows` (condição `status <> 'C'` adicionada automaticamente) **[ASSUMIDO]**.
- **Resposta 200:** `data` (linhas de `returning`) e `affectedRows`.

### 6.6 Envelope de respostas

Sucesso (2XX) — apenas as tags aplicáveis:

| Operação | `data` | `affectedRows` | `pagination` |
|---|---|---|---|
| GET | Sim | Não | Somente se paginação informada |
| POST/PUT/DELETE | Sim | Sim | Não |

Erro (4XX/5XX):

```json
{
  "error": {
    "message": "Descrição legível e segura",
    "code": "ERROR_CODE",
    "details": []
  }
}
```

- `code` descreve **o problema**, nunca o status HTTP (RF-13).
- `details` é lista de strings (ex.: campos inválidos, nome da constraint violada). Nunca contém SQL, URL de conexão ou segredos.

### 6.7 Catálogo inicial de códigos de erro

| Código | HTTP | Descrição |
|---|---|---|
| `AUTH_MISSING_TOKEN` | 401 | Cabeçalho `Authorization` ausente |
| `AUTH_INVALID_TOKEN` | 401 | Assinatura, formato ou claims inválidos |
| `AUTH_TOKEN_EXPIRED` | 401 | Token expirado |
| `AUTH_INVALID_CREDENTIALS` | 401 | `client_id`/`filial`/`client_key` ou `user`/`password` inválidos |
| `AUTH_CLIENT_DISABLED` | 403 | Cliente/filial desativado |
| `REQUEST_INVALID_JSON` | 400 | JSON malformado |
| `REQUEST_VALIDATION_FAILED` | 400 | Campo ausente, tipo incorreto ou campo desconhecido |
| `REQUEST_BODY_TOO_LARGE` | 413 | Corpo acima do limite |
| `QUERY_ENTITY_NOT_ALLOWED` | 403 | Entidade proibida ou fora da lista permitida |
| `QUERY_SQL_FORBIDDEN` | 422 | Fragmento SQL com construção não permitida |
| `QUERY_SQL_INVALID` | 400 | Fragmento SQL não pôde ser interpretado |
| `QUERY_WHERE_REQUIRED` | 400 | `PUT`/`DELETE` sem `where` |
| `QUERY_PAGINATION_INVALID` | 400 | `page`/`page_size` fora dos limites |
| `QUERY_LIMIT_EXCEEDED` | 422 | Limite de complexidade/linhas excedido |
| `ENTITY_NOT_FOUND` | 404 | Tabela/view inexistente no banco de trabalho |
| `ENTITY_NOT_SOFT_DELETABLE` | 422 | Entidade sem coluna `status` |
| `RECORD_NOT_FOUND` | 404 | Registro esperado não encontrado |
| `RECORD_CANCELED` | 404 | Registro existe, mas está cancelado (`status = 'C'`) |
| `DB_PRIMARY_KEY_VIOLATION` | 409 | Violação de chave primária |
| `DB_UNIQUE_VIOLATION` | 409 | Violação de chave única |
| `DB_FOREIGN_KEY_VIOLATION` | 409 | Violação de chave estrangeira |
| `DB_NOT_NULL_VIOLATION` | 422 | Coluna obrigatória nula |
| `DB_CHECK_VIOLATION` | 422 | Violação de `CHECK` |
| `DB_COLUMN_NOT_FOUND` | 400 | Coluna inexistente |
| `DB_SQL_SYNTAX_ERROR` | 400 | Erro de sintaxe apontado pelo banco |
| `DB_DATA_TYPE_MISMATCH` | 400 | Valor incompatível com o tipo da coluna |
| `DB_PERMISSION_DENIED` | 403 | Usuário do banco sem permissão |
| `DB_DEADLOCK` | 409 | Deadlock detectado (reexecutável) |
| `DB_LOCK_TIMEOUT` | 409 | Tempo esgotado aguardando bloqueio |
| `DB_STATEMENT_TIMEOUT` | 504 | Tempo limite da instrução excedido |
| `DB_CONNECTION_FAILED` | 503 | Falha ao conectar ao banco |
| `DB_POOL_EXHAUSTED` | 503 | Sem conexões/capacidade para o tenant |
| `DB_UNKNOWN_ERROR` | 500 | Erro de banco não mapeado |
| `RATE_LIMITED` | 429 | Limite de taxa excedido (se aprovado) |
| `INTERNAL_ERROR` | 500 | Falha inesperada na API |

O catálogo é versionado e documentado; todo código novo exige teste.

## 7. Pipeline de processamento e segurança do SQL

### 7.1 Etapas (casos de uso `/query`)

```
Requisição
  1. Autenticação (JWT) → TenantContext
  2. Desserialização estrita e validação de formato (DTO)
  3. Conversão para objetos de valor (identificadores seguros)
  4. Política de entidade (lista de proibidas / permitidas)
  5. SqlPolicy: parse → validação de AST → extração de literais → normalização
  6. Dialeto: geração de SQL + parâmetros tipados
  7. Execução em transação, com timeout, no pool do tenant
  8. Mapeamento de linhas/erros → resposta
  9. Log estruturado e métricas
```

### 7.2 Política do SQL dinâmico (`SqlPolicy`)

Aplica-se a `fields`, `join`, `where`, `group`, `having`, `order` e às condições de `PUT`/`DELETE`.

| Controle | Regra |
|---|---|
| Identificadores | `entity`, `alias`, chaves de `values`, itens de `matching`/`returning`: expressão regular restrita; nunca concatenados sem validação |
| Estrutura | Fragmentos analisados em AST. Permitido: colunas, literais, operadores, funções da lista permitida, `CASE`, `CAST`, subconsultas **somente `SELECT`** |
| Bloqueado | Ponto e vírgula (múltiplos comandos), comentários (`--`, `/* */`), DDL, DML dentro de fragmentos, `EXECUTE BLOCK`/PSQL, `UNION` fora de subconsulta, `FOR UPDATE` |
| Objetos de sistema | Bloqueio de catálogos e visões de sistema (ex.: `RDB$*`, `MON$*`, `pg_catalog`, `information_schema`, `V$*`, `ALL_*`) |
| Funções | Lista permitida por dialeto; bloqueio explícito de funções perigosas (leitura de arquivo, espera artificial, acesso a outros bancos, etc.) |
| Literais | Extraídos do AST e enviados como **parâmetros tipados**; datas ISO convertidas para tipo de data/hora |
| Limites | Tamanho máximo por fragmento e total, profundidade de AST, número de joins/subconsultas, número de itens por array |
| Execução | `GET` em transação somente leitura; timeout de instrução; teto de linhas |
| Auditoria | SQL gerado registrado com `request_id`, tenant e usuário (literais mascarados no log) |
| Entidades proibidas | Lista configurável, no mínimo `EMPRESACREDENCIAL` e objetos de sistema |

### 7.3 Opções para o ADR-002

| Opção | Vantagens | Desvantagens |
|---|---|---|
| A. Parser SQL com dialetos (`sqlparser`) | AST completo, validação estrutural forte | Sem dialeto Firebird nativo; Oracle e MySQL parciais **[VALIDAR]**. Pode exigir dialeto genérico + regras adicionais |
| B. Gramática própria (subconjunto SQL) | Controle total e igual entre SGBDs | Custo de desenvolvimento e manutenção |
| C. Tokenizador + validador por regras | Simples e rápido | Menos garantias estruturais, maior risco de bypass |

Recomendação inicial: **A com fallback para B**, decidida por PoC com corpus de exemplos reais e de ataques.

### 7.4 Limitação conhecida

Mesmo com todos os controles, aceitar SQL como dado mantém uma superfície de ataque grande. A mitigação mais eficaz é **reduzir o poder do cliente**: lista permitida de entidades e campos por cliente (Q-07) e usuário de banco de leitura/escrita com privilégios mínimos. Recomenda-se tratar isso como requisito de implantação, não só de código.

## 8. Autenticação e autorização

### 8.1 Fluxo

```
Client ──POST /auth──► API
                       1. valida corpo
                       2. busca EMPRESACREDENCIAL (client_id, filial) no banco "credencial"
                       3. compara client_key (tempo constante)
                       4. abre/valida conexão com o banco de trabalho (CONNECTIONID)
                       5. valida user/password (Q-03)
                       6. emite JWT
Client ◄── token ──────┘
Client ──GET/POST/PUT/DELETE /query + Bearer──► API (valida JWT, resolve pool do tenant)
```

### 8.2 JWT **[ASSUMIDO]** (Q-06)

| Item | Especificação |
|---|---|
| Algoritmo | HS256 com segredo por ambiente; alternativa RS256/EdDSA se houver múltiplos emissores/validadores. Algoritmo **fixado** na validação (nunca `none`, nunca vindo do token) |
| Claims obrigatórias do pedido | `client_id`, `filial`, `user` |
| Claims padrão | `iss`, `aud`, `iat`, `exp` (padrão 1 h), `jti` |
| Tolerância de relógio | Pequena (ex.: 30 s) |
| Conteúdo proibido | Senha, `client_key`, `CONNECTIONID` |
| Rotação de segredo | Suporte a mais de uma chave ativa (`kid`) **[PROPOSTA]** |

### 8.3 Proteções adicionais

- Limitação de taxa e atraso progressivo em `/auth` por IP e por `client_id` **[PROPOSTA]**.
- Mensagens de erro de autenticação genéricas.
- TLS terminado no balanceador/proxy; a API aceita apenas tráfego interno confiável.
- Segredos por variável de ambiente ou gerenciador de segredos; nunca em repositório.
- `password`, `client_key`, token e `CONNECTIONID` são **mascarados** em logs.

### 8.4 Tabela de credenciais **[ASSUMIDO]** (Q-05)

| Coluna | Uso |
|---|---|
| `CLIENT_ID` | Chave de busca |
| `FILIAL` | Chave de busca |
| `CLIENT_KEY` | Validação |
| `CONNECTIONID` | URL de conexão do banco de trabalho |
| (possível) situação/ativo | Para `AUTH_CLIENT_DISABLED` |

Nomes e tipos reais a confirmar. O acesso ao banco `credencial` deve usar usuário **somente leitura**, apenas nessa tabela.

## 9. Configuração

Variáveis de ambiente com prefixo `CMSAPI_` (nomes ilustrativos):

| Variável | Descrição |
|---|---|
| `CMSAPI_BIND_ADDR` | Endereço e porta de escuta |
| `CMSAPI_CREDENTIAL_DB_URL` | URL do banco `credencial` (segredo) |
| `CMSAPI_JWT_SECRET` / `CMSAPI_JWT_TTL_SECS` | Segredo e validade do token |
| `CMSAPI_CREDENTIAL_CACHE_TTL_SECS` | TTL do cache de credenciais |
| `CMSAPI_POOL_MAX_PER_TENANT` / `CMSAPI_POOL_MAX_TOTAL` / `CMSAPI_POOL_IDLE_SECS` | Limites de pool |
| `CMSAPI_STATEMENT_TIMEOUT_SECS` / `CMSAPI_REQUEST_TIMEOUT_SECS` | Timeouts |
| `CMSAPI_MAX_BODY_BYTES` / `CMSAPI_MAX_PAGE_SIZE` / `CMSAPI_MAX_ROWS` | Limites de requisição/resposta |
| `CMSAPI_DENIED_ENTITIES` | Lista de entidades proibidas |
| `CMSAPI_LOG_LEVEL` | Nível de log |

A configuração é validada na inicialização; valor inválido impede a subida (falha rápida).

## 10. Como atender aos requisitos não funcionais

### 10.1 Desempenho

- E/S assíncrona de ponta a ponta; trabalho síncrono dos drivers isolado em pool de threads limitado (ADR-006).
- Instruções preparadas com cache por conexão (viável porque literais viram parâmetros).
- Serialização de resultados em fluxo, evitando montar estruturas intermediárias grandes.
- Reaproveitamento de conexões; *keep-alive* HTTP; compressão opcional.
- Cache curto de credenciais e de metadados (tipo de constraint, existência de coluna `status`).
- Medição: testes de carga com cenários de GET paginado, POST em lote e PUT (seção 11.5).

### 10.2 Alta disponibilidade

- API **sem estado**: qualquer réplica atende qualquer requisição; mínimo de 2 réplicas atrás de balanceador.
- Desligamento gracioso: ao receber sinal de término, para de aceitar novas conexões, conclui requisições em andamento (limite de tempo) e fecha pools.
- `/health` (liveness: processo vivo) e `/ready` (readiness: configuração carregada, banco `credencial` alcançável) **[PROPOSTA]** (RF-14).
- Implantação com atualização contínua (*rolling*), sem indisponibilidade.
- Isolamento de falhas: *bulkhead* por tenant, disjuntor (*circuit breaker*) por banco, timeouts em tudo que sai da API.
- Dependência crítica: banco `credencial`. Mitigações: cache curto, timeout, réplica/alta disponibilidade do próprio banco.

### 10.3 Observabilidade

- Logs estruturados (JSON) com `request_id`, `client_id`, `filial`, `user`, rota, status, duração, `error.code`.
- Métricas (Prometheus): taxa e latência por rota/status, tamanho de pools por tenant, filas e rejeições, erros por `code`, tempo de banco versus tempo da API.
- Rastreamento distribuído (OpenTelemetry) com *span* para validação, geração de SQL e execução.
- **[PROPOSTA]** `/metrics` protegido (Q-17).

### 10.4 Limites e proteção

| Proteção | Padrão proposto (Q-18) |
|---|---|
| Tamanho de corpo | 1 MB |
| `page_size` máximo | 1000 |
| Teto de linhas por resposta | 10 000 |
| Timeout de instrução | 30 s |
| Timeout total da requisição | 35 s |
| Itens por lote (POST em array) | Configurável |
| Profundidade de `children` | Máximo configurável |

## 11. Estratégia de testes

### 11.1 Pirâmide

| Nível | Escopo |
|---|---|
| Unitários | Domínio, objetos de valor, casos de uso com portas simuladas, dialetos (geração de SQL sem banco), `SqlPolicy` |
| Integração | Drivers contra bancos reais em contêiner (PostgreSQL e Firebird) |
| Contrato | **Mesma suíte** executada contra cada driver (ver 11.2) |
| End-to-end | API completa (HTTP → banco) para `/auth` e `/query` |
| Segurança | Corpus de injeção de SQL, JWT adulterado/expirado/`alg=none`, entidades proibidas |
| Carga | Metas do RNF-01/02 e comportamento sob saturação |

### 11.2 Testes de contrato por driver

- Esquema de teste idêntico em semântica e com DDL específico por SGBD.
- Casos mínimos: GET com join, subconsulta em `fields`, `group/having`, paginação; POST simples, lote, `children`, upsert via `matching`; PUT com `returning`; DELETE lógico; violações de PK/FK/unique; datas ISO; registro cancelado; deadlock/timeout simulados quando possível.
- Resultado esperado igual nos dois bancos, exceto diferenças documentadas na matriz de capacidades.
- Adicionar Oracle/MySQL no futuro = incluir o driver na mesma suíte.

### 11.3 Bancos de teste

- PostgreSQL e Firebird em contêineres (`testcontainers`), com versões fixadas conforme Q-10.
- Banco `credencial` de teste (Firebird) com `EMPRESACREDENCIAL` populada.
- Dados e esquemas criados por *fixtures* versionadas.

### 11.4 Testes de segurança

- Corpus com payloads clássicos (aspas, `UNION`, `;`, comentários, codificações, funções perigosas, subconsultas em catálogos) por dialeto.
- Teste de propriedade/fuzz no `SqlPolicy`: nenhuma entrada gera SQL fora da política.
- Verificação de que logs e respostas nunca contêm senha, `client_key`, token ou `CONNECTIONID`.

### 11.5 Carga

Cenários: GET simples e paginado, GET com `COUNT`, POST em lote, mistura de leitura/escrita, muitos tenants simultâneos e banco lento. Saída documentada (throughput, p50/p95/p99) comparada às metas (Q-15).

### 11.6 Verificação da arquitetura

Checagem automatizada de dependências entre crates (ex.: `domain` não depende de nada externo além de utilitários; `application` não depende de `infrastructure` nem de `http`).

## 12. Qualidade de código (Clean Code)

- Formatação e lint obrigatórios na CI, com avisos tratados como erro.
- Sem `unwrap()`/`expect()` fora de testes; erros tipados com contexto.
- `unsafe` proibido, salvo justificativa documentada e revisada.
- Funções pequenas, nomes que revelam intenção, uma responsabilidade por módulo.
- Itens públicos documentados; visibilidade mínima (`pub` só quando necessário).
- Novas dependências exigem justificativa (segurança, manutenção, licença) e auditoria automática de vulnerabilidades na CI.
- Todo código novo acompanha testes.

## 13. Exemplo ilustrativo de tradução (GET)

Requisição da seção 6.5.1 com `page = 1` e `page_size = 20`. Nomes de entidade e colunas são ilustrativos.

**Firebird**

```sql
SELECT t.field1, t.field2,
       (SELECT x.fieldx FROM tablex x WHERE x.key = t.key) AS field3
FROM table t
INNER JOIN jointable j ON j.key = t.key
WHERE (t.date >= ?) AND (field1 IS NOT NULL)
ORDER BY field1
ROWS 1 TO 20
```

**PostgreSQL**

```sql
SELECT t.field1, t.field2,
       (SELECT x.fieldx FROM tablex x WHERE x.key = t.key) AS field3
FROM table t
INNER JOIN jointable j ON j.key = t.key
WHERE (t.date >= $1) AND (field1 IS NOT NULL)
ORDER BY field1
LIMIT 20 OFFSET 0
```

O literal `'2026-12-01'` vira o parâmetro 1 (tipo data). Para `totalPages`, a API executa em seguida uma contagem sobre a mesma consulta, sem `ORDER BY` e sem paginação.

## 14. Pontos pendentes antes do `plan.md`

Bloqueantes (ver PRD, seção 12): **Q-01, Q-02, Q-03, Q-09, Q-12, Q-15**.

Primeiras tarefas técnicas sugeridas para o plano (a detalhar no `plan.md`):

1. PoC do driver Firebird (conexão, pool, `RETURNING`, `UPDATE OR INSERT`, erros, charset).
2. PoC do `SqlPolicy` com corpus de exemplos reais e de ataque (decide o ADR-002).
3. Esqueleto do workspace com regra de dependência verificada na CI.
4. `/`, `/version` e `/auth`, para validar fluxo completo com o banco `credencial`.
5. `/query` GET em PostgreSQL e Firebird, depois POST, PUT e DELETE, sempre com testes de contrato nos dois bancos.
