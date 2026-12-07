# Product Requirements Document (PRD)
## API REST Unificada de Consulta e Manipulação de Dados

**Versão:** 1.0 (rascunho inicial)
**Data:** 07/12/2026
**Autor:** Analista de Requisitos e Arquitetura
**Status:** Em revisão

---

## 1. Contexto e Visão Geral

Este documento descreve os requisitos de produto para uma **API REST unificada** que expõe um endpoint central `/query` capaz de executar as quatro operações fundamentais (CRUD) sobre um banco de dados, diferenciando o comportamento pelo **método HTTP** utilizado.

A proposta é oferecer uma interface única, padronizada e genérica para leitura, inserção, atualização e remoção de dados, reduzindo a necessidade de criar endpoints específicos por entidade e permitindo que clientes (front-ends, integrações, agentes de IA) construam dinamicamente suas operações.

### 1.1 Problema a ser resolvido
- Proliferação de endpoints específicos por entidade em APIs tradicionais.
- Dificuldade de evoluir contratos sem quebrar clientes.
- Necessidade de uma camada genérica e reutilizável para manipulação de dados.

### 1.2 Objetivos do Produto
1. Oferecer uma API REST com endpoint único `/query` que responda aos verbos **GET, POST, PUT e DELETE**.
2. Cada método aceita um **body em JSON** com estrutura específica (schema/condições/dados).
3. Garantir **segurança**, **performance**, **auditabilidade** e **controle de acesso granular**.
4. Prover endpoints auxiliares para descoberta, saúde, versionamento e autenticação.
5. Ser **agnóstica** em relação a tecnologia, linguagem e banco de dados (nesta fase).

### 1.3 Público-alvo
- Desenvolvedores de front-end / mobile.
- Sistemas integradores (B2B, iPaaS).
- Agentes de IA / LLMs que precisam consultar e manipular dados dinamicamente.
- Equipes internas de dados e BI.

---

## 2. Escopo

### 2.1 Dentro do escopo (In-Scope)
- Endpoint principal `/query` com os 4 métodos HTTP.
- Definição de schemas JSON de entrada e saída para cada método.
- Endpoints auxiliares: `/auth`, `/version`, `/health`, `/schema`, `/tables`, `/metrics`.
- Mecanismos de autenticação e autorização.
- Paginação, ordenação e projeção de campos nas consultas.
- Logs de auditoria das operações.
- Tratamento padronizado de erros.

### 2.2 Fora do escopo (Out-of-Scope) — nesta fase
- Escolha de linguagem, framework ou banco de dados.
- Definição de infraestrutura (cloud, on-premise, containers).
- Interface gráfica de administração.
- Migração de dados legados.

---

## 3. Requisitos Funcionais

### RF-01 — Endpoint `/query` com método GET
- **Descrição:** O cliente envia um JSON contendo um **schema de consulta** (entidade, filtros, projeção, ordenação, paginação, joins/agregações opcionais).
- **Comportamento:** A API traduz o schema em uma instrução de leitura no banco de dados e retorna os registros correspondentes.
- **Entrada (body JSON):**
  ```json
  {
    "entity": "nome_da_entidade",
    "fields": ["campo1", "campo2"],
    "filter": { "campo1": { "eq": "valor" } },
    "sort": [{ "field": "campo1", "order": "asc" }],
    "pagination": { "page": 1, "pageSize": 50 },
    "relations": ["relacao1"]
  }
  ```
- **Saída:** Lista de registros + metadados de paginação.

### RF-02 — Endpoint `/query` com método POST
- **Descrição:** O cliente envia um JSON com os **dados a serem inseridos** em uma entidade.
- **Comportamento:** A API valida o schema, insere os dados e retorna o recurso criado (com seu identificador gerado).
- **Entrada (body JSON):**
  ```json
  {
    "entity": "nome_da_entidade",
    "data": { "campo1": "valor1", "campo2": 123 }
  }
  ```
- **Saída:** Recurso criado + `id` gerado + timestamp.

### RF-03 — Endpoint `/query` com método PUT
- **Descrição:** O cliente envia um JSON com os **dados a serem atualizados** e as **condições** que identificam o(s) registro(s).
- **Comportamento:** A API atualiza os registros que atendem às condições e retorna o número de registros afetados.
- **Entrada (body JSON):**
  ```json
  {
    "entity": "nome_da_entidade",
    "filter": { "id": { "eq": 123 } },
    "data": { "campo1": "novo_valor" }
  }
  ```
- **Saída:** Contagem de registros atualizados + diff opcional.

### RF-04 — Endpoint `/query` com método DELETE
- **Descrição:** O cliente envia um JSON com as **condições de deleção**.
- **Comportamento:** A API remove os registros que atendem às condições e retorna o número de registros removidos.
- **Entrada (body JSON):**
  ```json
  {
    "entity": "nome_da_entidade",
    "filter": { "id": { "in": [1, 2, 3] } }
  }
  ```
