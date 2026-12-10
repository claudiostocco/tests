# Persona
Atue como um analista de requisitos/arquitetura senior.

# Objetivo
Crie dois arquivos, um prd.md (Requisitos do produto) e um para especificações (spec.md).

# Descrição
Uma API Rest de alto desempenho e alta disponibilidade.

## Nome
- cmsapi

## Detalhes
1 - Abstração de banco de dados, ou seja, pode conectar com multiplos SGDBs (Firebird, PostgreSQL, Oracle, MySql) (Já considerar compatibilidade e incluir testes para Firebird e PostgreeSQL na primeira versão).
2 - Usar Clean Code e Clean Architeture.

## endpoints
A primeira versão deve incluir:
1 - "/" -> HTML com apresentação da aplicação, incluindo nome e versão (Sem auth)
2 - "/version" -> Retorna versão em json, versão deve vir da aplicação não de constante (Sem auth)
3 - "/auth" -> Método POST para autenticação, recebe um corpo json e retorna o token JWT em json.

**Corpo**
O client_id, filial e user devem fazer parte do token jwt.
```json
{
    "client_id": "12345678000100",
    "client_key": "",
    "filial": 1,
    "user": "",
    "password": ""
}
```

4 - "/query" -> Endpoint curinga, métodos GET, POST, PUT e DELETE. Corpo e retorno em json. (Com auth)
#### Metodo GET
Método para realizar consultas no banco de dados, recebe um corpo json com o schema, processa, gera a consulta correspondente e devolve o resultado como um array json.
- Todos os arrays são listas de string;
- Não é necessário informar a tag não usada (Ex.: Se não tiver paginação não informa a tag "pagination")
- Datas devem ser passadas sempre no formato ISO sem o "Z" ("AAAA-MM-DD" ou "AAAA-MM-DDThh:mm:ss").

**Corpo**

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
    "pagination": {
        "page_sise": 0,
        "page": 0
    }
}
```

#### Metodo POST
Método para inserir dados no banco de dados, recebe um corpo json com o schema, processa, executa a inserção correspondente e devolve o resultado em json.

**Corpo**

```json
{
    "entity": "",
    "values": {"field1": "value", "field2": 0},
    "matching": [],
    "returning": [],
    "up_sert": false,
    "children": [{}]
}
ou
[
    {
        "entity": "",
        "values": {"field1": "value", "field2": 0},
        "matching": [],
        "returning": [],
        "children": [{}]
    }
]
```

#### Metodo PUT
Método para alterar dados no banco de dados, recebe um corpo json com o schema, processa, executa a update correspondente e devolve o resultado em json.

**Corpo**

```json
{
    "entity": "",
    "values": {"field1": "value", "field2": 0},
    "where": [],
    "returning": []
}
```

#### Metodo DELETE
Método para excluir dados no banco de dados, recebe um corpo json com o schema, processa, executa a deleção correspondente e devolve o resultado em json.
As deleções não serão fisicas, somente altera o campo "status" para "C" (Canceledo).

**Corpo**

```json
{
    "entity": "",
    "where": [],
    "returning": []
}
```

### Retorno
Todos os métodos devem retornar json, como segue:
- Para o método GET incluir "pagination" caso tenha informado paginação (Não incluir "affectedRows").
- Para POST/PUT/DELETE incluir "affectedRows" com a quantidade de resgistros afetados (Não incluir "pagination").

Sucesso (Status 2XX):
```json
{
    "data": [],
    "affectedRows": 1,
    "pagination": {
        "page": 1,
        "totalPages": 10
    }
}
```

- O código do erro ("code") não deve ser repetição do statusCode do http, ele deve ser um código para especificar o erro, como erros de chave primária em caso de inserção de registros, erros de SQL pode-se especificar o que aconteceu, por exemplo se estiver consultando um registro de cadastro que está com STATUS "C" (cancelado), pode-se retornar o statusCode http 404 e um código de erro específico para indicar que é registro cancelado.

Erro (Status 4XX, 5XX):
```json
{
    "error": {
        "message": "",
        "code": "ERROR_CODE",
        "details": []
    }
}
```

## Segurança
1 - Autenticação a nível de aplicação usando JWT
2 - Para gerar o token JWT deve conectar-se ao banco de dados (Firebird) "credencial", que contem a tabela "EMPRESACREDENCIAL". Nesta tabela consulta pelo "client_id" e "filial" e valida pelo "client_key". Nesta tabela enconta-se o campo "CONNECTIONID" onde tem a url de conexão com o banco de dados de trabalho.

# Não Faça
Não implemente código neste momento, apenas documentação inicial para analise.
Não leia a pasta temp.

# Intruções
Me faça perguntas se necessário.