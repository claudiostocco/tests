# Persona
Atue como um analista de requisitos/arquitetura senior.

# Objetivo
Crie dois arquivos, um prd.md (Requisitos do produto) e um para specificações tecnicas (Focado nas tecnoligias).

# Descrição
Uma API Rest escrita em Rust de alto desempenho.

## Nome
- Titulo: CMS Systems
- Nome app: cmsapi

## Detalhes
1 - Abstração de banco de dados, ou seja, pode conectar com multiplos SGDBs (Firebird, PostgreSQL, Oracle, MySql) (Já implementar compatibilidade para Firebird e PostgreeSQL na primeira versão).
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

**Corpo**

```json
{
    "alias": "",
    "fields": [],
    "join": [],
    "where": [],
    "group": [],
    "order": [],
    "having": [],
    "page_sise": 0,
    "page": 0
}
```

#### Metodo POST
Método para inserir dados no banco de dados, recebe um corpo json com o schema, processa, executa a inserção correspondente e devolve o resultado em json.

**Corpo**

```json
{
    "values": {},
    "matching": [],
    "returning": [],
    "up_sert": flase,
    "children": [{}]
}
ou
[
    {
        "values": {},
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
    "values": {},
    "where": [],
    "returning": []
}
```

#### Metodo DELETE
Método para excluir dados no banco de dados, recebe um corpo json com o schema, processa, executa a deleção correspondente e devolve o resultado em json.

**Corpo**

```json
{
    "where": [],
    "returning": []
}
```

### Retorno
Todos os métodos devem retornar json, como segue:
```json
{
    
}
```


## Segurança
1 - Autenticação a nível de aplicação usando JWT

# Não Faça
Não implemente código neste momento, apenas documentação inicial para analise.