- **Saída:** Contagem de registros removidos.

### RF-05 — Linguagem de filtro unificada
- Operadores suportados: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`, `like`, `ilike`, `between`, `isNull`, `and`, `or`, `not`.
- Filtros compostos (aninhados) devem ser suportados.

### RF-06 — Validação de schema
- Toda entrada deve ser validada contra um **schema interno** antes de ser processada.
- Erros de validação devem retornar `HTTP 400` com detalhes por campo.

### RF-07 — Paginação padrão
- Toda resposta de GET deve incluir metadados: `page`, `pageSize`, `totalItems`, `totalPages`.
- `pageSize` máximo configurável (default: 100, máximo: 1000).

### RF-08 — Tratamento padronizado de erros
- Formato único de erro:
  ```json
  {
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Descrição humana",
      "details": [],
      "requestId": "uuid",
      "timestamp": "ISO-8601"
    }
  }
  ```
- Códigos HTTP esperados: 200, 201, 204, 400, 401, 403, 404, 409, 422, 429, 500.

### RF-09 — Idempotência
- Requisições `PUT` e `DELETE` devem ser **idempotentes**.
- `POST` deve suportar cabeçalho `Idempotency-Key` para evitar duplicações.

### RF-10 — Auditoria
- Toda operação (leitura e escrita) deve ser registrada em log de auditoria com: usuário, método, entidade, filtro, payload (sensíveis mascarados), IP, timestamp e resultado.

---

## 4. Endpoints Auxiliares Sugeridos

| Endpoint | Método | Descrição |
|---|---|---|
| `/auth/login` | POST | Autenticação e emissão de token (JWT). |
| `/auth/refresh` | POST | Renovação de token. |
| `/auth/logout` | POST | Revogação de token. |
| `/version` | GET | Versão atual da API, build e data de deploy. |
| `/health` | GET | Status de saúde da API e dependências (banco, cache). |
| `/ready` | GET | Indica se a API está pronta para receber tráfego. |
| `/schema` | GET | Lista schemas/entidades disponíveis e seus campos. |
| `/schema/{entity}` | GET | Detalhes do schema de uma entidade específica. |
| `/tables` | GET | Lista tabelas/entidades acessíveis ao usuário autenticado. |
| `/metrics` | GET | Métricas operacionais (latência, contagem de requisições). |
| `/docs` | GET | Documentação interativa (ex.: OpenAPI/Swagger). |

---

## 5. Requisitos Não-Funcionais

### RNF-01 — Performance
- Latência p95 ≤ 300ms para consultas simples.
- Suporte a **cache** de respostas (via cabeçalhos HTTP e/ou camada interna).

### RNF-02 — Escalabilidade
- A API deve ser **stateless** para permitir escalonamento horizontal.
- Suporte a múltiplas instâncias em paralelo.

### RNF-03 — Segurança
- Autenticação obrigatória (JWT, OAuth2 ou API Key).
- Autorização baseada em **papéis (RBAC)** e/ou **atributos (ABAC)** por entidade e por operação.
- Todas as comunicações via **HTTPS/TLS 1.2+**.
- Proteção contra injeção (SQL injection, NoSQL injection).
- **Rate limiting** por usuário e por IP.
- Mascaramento de dados sensíveis em logs.

### RNF-04 — Confiabilidade
- SLA alvo: 99,9%.
- Circuit breaker para chamadas ao banco de dados.
- Retry com backoff exponencial para falhas transitórias.

### RNF-05 — Observabilidade
- Logs estruturados (JSON).
- Tracing distribuído (ex.: OpenTelemetry).
- Métricas expostas (ex.: Prometheus).

### RNF-06 — Versionamento
- Versionamento via URL (`/v1/query`) ou cabeçalho (`API-Version`).
- Política de depreciação com aviso prévio mínimo de 6 meses.

### RNF-07 — Compatibilidade
- Respeitar os princípios REST e o contrato OpenAPI 3.1.
- Suporte a CORS configurável.

---

## 6. Casos de Uso

### UC-01 — Consulta simples
Um front-end lista os 10 últimos usuários ativos.
- `GET /query` com body contendo `entity: "users"`, `filter: { status: "active" }`, `sort: [{ field: "createdAt", order: "desc" }]`, `pagination: { page: 1, pageSize: 10 }`.

### UC-02 — Criação de registro
Um sistema integrador cadastra um novo pedido.
- `POST /query` com body contendo `entity: "orders"` e `data: { ... }`.

### UC-03 — Atualização em lote
Um administrador inativa múltiplos usuários.
- `PUT /query` com body contendo `entity: "users"`, `filter: { id: { in: [...] } }`, `data: { status: "inactive" }`.

### UC-04 — Remoção condicional
Um job de limpeza remove logs antigos.
- `DELETE /query` com body contendo `entity: "logs"`, `filter: { createdAt: { lt: "2025-01-01" } }`.

### UC-05 — Descoberta de schema
Um agente de IA consulta as entidades disponíveis antes de operar.
- `GET /schema` retorna lista de entidades e campos.

---

## 7. Fluxo Geral

```
Cliente → [Autenticação] → API Gateway → /query (GET/POST/PUT/DELETE)
                                          ↓
                                    Validação de Schema
                                          ↓
                                    Autorização (RBAC/ABAC)
                                          ↓
                                    Tradução para SQL/NoSQL
                                          ↓
                                    Banco de Dados
                                          ↓
                                    Auditoria + Cache
                                          ↓
                                    Resposta padronizada
