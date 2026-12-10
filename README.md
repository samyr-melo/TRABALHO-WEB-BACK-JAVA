# 🥟 Padaria Medeiros | API REST em Java

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![H2](https://img.shields.io/badge/H2_Database-004088?style=for-the-badge)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

## Sobre o projeto

API REST para uma loja fictícia de **baozi** (pãozinho chinês recheado), a **Padaria Medeiros**. A API permite cadastrar **clientes**, **produtos** e **pedidos**, com todas as operações de um CRUD.

### Para que serve

- **Gerenciar o catálogo:** cadastrar produtos com preço e disponibilidade em estoque.
- **Gerenciar clientes:** registrar clientes e a data em que começaram a comprar.
- **Registrar pedidos:** ligar um cliente a um produto, com a quantidade comprada.
- **Servir de back-end** para um site, aplicativo ou sistema de caixa da loja.

### Por que este projeto existe

Desenvolvido para a disciplina de **Desenvolvimento Web Back-End** da **UNINTER**, com o objetivo de praticar a construção de APIs REST com Java e Spring Boot: rotas, códigos de status HTTP, persistência com JPA e documentação de testes.

## ✨ Funcionalidades

- CRUD completo de clientes, produtos e pedidos
- Validação de pedidos: o cliente e o produto informados precisam existir
- Respostas com os códigos HTTP corretos (`201`, `200`, `204`, `400` e `404`)
- Banco H2 em memória, sem nada para instalar
- Console do H2 para consultar os dados pelo navegador
- Coleção do Postman que salva automaticamente os IDs criados
- Diagrama de casos de uso em PlantUML

## 🔌 Endpoints

| Recurso | Método | Rota | Respostas |
|---|---|---|---|
| Clientes | `POST` | `/clientes` | 201 |
| | `GET` | `/clientes` | 200 |
| | `GET` | `/clientes/{id}` | 200, 404 |
| | `PUT` | `/clientes/{id}` | 200, 404 |
| | `DELETE` | `/clientes/{id}` | 204, 404 |
| Produtos | `POST` | `/produtos` | 201 |
| | `GET` | `/produtos` | 200 |
| | `GET` | `/produtos/{id}` | 200, 404 |
| | `PUT` | `/produtos/{id}` | 200, 404 |
| | `DELETE` | `/produtos/{id}` | 204, 404 |
| Pedidos | `POST` | `/pedidos` | 201, 400 |
| | `GET` | `/pedidos` | 200 |
| | `GET` | `/pedidos/{id}` | 200, 404 |
| | `PUT` | `/pedidos/{id}` | 200, 404 |
| | `DELETE` | `/pedidos/{id}` | 204, 404 |

### Exemplo de uso

**1. Cadastrar um cliente**

```http
POST /clientes
Content-Type: application/json

{ "nome": "Maria Souza", "clienteDesde": "2026-11-29" }
```

**2. Cadastrar um produto**

```http
POST /produtos
Content-Type: application/json

{ "nome": "Baozi Tradicional", "preco": 8.50, "estoque": true }
```

**3. Registrar um pedido**

```http
POST /pedidos
Content-Type: application/json

{ "clienteId": 1, "produtoId": 1, "quantidade": 4 }
```

Resposta: `201 Created`. Se o `clienteId` ou o `produtoId` não existir, a resposta é `400 Bad Request`.

## 🗂️ Modelo de dados

```mermaid
erDiagram
    CLIENTE ||--o{ PEDIDO : faz
    PRODUTO ||--o{ PEDIDO : contem
    CLIENTE {
        Long id PK
        String nome
        LocalDate clienteDesde
    }
    PRODUTO {
        Long id PK
        String nome
        BigDecimal preco
        Boolean estoque
    }
    PEDIDO {
        Long id PK
        Long clienteId FK
        Long produtoId FK
        Integer quantidade
    }
```

O preço usa `BigDecimal` em vez de `double` para evitar erros de arredondamento com valores em dinheiro.

## 🏗️ Arquitetura

```
baozi-store/
├── src/main/java/br/uninter/baozi/
│   ├── controller/      # recebe as requisições HTTP e devolve as respostas
│   ├── model/           # entidades JPA (Cliente, Produto, Pedido)
│   └── repository/      # acesso ao banco com Spring Data JPA
├── src/main/resources/
│   └── application.properties
├── docs/                # caso de uso (PlantUML) e situação fictícia
├── postman/             # coleção de testes
└── pom.xml
```

As dependências são injetadas pelo **construtor**, e não com `@Autowired` no campo. Isso deixa as classes mais fáceis de testar.

## 🚀 Como executar

### Pré-requisitos

- Java 17 ou superior
- Maven 3.8 ou superior

### Passo a passo

```bash
git clone https://github.com/samyr-melo/TRABALHO-WEB-BACK-JAVA.git
cd TRABALHO-WEB-BACK-JAVA/baozi-store
mvn spring-boot:run
```

A API sobe em http://localhost:8080.

**Console do banco H2:** http://localhost:8080/h2-console

| Campo | Valor |
|---|---|
| JDBC URL | `jdbc:h2:mem:baozistore` |
| Usuário | `sa` |
| Senha | (vazia) |

> O banco fica em memória: os dados são apagados quando a API é encerrada.

### Testando com o Postman

1. Importe o arquivo `baozi-store/postman/Baozi-Store.postman_collection.json`.
2. Execute as requisições na ordem: cliente, produto e pedido.
3. Os IDs retornados são salvos automaticamente e usados nas próximas requisições.

Mais detalhes em [`COMO_EXECUTAR.md`](baozi-store/COMO_EXECUTAR.md).

## 📌 Próximos passos

- [ ] Camada de **service** para separar as regras de negócio dos controllers
- [ ] **DTOs** e validação com Bean Validation (`@NotBlank`, `@Positive`)
- [ ] Relacionamentos JPA (`@ManyToOne`) entre pedido, cliente e produto
- [ ] Tratamento global de erros com `@RestControllerAdvice`
- [ ] Documentação com **Swagger / OpenAPI**
- [ ] Testes com **JUnit** e **MockMvc**
- [ ] Banco **PostgreSQL** com Docker

## 👤 Autor

**Samyr Melo**, desenvolvedor full stack em Manaus – AM
[LinkedIn](https://www.linkedin.com/in/dev-samyrmelo) · [GitHub](https://github.com/samyr-melo)
