# cmsapi — Especificação inicial da v1

Complementa o [PRD](prd.md). Os arquivos `schema/select.json`, `schema/insert.json`, `schema/update.json` e `schema/delete.json` são referências de formato; valores vazios ilustrativos não são valores padrão. As regras de validação e decisões operacionais abaixo são propostas para homologação.

## Transporte e autenticação

| Método e caminho | Entrada | Sucesso |
|---|---|---|
| `GET /` | Pública, sem corpo | `200 text/html`, apresentação com nome `cmsapi` e versão |
| `GET /version` | Pública, sem corpo | `200 application/json`, por exemplo `{"version":"0.1.0"}` |
| `POST /auth` | Pública, JSON de credenciais | `200 application/json`, `{"token":"<JWT>"}` |
| `GET`, `POST`, `PUT`, `DELETE /query` | `Authorization: Bearer <JWT>` e corpo `application/json` | `200 application/json`, envelope abaixo |

As duas rotas públicas de apresentação usam a versão do pacote da aplicação em execução (metadado de build derivado de `package.version` do `Cargo.toml`), sem literal de versão duplicado no código.

Exemplo de corpo de `POST /auth`:

```json
{"client_id":"12345678000100","client_key":"chave-exemplo","filial":1,"user":"ana","password":"senha-exemplo"}
```

1. Exigir os cinco campos: `filial` inteira, demais campos strings não vazias. Preservar zeros iniciais de `client_id`.
2. Conectar ao Firebird `credencial` com credencial do serviço. Localizar uma única linha em `EMPRESACREDENCIAL` por `client_id` e `filial`, validar `client_key` e obter a URL do banco de trabalho de `CONNECTIONID`. Duplicidade é erro de configuração; não escolher a primeira linha.
3. Validar `user` e `password` por uma porta de autenticação de usuário. A fonte dessa validação está pendente; sem validação positiva, não emitir JWT. Não distinguir chave, empresa ou senha inválida na mensagem pública.
4. Assinar o JWT com claims `client_id`, `filial`, `user`, emissão, expiração, emissor e audiência. Nas rotas protegidas validar assinatura, algoritmo permitido, emissor, audiência e validade. Resolver a conexão do lado do servidor pelo contexto autenticado. Nunca incluir `client_key`, `password` ou `CONNECTIONID` no token, resposta ou log. Usar TLS, segredos externos e limitação de tentativas de autenticação.

## Leitura: `GET /query`

```json
{
  "entity":"pedido",
  "alias":"p",
  "fields":["p.id","p.data","(select max(i.valor) from item i where i.pedido_id = p.id) as maior_item"],
  "join":["inner join cliente c on c.id = p.cliente_id"],
  "where":["p.data >= '2026-12-01'","c.nome is not null"],
  "order":["p.data desc","p.id"],
  "pagination":{"page_sise":20,"page":1}
}
```

- `entity` é obrigatória. `alias` é string opcional. `fields`, `join`, `where`, `group`, `order` e `having` são listas de strings; omitir cláusulas não usadas. Sem `fields`, usar a projeção padrão autorizada da entidade. Combinar os itens de `where` por `AND`, assim como os de `having`, preservando os parênteses de cada expressão. `group` identifica expressões de agrupamento; `having` filtra o resultado agregado.
- Datas usam `AAAA-MM-DD` ou `AAAA-MM-DDThh:mm:ss`, sem `Z` ou deslocamento. Validar calendário e tipo do campo antes de converter para parâmetro do driver. Aplicar a mesma regra a escritas e serialização de campos temporais.
- A paginação é opcional. Preservar a grafia **`page_sise`** do contrato inicial. Quando presente, exigir tamanho e página inteiros positivos, página inicial 1; zero é inválido. Completar a ordenação com chave única do resultado para desempate; se não houver ordenação determinística possível, rejeitar a paginação. `totalPages` é o teto do total de linhas **do resultado filtrado e agrupado**, antes do recorte, dividido pelo tamanho. Contagem e dados devem refletir a mesma visão transacional. Página além do fim retorna `data: []`.
- `GET` leva corpo por requisito de contrato. Homologar os clientes e o caminho completo (proxy, balanceador e servidor) com duas consultas diferentes na mesma URL; não servir respostas de cache compartilhado (`Cache-Control: no-store`). Clientes que não enviam corpo em GET não atendem a esse contrato.

