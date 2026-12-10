# PRD — cmsapi

| Campo | Valor |
|---|---|
| Produto | cmsapi |
| Versão do documento | 0.1 (rascunho para análise) |
| Data | 2026-12-10 |
| Documento relacionado | `spec.md` (especificação técnica) |
| Status | Em análise. Há questões em aberto (seção 12) |

> **Convenções deste documento**
> - **[ASSUMIDO]**: premissa minha para conseguir redigir; precisa de confirmação.
> - **[PROPOSTA]**: sugestão que não constava no pedido original; só entra no escopo se aprovada.
> - IDs: `RF` requisito funcional, `RNF` requisito não funcional, `RN` regra de negócio, `Q` questão em aberto, `R` risco.

---

## 1. Visão geral

O **cmsapi** é uma API REST de alto desempenho e alta disponibilidade que expõe, por meio de um endpoint curinga (`/query`), operações de consulta, inclusão, alteração e exclusão lógica sobre bancos de dados relacionais. As operações são descritas por documentos JSON; a API os traduz para SQL no dialeto do SGBD de destino e devolve o resultado em JSON.

O banco de trabalho de cada cliente não é fixo: ele é descoberto dinamicamente a partir de um banco de credenciais, no momento da autenticação.

## 2. Contexto e problema **[ASSUMIDO]**

Contexto inferido do pedido (confirmar):

- Há vários clientes (identificados por `client_id`) e filiais, cada um com seu próprio banco de trabalho.
- Os bancos podem ser de SGBDs diferentes (Firebird, PostgreSQL, Oracle, MySQL).
- Criar e manter um endpoint por tabela/operação é inviável. Busca-se um contrato único e genérico, independente do SGBD.

## 3. Objetivos

| ID | Objetivo | Indicador de sucesso |
|---|---|---|
| O1 | Fornecer acesso genérico a dados por um contrato JSON único | Operações CRUD cobertas por apenas um endpoint (`/query`) |
| O2 | Ser independente de SGBD | Mesmos testes de contrato passam em Firebird e PostgreSQL na v1 |
| O3 | Alto desempenho | Sobrecarga da API (excluindo tempo do banco) dentro da meta do RNF-01 |
| O4 | Alta disponibilidade | Meta de disponibilidade do RNF-04, sem ponto único de falha na própria API |
| O5 | Segurança por padrão | Autenticação JWT em todos os endpoints protegidos e controles de segurança do SQL (seção 9) |
| O6 | Código sustentável | Clean Code e Clean Architecture, com portões de qualidade automatizados |

## 4. Fora do escopo da v1

- Implementação efetiva dos drivers de Oracle e MySQL (a v1 apenas **não pode impedi-los**: abstração pronta e compatibilidade considerada).
- Exclusão física de registros.
- Refresh token, SSO, OAuth2, gestão de usuários e permissões finas por papel.
- Interface administrativa.
- Cache de resultados de consulta.
- Migração de esquema (DDL) de bancos de clientes.

## 5. Usuários e partes interessadas

| Perfil | Necessidade |
|---|---|
| Aplicações cliente (integrações, front-ends, serviços) | Consumir dados por contrato único, com erros previsíveis |
| Desenvolvedores de integração | Documentação clara, catálogo de códigos de erro |
| Operação / DevOps | Implantar com réplicas, monitorar, diagnosticar |
| Segurança | Garantias contra uso indevido do SQL dinâmico e vazamento de credenciais |

## 6. Requisitos funcionais

### 6.1 Endpoints da v1

| ID | Requisito | Auth | Prioridade |
|---|---|---|---|
| RF-01 | `GET /` devolve HTML de apresentação com **nome e versão** da aplicação | Não | Must |
| RF-02 | `GET /version` devolve a versão em JSON. A versão deve vir do build/manifesto da aplicação, **nunca de constante escrita à mão** | Não | Must |
| RF-03 | `POST /auth` recebe `client_id`, `client_key`, `filial`, `user`, `password` e devolve JWT em JSON. O token carrega `client_id`, `filial` e `user` | Não | Must |
| RF-04 | `GET /query` realiza consultas descritas em JSON (entity, alias, fields, join, where, group, order, having, pagination) e devolve array JSON | Sim | Must |
| RF-05 | `POST /query` insere dados (registro único ou lote), com suporte a `matching`/`up_sert`, `returning` e registros filhos (`children`) | Sim | Must |
| RF-06 | `PUT /query` altera dados conforme `values` e `where`, com `returning` | Sim | Must |
| RF-07 | `DELETE /query` realiza **exclusão lógica** (campo `status` = `"C"`), com `where` e `returning` | Sim | Must |

### 6.2 Requisitos transversais

