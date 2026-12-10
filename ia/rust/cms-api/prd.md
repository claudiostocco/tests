# cmsapi — Requisitos do produto (v1)

**Estado:** proposta para análise. O contrato técnico e as decisões em aberto estão em [spec.md](spec.md).

## Objetivo e público

Permitir que aplicações clientes consultem e mantenham dados da sua empresa e filial por um único contrato REST, sem conhecer a URL de conexão nem adaptar cada chamada ao dialeto do banco de trabalho. A API deve atender chamadas concorrentes e continuar disponível durante a substituição de uma instância do serviço.

## Escopo e critérios de aceite

| ID | Necessidade | Aceite da v1 |
|---|---|---|
| RF01 | Identificar a aplicação sem autenticação | `GET /` exibe cmsapi e a versão em HTML. `GET /version` informa a mesma versão em JSON. Uma nova versão do pacote aparece nas duas rotas sem editar os handlers. |
| RF02 | Autenticar o cliente no contexto correto | `POST /auth` valida empresa, filial e chave no Firebird `credencial`, resolve o banco de trabalho e autentica o usuário conforme regra a confirmar. O JWT identifica `client_id`, `filial` e `user`. Credenciais inválidas não geram token. |
| RF03 | Consultar dados | `GET /query` autenticado aceita projeção, alias, subconsulta, junção, filtros, agrupamento, ordenação, filtro de grupos e paginação opcional. `data` é sempre uma lista. |
| RF04 | Inserir dados relacionados | `POST /query` aceita um registro ou lote, filhos, inserção com atualização opcional por chave e seleção de campos de retorno. Uma falha em um filho ou item não deixa gravação parcial. |
| RF05 | Atualizar e cancelar | `PUT /query` altera os campos solicitados dos registros selecionados; `DELETE /query` mantém o registro e marca `status = 'C'`. |
| RF06 | Tratar os resultados programaticamente | Leituras paginadas informam página e total de páginas; escritas informam quantidade afetada. Erros têm código funcional estável e não expõem credenciais ou SQL interno. |
| RF07 | Isolar empresas e filiais | Um token só permite operações no seu contexto e sobre entidades e campos autorizados, inclusive em junções e subconsultas. |
| RF08 | Oferecer portabilidade verificável | A mesma suíte de contrato passa usando Firebird e PostgreSQL como bancos de trabalho; o cadastro de credenciais permanece em Firebird nos dois cenários. |

## Qualidade e limites da entrega

- **Desempenho:** medir vazão, latência p95/p99 e erros com carga concorrente representativa, discriminando autenticação, leitura simples, consulta paginada e escrita. Volume, concorrência, infraestrutura e limites de aceite devem ser pactuados antes da homologação.
- **Disponibilidade:** distribuir chamadas entre réplicas sem afinidade de sessão. Validar continuidade em janela de manutenção e recuperação após indisponibilidade de banco. A disponibilidade depende também do cadastro de credenciais e dos bancos de trabalho; definir com operação a meta mensal, a janela de medição e o tempo de recuperação.
- **Manutenibilidade:** aplicar Clean Architecture e Clean Code; acrescentar um dialeto sem alterar os contratos públicos ou incorporar particularidades do fornecedor aos casos de uso.
- **Evolução:** prever adaptadores para Oracle e MySQL. Suporte homologado a esses dois bancos não integra a v1. Esta entrega é documental; implementação, infraestrutura e execução de testes são etapas posteriores.