## Escritas: `/query`

`entity` identifica recurso cadastrado no catálogo da API. `values` é um objeto não vazio cujas chaves são campos graváveis e cujos valores são escalares JSON ou `null`, conforme tipo e nulabilidade. `matching`, `where` e `returning` são listas de strings. O lote e `children` são listas de **objetos**.

| Método | Corpo ilustrativo | Semântica |
|---|---|---|
| POST | `{"entity":"pedido","values":{"numero":"P1"},"matching":["numero"],"up_sert":true,"returning":["id"],"children":[{"entity":"item","values":{"valor":10}}]}` | Aceitar objeto ou array não vazio de objetos desse formato. Por padrão `up_sert` é falso: inserir e reportar conflito de unicidade. Se verdadeiro, exigir `matching` correspondente a chave única autorizada no contexto, com valores presentes e não nulos; atualizar se a chave existir, inserir caso contrário, inclusive sob concorrência. |
| PUT | `{"entity":"pedido","values":{"numero":"P2"},"where":["id = 42"],"returning":["numero"]}` | Atualizar somente os campos informados, respeitando filtro, contexto e permissões. |
| DELETE | `{"entity":"pedido","where":["id = 42"],"returning":["id","status"]}` | Atualizar somente registros ativos para `status = 'C'`; nunca emitir exclusão física nem cancelar filhos implicitamente. |

Proposta para filhos: o catálogo declara a relação entre pai e filho e o mapeamento da chave gerada para a chave estrangeira. Gravar o pai primeiro, propagar a chave no servidor e rejeitar relação ambígua ou valor conflitante. Executar todo o corpo de uma escrita na mesma transação do banco de trabalho; falha em qualquer etapa implica rollback integral.

Exigir `where` não vazio e restritivo no PUT/DELETE; rejeitar filtros constantes que equivalham a alterar toda a entidade. O escopo de empresa/filial é obrigatório e independente desse filtro. Para entidades canceláveis, excluir cancelados das leituras e mutações ordinárias. Proposta: em busca pontual por chave única, se o registro existe no escopo autorizado mas foi cancelado, responder `404 RECORD_CANCELED`; consultas de coleção sem resultados retornam sucesso vazio. Não revelar existência fora do escopo.

## Respostas de `/query`

| Situação | Exemplo |
|---|---|
| GET sem paginação | `{"data":[{"id":42}]}` |
| GET paginado | `{"data":[{"id":42}],"pagination":{"page":1,"totalPages":10}}` |
| Escrita com retorno | `{"data":[{"id":42,"status":"C"}],"affectedRows":1}` |
| Escrita sem campos de retorno | `{"data":[],"affectedRows":1}` |

`data` é sempre array. GET nunca inclui `affectedRows`; escrita nunca inclui `pagination`. Proposta: `affectedRows` soma as linhas alvo processadas com sucesso, inclusive filhos, uma por operação de inserção, atualização ou cancelamento, independentemente de `returning`; sem correspondência, zero. `returning` projeta os valores **após** a operação. Para lotes e filhos, concatenar em `data` apenas projeções solicitadas, na sequência de processamento (pai antes dos filhos, raízes na ordem de entrada).

Erros usam um único envelope, inclusive nas falhas de autenticação:

```json
{"error":{"message":"Já existe registro com essa chave primária.","code":"PRIMARY_KEY_CONFLICT","details":[]}}
```

| HTTP | Exemplos de `error.code` | Condição |
|---|---|---|
| 400 / 422 | `INVALID_JSON` / `INVALID_QUERY` | JSON malformado / forma, expressão, tipo ou paginação inválidos |
| 401 | `INVALID_CREDENTIALS`, `INVALID_TOKEN` | Falha de autenticação ou bearer ausente, inválido ou expirado |
| 403 | `ACCESS_DENIED` | Operação ou recurso fora das permissões |
| 404 | `RECORD_CANCELED` | Busca pontual de registro cancelado dentro do escopo |
| 409 | `PRIMARY_KEY_CONFLICT`, `UNIQUE_CONFLICT`, `FOREIGN_KEY_CONFLICT` | Violação de integridade identificada pelo adaptador |
| 429 / 503 | `RATE_LIMITED` / `DATABASE_UNAVAILABLE` | Limite de chamadas / dependência indisponível |
| 500 | `INTERNAL_ERROR` | Falha não classificada |