| ID | Requisito | Prioridade |
|---|---|---|
| RF-08 | Abstração de banco de dados que permita múltiplos SGBDs. Na v1: **Firebird e PostgreSQL implementados e testados**; Oracle e MySQL considerados no desenho | Must |
| RF-09 | O banco de trabalho é resolvido dinamicamente: consulta ao banco Firebird `credencial`, tabela `EMPRESACREDENCIAL`, por `client_id` + `filial`, validando `client_key`; o campo `CONNECTIONID` traz a URL de conexão do banco de trabalho | Must |
| RF-10 | Respostas de sucesso e erro seguem envelope padronizado (seção 7.4) | Must |
| RF-11 | Datas trafegam em ISO 8601 **sem o `Z`**: `AAAA-MM-DD` ou `AAAA-MM-DDThh:mm:ss` | Must |
| RF-12 | Tags sem uso são omitidas (ex.: sem paginação, não há `pagination`; em GET não há `affectedRows`; em POST/PUT/DELETE não há `pagination`) | Must |
| RF-13 | Códigos de erro (`error.code`) são específicos do problema e **não repetem o status HTTP** (ex.: violação de chave primária, registro cancelado) | Must |
| RF-14 | **[PROPOSTA]** Endpoints operacionais `/health` (liveness) e `/ready` (readiness) para suportar alta disponibilidade | Should |

## 7. Regras de negócio

### 7.1 Exclusão lógica

- **RN-01**: `DELETE` nunca remove fisicamente; executa `UPDATE ... SET status = 'C'` nos registros que atendem ao `where`.
- **RN-02**: `"C"` significa *Cancelado*.
- **RN-03**: consulta a um registro de cadastro com `status = 'C'` pode resultar em HTTP 404 com código de erro específico (ex.: `RECORD_CANCELED`). A forma de identificar essa consulta está na **Q-12**.

### 7.2 Formato de dados

- **RN-04**: todos os arrays do contrato (`fields`, `join`, `where`, `group`, `order`, `having`, `matching`, `returning`) são **listas de strings**.
- **RN-05**: datas em ISO sem `Z`, tanto na entrada quanto na saída.
- **RN-06**: tags não utilizadas não precisam ser informadas na requisição e não são devolvidas na resposta.

### 7.3 Autenticação

- **RN-07**: o JWT deve conter `client_id`, `filial` e `user`.
- **RN-08**: a validação de credenciais usa o banco `credencial` (Firebird). A API não mantém lista própria de clientes.
- **RN-09**: o endpoint `/query` só aceita requisições com JWT válido; `/`, `/version` e `/auth` são públicos.

### 7.4 Respostas

Sucesso (2XX):

```json
{
  "data": [],
  "affectedRows": 1,
  "pagination": { "page": 1, "totalPages": 10 }
}
```

Erro (4XX/5XX):

```json
{
  "error": {
    "message": "",
    "code": "ERROR_CODE",
    "details": []
  }
}
```

## 8. Requisitos não funcionais

| ID | Categoria | Requisito | Meta |
|---|---|---|---|
| RNF-01 | Desempenho | Sobrecarga da API sobre o tempo do banco (parse, validação, geração de SQL, serialização) | **[PROPOSTA]** p95 ≤ 10 ms para consultas simples. Valor final na Q-15 |
| RNF-02 | Desempenho | Throughput por instância | A definir (Q-15) |
| RNF-03 | Escalabilidade | Escala horizontal sem estado local compartilhado entre instâncias | Obrigatório |
| RNF-04 | Disponibilidade | Alta disponibilidade da API | **[PROPOSTA]** 99,9% mensal. Valor final na Q-15 |
| RNF-05 | Resiliência | Timeouts, limites e isolamento entre clientes (um banco lento não derruba os demais) | Obrigatório |
| RNF-06 | Segurança | JWT assinado, segredos fora do código, credenciais de banco nunca logadas, controles do SQL dinâmico | Obrigatório (seção 9) |
| RNF-07 | Portabilidade | Novo SGBD exige apenas novo driver + dialeto, sem alterar casos de uso | Obrigatório |
| RNF-08 | Manutenibilidade | Clean Code, Clean Architecture, regra de dependência verificável | Obrigatório |
| RNF-09 | Testabilidade | Testes unitários, de integração e de contrato em Firebird e PostgreSQL | Obrigatório |
| RNF-10 | Observabilidade | Logs estruturados, métricas, rastreamento e `request_id` por requisição | Obrigatório |
| RNF-11 | Implantação | Entrega por contêiner, configuração por variáveis de ambiente, desligamento gracioso | **[ASSUMIDO]** (Q-16) |