```

---

## 8. Métricas de Sucesso

- **Adoção:** número de clientes ativos integrados.
- **Performance:** p95 de latência por método.
- **Confiabilidade:** % de uptime e taxa de erro 5xx.
- **Segurança:** zero incidentes de vazamento ou injeção.
- **Satisfação:** NPS dos desenvolvedores consumidores.

---

## 9. Riscos e Mitigações

| Risco | Mitigação |
|---|---|
| Endpoint único torna a API muito "genérica" e difícil de documentar | Complementar com `/schema` e `/docs` para descoberta. |
| GET com body é incomum e pode quebrar proxies/CDNs | Oferecer alternativa via query string + body opcional. |
| Filtros muito complexos podem sobrecarregar o banco | Limitar profundidade de filtros e tempo máximo de execução (query timeout). |
| DELETE/PUT sem condições podem apagar/atualizar tudo acidentalmente | Exigir `filter` obrigatório ou flag `confirm: true` para operações em massa. |
| Vazamento de dados sensíveis via projeção livre | Lista de campos restrita por perfil de autorização. |

---

## 10. Perguntas em Aberto (para refinamento)

Para avançar para a próxima versão do PRD e para o desenho de arquitetura, preciso esclarecer os seguintes pontos:

1. **Banco de dados:** Será relacional (SQL), NoSQL, ou ambos? Isso impacta diretamente o schema de filtro e as operações suportadas.
2. **Multi-tenancy:** A API atenderá múltiplos tenants isolados? Se sim, como o tenant será identificado (header, subdomínio, claim do token)?
3. **Autenticação:** Qual o modelo preferido — JWT próprio, OAuth2/OIDC com provedor externo, API Key, ou múltiplos?
4. **GET com body:** Como GET com body é mal suportado por alguns clientes/proxies, devemos oferecer também uma alternativa via **query string** (ex.: `/query?entity=users&filter=...`) mantendo o body como opção avançada?
5. **Operações em massa:** PUT e DELETE devem permitir atualizar/remover **múltiplos registros** de uma vez, ou apenas um por requisição?
6. **Transações:** Há necessidade de suportar **transações multi-operação** (ex.: executar vários POST/PUT em uma única chamada atômica)?
7. **Soft delete:** A deleção deve ser física ou lógica (campo `deletedAt`)?
8. **Webhooks/Eventos:** As operações de escrita devem emitir eventos (ex.: para um message broker) permitindo integração assíncrona?
9. **Limites e quotas:** Existem limites por tenant/usuário (rate limit, volume de dados por consulta)?
10. **Camada de permissão por campo:** A autorização deve ser granular até o nível de **campo** (ex.: usuário A vê o campo `salario`, usuário B não)?
11. **Internacionalização:** As mensagens de erro devem ser retornadas em qual idioma? Suporte a `Accept-Language`?
12. **Ambientes:** Quantos ambientes (dev, staging, prod) e como será o versionamento entre eles?
13. **Contrato OpenAPI:** A API deve ser publicada com contrato OpenAPI 3.1 desde o início (contract-first)?
14. **Operações especiais:** Precisamos suportar agregações (`SUM`, `COUNT`, `GROUP BY`), upserts (`PATCH`), ou operações em lote (`BULK`) como verbos/methods adicionais?

---

## 11. Próximos Passos

1. Responder às perguntas da seção 10.
2. Validar escopo e prioridades com stakeholders.
3. Evoluir para **documento de arquitetura** (C4 model, diagramas de sequência, decisões técnicas — ADRs).
4. Produzir contrato **OpenAPI 3.1** inicial.
5. Definir critérios de aceite e plano de testes.

---

**Observação final:** Este PRD é um documento vivo. Conforme as perguntas forem respondidas e o contexto for refinado, novas versões serão publicadas mantendo o histórico de mudanças.

Aguardo seu retorno sobre as perguntas da seção 10 para avançarmos.