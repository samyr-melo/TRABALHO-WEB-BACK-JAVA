# Situcao Ficticia - Padaria Medeiros

A Padaria Medeiros e uma pequena loja ficticia especializada na venda de paozinhos chineses. Na fase inicial do sistema, o estabelecimento comercializa apenas o **Baozi Tradicional**, registrado com preco unitario de **R$ 8,50** e disponibilidade de estoque **true**.

Foi registrado o cliente **Samyr Melo5171129**, com a data de cadastro **29/11/2026**. Esse cliente realizou um pedido de **4 unidades** do Baozi Tradicional. Considerando o preco unitario de R$ 8,50, o valor total da compra foi R$ 34,00.

Para os testes no Postman, assumindo um banco H2 recem-iniciado, os registros criados sao, de forma ordenada:

1. Cliente com nome `Samyr Melo5171129` e `clienteDesde` igual a `2026-11-29`, gerando ID 1.
2. Produto com nome `Baozi Tradicional`, preco `8.50` e estoque `true`, gerando ID 1.
3. Pedido com `clienteId` igual a 1, `produtoId` igual a 1 e quantidade igual a 4, gerando ID 1.

Os IDs sao gerados pelo banco e podem ser diferentes se ja existirem registros. A colecao Postman guarda automaticamente os IDs retornados pelos POSTs e usa esses valores nas consultas, atualizacoes e exclusoes.

Esse texto deve acompanhar prints das respostas `201 Created` das requisicoes POST, alem dos testes gerais e por ID.