## 9. Segurança (visão de produto)

1. **Autenticação JWT** em nível de aplicação para `/query`.
2. **O contrato aceita fragmentos SQL** em `fields`, `join`, `where`, `group`, `order`, `having` (e `values`/`where` em escrita). Isso é uma decisão de produto que amplia muito a superfície de ataque: um cliente autenticado passa a poder escrever SQL arbitrário. Por isso são requisitos de segurança, não opcionais:
   - análise sintática dos fragmentos, com **lista permitida** de construções e rejeição de DDL, múltiplos comandos, comentários e objetos de sistema;
   - literais extraídos para **parâmetros** vinculados;
   - lista de entidades proibidas (ex.: `EMPRESACREDENCIAL`) e, se aprovado, lista permitida por cliente (Q-07);
   - `where` obrigatório em `PUT` e `DELETE`;
   - limites de tamanho, profundidade, linhas, paginação e tempo de execução;
   - consultas `GET` em transação somente leitura; idealmente com usuário de banco de privilégios mínimos.
3. **`CONNECTIONID`** pode conter credenciais de banco: nunca é devolvido, logado nem colocado no token.
4. **Proteção do `/auth`** contra força bruta (limitação de taxa e mensagens de erro que não revelam qual campo falhou).

## 10. Critérios de aceite da v1

- [ ] `GET /` exibe nome e versão; `GET /version` devolve a mesma versão, extraída do build.
- [ ] `POST /auth` emite JWT com `client_id`, `filial` e `user` para credenciais válidas; rejeita inválidas com código de erro específico.
- [ ] `/query` rejeita requisições sem token, com token inválido ou expirado.
- [ ] GET, POST, PUT e DELETE funcionam em **Firebird e PostgreSQL** com a mesma suíte de testes de contrato.
- [ ] DELETE nunca remove fisicamente; altera `status` para `"C"`.
- [ ] Paginação devolve `page` e `totalPages`; sem paginação, a tag não aparece.
- [ ] Erros devolvem `error.code` específico (PK, registro cancelado, SQL inválido etc.) distinto do status HTTP.
- [ ] Datas aceitas e devolvidas em ISO sem `Z`.
- [ ] Suíte de testes de injeção de SQL passa (nenhum payload do corpus executa fora do permitido).
- [ ] Portões de qualidade na CI: formatação, lint sem avisos, testes e verificação da regra de dependência entre camadas.
- [ ] Teste de carga documenta throughput e latência medidos contra as metas do RNF-01/02.
- [ ] Duas ou mais instâncias atrás de balanceador operam sem estado local; desligamento gracioso não perde requisições em andamento.

## 11. Riscos

| ID | Risco | Impacto | Mitigação |
|---|---|---|---|
| R1 | SQL dinâmico aceito do cliente (injeção, exfiltração, consultas pesadas) | Crítico | Controles da seção 9; ADR de estratégia de validação; testes de segurança; usuário de banco restrito |
| R2 | Suporte a Firebird no ecossistema da linguagem escolhida (drivers menos maduros, bibliotecas nativas, uso síncrono) | Alto | Prova de conceito antecipada; isolar execução bloqueante; plano B documentado |
| R3 | Diferenças entre SGBDs (`RETURNING`, upsert, paginação, tipos, caixa de identificadores) | Alto | Camada de dialetos com matriz de capacidades; emulação quando necessário; testes de contrato por driver |
| R4 | Muitos bancos de clientes simultâneos (pools, conexões abertas) | Alto | Pool por cliente/filial com limites, expiração por inatividade e *bulkhead* |
| R5 | Banco `credencial` indisponível derruba autenticação | Alto | Cache curto de credenciais, timeouts, circuito de proteção, réplica do banco |
| R6 | Requisitos de desempenho/disponibilidade sem números | Médio | Fechar metas na Q-15 antes do plano |
| R7 | Inconsistências no contrato (nomes `page_sise`, mistura snake_case/camelCase, `up_sert`) cristalizarem na v1 | Médio | Resolver na Q-13 antes de publicar |
| R8 | `CONNECTIONID` com credenciais em texto puro no banco `credencial` | Médio | Tratar como segredo; avaliar criptografia (Q-04) |

## 12. Questões em aberto

Prioridade: **B** bloqueante para o plano, **I** importante, **M** menor. A coluna *Padrão assumido* é o que `spec.md` considera enquanto não houver resposta.

