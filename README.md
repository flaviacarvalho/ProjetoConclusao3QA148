# Projeto de Conclusão 3 — Automação de API com Postman

Projeto da Iterasys, turma 148. A collection testa o cadastro do gato Bichento e da usuária Hermione Granger, a criação da ordem de venda e as consultas do animal e da ordem. [Swagger Petstore v2](https://petstore.swagger.io/v2/swagger.json)

[Vídeo da execução (2min40s)](https://flaviacarvalho.github.io/ProjetoConclusao3QA148/video.html) · [Workspace público no Postman](https://www.postman.com/flaviacarvalho-a54a68a5-9037074/projetoconclusao3qa148/overview)

## Requisitos

- Postman com acesso ao Collection Runner.
- Conexão com a API pública Swagger Petstore v2.
- Arquivo JSON da collection. [Baixar collection](https://raw.githubusercontent.com/flaviacarvalho/ProjetoConclusao3QA148/main/ProjetoConclusao3QA148.postman_collection.json)

## Como executar

1. Salve o JSON da collection. No workspace do Postman, abra **Import** e selecione o arquivo. [Importação no Postman](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data)
2. Abra a collection e selecione **Run**. No Collection Runner, escolha a execução funcional local, mantenha os itens 3.1 a 3.5 na ordem e configure **1 iteração**. Deixe o seletor em **No Environment**. [Configuração do Collection Runner](https://learning.postman.com/docs/tests-and-scripts/running-collections/intro-to-collection-runs/configure-collection-run/)
3. Inicie a execução e confira o resumo e os testes de cada requisição. Para executar individualmente, abra cada requisição na mesma ordem e use **Send**.

A collection já contém a URL base e repassa os IDs do animal e da ordem entre as requisições.

## Resultados

Em 10/12/2026, a execução individual e as duas execuções pelo Collection Runner tiveram os mesmos resultados por item.

| Item | HTTP | Aprovados | Reprovados |
| --- | --- | ---: | ---: |
| 3.1 — Cadastrar Bichento | 200 | 2 | 0 |
| 3.2 — Cadastrar Hermione Granger | 200 | 2 | 0 |
| 3.3 — Criar a ordem de venda | 200 | 2 | 0 |
| 3.4 — Consultar o status do Bichento | 200 | 2 | 1 |
| 3.5 — Consultar a ordem de venda | 200 | 2 | 0 |
| **Total por execução** | | **10** | **1** |

| Execução | Ordem | Aprovados | Reprovados |
| --- | ---: | ---: | ---: |
| Requisições enviadas individualmente | 7 | 10 | 1 |
| Collection Runner (evidência) | 4 | 10 | 1 |
| Collection Runner (vídeo) | 6 | 10 | 1 |

Cada rodada do Runner teve uma iteração, 11 testes, zero ignorados e zero erros de execução. A rodada da captura durou 1,926 s, com média de 247 ms por resposta. A rodada do vídeo durou 10,492 s, com média de 497 ms e intervalo de 1.500 ms configurado entre requisições. [Captura do Collection Runner](evidencia-execucao-postman.png)

## Observações

- O cadastro de Hermione retornou HTTP 200 e uma mensagem. A verificação do item 3.2 cobre a resposta do cadastro. Os dados armazenados ficaram sem verificação por consulta independente.
- Bichento permaneceu com status `available` após o pedido nas três execuções. O teste de negócio do item 3.4 esperava `sold` e reprovou nas três. A ordem foi criada e consultada, mas o retorno da ordem não identifica a compradora.
- Na execução individual e na gravada, a ordem retornou `placed` e `complete: false` tanto na criação quanto na consulta. Como o pedido ainda estava em aberto, o resultado é insuficiente para confirmar um defeito da API.
- A API é pública e compartilhada. Os resultados podem variar entre execuções, inclusive por conflito na faixa de IDs de ordem de 1 a 10.
