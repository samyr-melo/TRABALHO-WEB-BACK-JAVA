# Padaria Medeiros - API REST

API REST desenvolvida em Java 17 e Spring Boot para o trabalho de Desenvolvimento Web Back-End da UNINTER.

## Tecnologias

- Java 17+
- Spring Boot 3
- Spring Web
- Spring Data JPA
- Maven
- Banco H2

## Como executar

```powershell
cd baozi-store
mvn spring-boot:run
```

A API ficara disponivel em `http://localhost:8080`.

- H2 Console: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:baozistore`
- Usuario: `sa`
- Senha: vazia

## Situacao ficticia

A Padaria Medeiros e uma pequena loja que vende paozinhos chineses. Inicialmente, a loja comercializa apenas o produto **Baozi Tradicional** por **R$ 8,50** a unidade.

O cliente cadastrado no estudo de caso e **Samyr Melo5171129**, registrado em **2026-11-29**.

No exemplo, o cliente compra **4 unidades** de Baozi Tradicional. Como o produto custa R$ 8,50 por unidade, o valor total da compra e **R$ 34,00**.

Suponha que os registros gerados pelo banco sejam:

| Entidade | ID | Dados |
|---|---:|---|
| Cliente | 1 | Samyr Melo5171129, clienteDesde 2026-11-29 |
| Produto | 1 | Baozi Tradicional, preco 8.50, estoque true |
| Pedido | 1 | clienteId 1, produtoId 1, quantidade 4 |

O valor total de R$ 34,00 e calculado para explicacao da situacao, pois nao existe no modelo solicitado nem no banco de dados.

## Payloads JSON

### Criar cliente

```http
POST /clientes
Content-Type: application/json
```

```json
{
  "nome": "Samyr Melo5171129",
  "clienteDesde": "2026-11-29"
}
```

Resposta esperada: `201 Created`, com ID gerado (exemplo: `1`).

### Criar produto

```http
POST /produtos
Content-Type: application/json
```

```json
{
  "nome": "Baozi Tradicional",
  "preco": 8.50,
  "estoque": true
}
```

Resposta esperada: `201 Created`, com ID gerado (exemplo: `1`).

### Criar pedido valido

```http
POST /pedidos
Content-Type: application/json
```

```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 4
}
```

Resposta esperada: `201 Created`.

### Criar pedido com ID inexistente

```json
{
  "clienteId": 999,
  "produtoId": 1,
  "quantidade": 2
}
```

Resposta esperada: `400 Bad Request`, pois o `clienteId` nao existe.

## Endpoints

| Recurso | Metodo | Endpoint | Resposta |
|---|---|---|---|
| Clientes | POST | `/clientes` | 201 |
| Clientes | GET | `/clientes` | 200 |
| Clientes | GET | `/clientes/{id}` | 200 ou 404 |
| Clientes | PUT | `/clientes/{id}` | 200 ou 404 |
| Clientes | DELETE | `/clientes/{id}` | 204 ou 404 |
| Produtos | POST | `/produtos` | 201 |
| Produtos | GET | `/produtos` | 200 |
| Produtos | GET | `/produtos/{id}` | 200 ou 404 |
| Produtos | PUT | `/produtos/{id}` | 200 ou 404 |
| Produtos | DELETE | `/produtos/{id}` | 204 ou 404 |
| Pedidos | POST | `/pedidos` | 201 ou 400 |
| Pedidos | GET | `/pedidos` | 200 |
| Pedidos | GET | `/pedidos/{id}` | 200 ou 404 |
| Pedidos | PUT | `/pedidos/{id}` | 200, 400 ou 404 |
| Pedidos | DELETE | `/pedidos/{id}` | 204 ou 404 |

## Entidades

- `Produto`: `id`, `nome`, `preco`, `estoque`
- `Cliente`: `id`, `nome`, `clienteDesde`
- `Pedido`: `id`, `clienteId`, `produtoId`, `quantidade`

## Diagrama de Caso de Uso

O diagrama UML em PlantUML esta em `docs/caso-de-uso.puml`; instrucoes para exporta-lo para imagem estao em `docs/caso-de-uso.md`.

## Checklist para o PDF

1. [ ] Adicionar a situacao ficticia e os dados de Nome+RU, produto e pedido.
2. [ ] Inserir o diagrama de Caso de Uso UML.
3. [ ] Especificar as entidades, campos e todos os endpoints.
4. [ ] Capturar no Postman:
   - POST de cliente, produto e pedido;
   - GET geral de clientes, produtos e pedidos;
   - GET por ID de cada entidade;
   - PUT opcional;
   - DELETE de cada entidade;
   - erro 400 de pedido com ID inexistente.
5. [ ] Publicar o projeto no GitHub e inserir o link no PDF.

Recomendacao de organizacao do PDF:

- Entidades JPA: 2,0 pontos
- Endpoints REST: 2,0 pontos
- Banco H2: 1,0 ponto
- Prints do Postman: 2,0 pontos
- PDF organizado: 1,0 ponto
- Clareza da situacao: 1,0 ponto
- Diagrama UML: 1,0 ponto