`details` é lista de mensagens de validação seguras, vazia quando não aplicável. Traduzir erros nativos para códigos de domínio; não retornar SQL, endereço de banco ou stack trace.

## Arquitetura e operação

- **Interface HTTP:** extrair contexto JWT, validar formato e delegar a casos de uso. **Aplicação:** autenticar, consultar, gravar e cancelar usando portas de catálogo, credenciais, executor de consultas, transação e tokens. **Domínio:** regras de escopo, tipos, cancelamento e representação estruturada das operações; sem dependências de HTTP ou driver. **Infraestrutura:** implementar portas, pools, tradução por dialeto e mapeamento de erros. Dependências de código apontam para dentro; manter módulos coesos e regras compartilhadas em um único lugar.
- Interpretar as strings como uma linguagem restrita: analisar identificadores, operadores, comparações, testes de nulo, junções, agregações e subconsultas suportadas em uma árvore validada. Resolver tabelas, aliases e campos contra catálogo e permissões em cada nível; aplicar escopo também às fontes secundárias. Vincular literais como parâmetros e gerar identificadores apenas do catálogo. Rejeitar construções desconhecidas, comentários e múltiplos comandos; nunca concatenar fragmentos recebidos.
- Firebird e PostgreSQL implementam as mesmas portas. Cada adaptador trata parâmetros, paginação, chaves geradas, upsert atômico, retorno e isolamento conforme a versão homologada. Oracle e MySQL entram posteriormente pela mesma interface. A conexão central de credenciais é separada dos pools de trabalho.
- Réplicas HTTP sem estado atrás de balanceador, chaves de verificação compartilhadas com rotação, verificação de prontidão e drenagem de conexões no desligamento. Limitar pools por destino e conexões totais; isolar contextos ao reutilizar conexões. Fixar limites configuráveis de corpo, linhas, lote, profundidade e tempo de consulta; rejeitar excesso sem truncar silenciosamente o resultado. Não repetir automaticamente escritas de resultado incerto.
- Medir latência por rota e adaptador, saturação dos pools, timeouts e erros por código; correlacionar eventos por ID de requisição sem registrar corpos sensíveis. Redundância da API não cobre falha do Firebird central: prever failover do cadastro e recuperação dos bancos de trabalho no plano operacional.

## Homologação e decisões pendentes

Executar a mesma suíte por HTTP contra **bancos reais** de trabalho Firebird e PostgreSQL, com o Firebird `credencial` apontando para cada destino. Comparar status, tipos, envelopes e estado persistido:

1. Página e versão sem token; emissão e claims; senha/chave inválidas; token expirado; destinos distintos e isolamento de filiais, inclusive em join e subconsulta.
2. Datas válidas e inválidas, projeção correlacionada, agrupamento com `having`, páginas estáveis e vazias; validar GET com corpo pelo balanceador.
3. Inserção simples, lote com filhos, rollback por conflito no último filho, upserts simultâneos da mesma chave, `returning` e contagem também em atualização sem mudança de valor.
4. PUT/DELETE sem filtro rejeitados; verificar no banco que a linha cancelada permanece com `status = 'C'`; distinguir coleção vazia, cancelado e acesso fora do escopo. Comparar códigos de integridade entre dialetos.
5. Medir carga e percentis por cenário do PRD; retirar uma réplica sob carga e interromper cada dependência de banco separadamente, verificando erros, recuperação dos pools e ausência de gravações parciais.

**Para decisão antes da implementação:** identificar a fonte e a política de validação de `user/password`, o formato e a proteção de `client_key` e `CONNECTIONID`; definir catálogo inicial, relações, permissões e regras de segregação para bases compartilhadas. Homologar versões dos SGBDs, semântica proposta de filhos/contagem/cancelados, limites operacionais, duração do JWT e metas quantitativas do PRD.