| ID | Pri. | Questão | Padrão assumido |
|---|---|---|---|
| Q-01 | B | Linguagem/stack da implementação? | **Rust** (Tokio + Axum), conforme o contexto da conversa |
| Q-02 | B | Confirma o modelo de **SQL livre** nos arrays? Aceita validação por parser, lista de entidades proibidas e extração de literais para parâmetros? | Sim, com os controles da seção 9 |
| Q-03 | B | Onde são validados `user` e `password`? No banco de trabalho (qual tabela e algoritmo de hash?) ou no banco `credencial`? | No banco de trabalho; tabela e hash a informar |
| Q-04 | I | Formato exato de `CONNECTIONID` (esquema, usuário/senha embutidos, parâmetros)? Pode estar criptografado? | URL `esquema://usuario:senha@host:porta/banco?parametros`, em texto puro |
| Q-05 | I | Colunas reais de `EMPRESACREDENCIAL` e como `CLIENT_KEY` é armazenada (texto, hash)? | `CLIENT_ID`, `FILIAL`, `CLIENT_KEY`, `CONNECTIONID`; chave comparada em tempo constante |
| Q-06 | I | JWT: algoritmo, expiração, uso de refresh? | HS256, segredo por ambiente, validade 1 h, sem refresh |
| Q-07 | I | Existe lista de entidades (e campos) permitidos por cliente? | Não; qualquer entidade exceto lista de proibidas configurável |
| Q-08 | I | A API deve impor filtro por `filial` automaticamente nas consultas? | Não; `filial` vai só no token e na resolução do banco |
| Q-09 | B | Semântica de `matching`, `up_sert`, `children`: como o filho recebe a chave do pai? Lote em array é atômico (tudo ou nada)? | `matching` = colunas de casamento do upsert; filhos herdam colunas indicadas; lote atômico em uma transação |
| Q-10 | I | Versões-alvo de Firebird, PostgreSQL, Oracle e MySQL? | Firebird 4+ (ou 3 com ressalvas), PostgreSQL 14+, Oracle 12c+, MySQL 8+ |
| Q-11 | I | `PUT`/`DELETE` sem `where`: permitir? | Rejeitar com `QUERY_WHERE_REQUIRED` |
| Q-12 | B | Como a API sabe que um GET é consulta de **registro único** para responder 404 + `RECORD_CANCELED`? | Campo opcional na requisição indicando expectativa de um registro; listagens não filtram `status` automaticamente |
| Q-13 | I | Padronização de nomes: `page_sise` é `page_size`? Entrada em snake_case e saída em camelCase (`affectedRows`, `totalPages`) é intencional? `up_sert` fica assim? | `page_size`; mantidos os nomes do pedido (snake_case na entrada, camelCase na saída) |
| Q-14 | I | Formato de saída: `NUMERIC/DECIMAL` como número ou texto? Nomes de colunas em minúsculas? `BLOB`? Charset? | Decimais como texto; colunas em minúsculas; `BLOB` fora da v1; UTF-8 |
| Q-15 | B | Metas numéricas: requisições/s, latência p95, disponibilidade, nº de clientes/filiais simultâneos, conexões por banco? | Propostas do RNF-01 e RNF-04 |
| Q-16 | I | Ambiente de implantação (contêiner/Kubernetes, VM, Windows)? | Contêiner Linux atrás de balanceador |
| Q-17 | M | Aprova `/health`, `/ready` e `/metrics` (RF-14)? | Sim |
| Q-18 | I | Limites padrão: tamanho de corpo, `page_size` máximo, timeout, limite de linhas? | Corpo 1 MB, `page_size` máx. 1000, timeout 30 s, teto de 10 000 linhas por resposta |
| Q-19 | M | Aplicações cliente rodam em navegador (CORS) ou só servidor a servidor? | Servidor a servidor; CORS desabilitado por padrão |
| Q-20 | M | `client_id` segue formato CNPJ (14 dígitos) e deve ser validado como tal? | Apenas texto não vazio, sem validação de formato |

## 13. Evoluções futuras (pós v1)

- Drivers Oracle e MySQL, usando os mesmos testes de contrato.
- Publicação de especificação OpenAPI.
- Refresh token e revogação de tokens.
- Limitação de taxa por cliente.
- Lista permitida de entidades/campos por cliente.
- Cache de metadados e, opcionalmente, de consultas.

## 14. Glossário

| Termo | Significado |
|---|---|
| Banco `credencial` | Banco Firebird que contém `EMPRESACREDENCIAL`, usado na autenticação |
| Banco de trabalho | Banco do cliente onde `/query` executa; descoberto via `CONNECTIONID` |
| Entidade | Tabela ou view alvo da operação (`entity`) |
| Filial | Subdivisão do cliente; compõe a chave de credencial junto com `client_id` |
| Exclusão lógica | Marcação `status = 'C'` em vez de remoção física |
| Dialeto | Conjunto de regras de geração de SQL de um SGBD |
