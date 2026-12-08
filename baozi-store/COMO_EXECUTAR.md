# Como executar o projeto Padaria Medeiros

Este guia explica como preparar o ambiente, executar a API REST e testar todos os recursos no Windows.

## 1. Requisitos

- Java JDK 17 ou superior
- Maven 3.8 ou superior
- Postman, Insomnia ou outro cliente HTTP
- PowerShell ou Prompt de Comando

Verifique se Java e Maven estao instalados:

```powershell
java -version
mvn -version
```

O primeiro comando deve informar uma versao do Java igual ou superior a 17. Se apenas o Maven estiver ausente, utilize a versao instalada pelo gerenciador de pacotes da maquina ou pela instalacao da Apache Maven.

## 2. Abrir o projeto

Abra o PowerShell e acesse a pasta do projeto:

```powershell
cd "C:\Users\samyr\OneDrive\Area de Trabalho\Documentos\UNINTER\TRABALHO WEB BACK JAVA\baozi-store"
```

Dentro da pasta, confirme que o arquivo `pom.xml` existe:

```powershell
Get-ChildItem
```

## 3. Instalar dependencias e compilar

Na primeira execucao, o Maven baixa automaticamente as dependencias configuradas no projeto:

```powershell
mvn clean package
```

O resultado esperado termina com:

```text
BUILD SUCCESS
```

O arquivo executavel sera criado em:

```text
target\baozi-store-1.0.0.jar
```

## 4. Executar a API

### Opcao 1: Executar pelo Maven

```powershell
mvn spring-boot:run
```

### Opcao 2: Executar o arquivo JAR

Primeiro compile o projeto com `mvn clean package` e depois execute:

```powershell
java -jar "target\baozi-store-1.0.0.jar"
```

Os comandos devem ser executados no PowerShell, dentro da pasta `baozi-store` (a pasta que contem o `pom.xml`). Se o JAR ja existe em `target`, nao e necessario ter Maven instalado para inicia-lo; basta ter Java 17.

Neste computador, se `java` ainda nao estiver no `PATH`, inicie o JAR usando o caminho completo do Java:

```powershell
& "C:\Program Files\Eclipse Adoptium\jdk-17.0.21.10002-hotspot\bin\java.exe" -jar ".\target\baozi-store-1.0.0.jar"
```

Esse caminho corresponde a instalacao do JDK usada para validar este projeto. Se a pasta do JDK for diferente no seu computador, substitua-a pelo caminho correto.

A inicializacao foi concluida quando o terminal exibe uma mensagem semelhante a:

```text
Started BaoziStoreApplication
Tomcat started on port 8080
```

A API fica disponivel em:

```text
http://localhost:8080
```

Para encerrar o servidor, pressione `Ctrl+C` no terminal.

## 5. Configuracao do banco H2

O banco utilizado e H2 em memoria. Os dados permanecem durante a execucao da API e sao apagados quando o servidor encerra.

Acesse o console H2 pelo navegador:

```text
http://localhost:8080/h2-console
```

Preencha:

| Campo | Valor |
|---|---|
| Driver Class | `org.h2.Driver` |
| JDBC URL | `jdbc:h2:mem:baozistore` |
| User Name | `sa` |
| Password | deixe em branco |

Depois clique em **Connect**. As tabelas principais sao `CLIENTE`, `PRODUTO` e `PEDIDO`.

Exemplos de consulta:

```sql
SELECT * FROM CLIENTE;
SELECT * FROM PRODUTO;
SELECT * FROM PEDIDO;
```

## 6. Testar no Postman

### Importar a colecao

1. Abra o Postman.
2. Selecione **Import**.
3. Importe o arquivo:

```text
postman\Baozi-Store.postman_collection.json
```

4. Confirme que a variavel `baseUrl` esta configurada como:

```text
http://localhost:8080
```

### Ordem recomendada dos testes

1. Execute `POST Criar cliente`.
2. Execute `POST Criar produto`.
3. Execute `POST Criar pedido`.
4. Execute `POST Pedido com cliente invalido` para conferir a validacao `400`.
5. Execute as requisicoes GET gerais e GET por ID.
6. Execute as requisicoes PUT.
7. Execute as requisicoes DELETE ao final.

A colecao atualiza automaticamente as variaveis de ID apos cada POST. Em um banco H2 recem-iniciado, os primeiros IDs normalmente serao `1`; se ja houver registros, outros IDs serao usados. Os DELETEs ao final removem os registros criados pela colecao.

## 7. Requisicoes basicas

Nao envie o campo `id` nos POST; o banco gera o identificador automaticamente.

### Criar cliente

Metodo: `POST`

URL:

```text
http://localhost:8080/clientes
```

Body JSON:

```json
{
  "nome": "Samyr Melo5171129",
  "clienteDesde": "2026-11-29"
}
```

Resposta esperada: `201 Created`.

### Criar produto

Metodo: `POST`

URL:

```text
http://localhost:8080/produtos
```

Body JSON:

```json
{
  "nome": "Baozi Tradicional",
  "preco": 8.50,
  "estoque": true
}
```

Resposta esperada: `201 Created`.

### Criar pedido valido

Metodo: `POST`

URL:

```text
http://localhost:8080/pedidos
```

Body JSON:

```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 4
}
```

Resposta esperada: `201 Created`.

### Criar pedido invalido

Metodo: `POST`

URL:

```text
http://localhost:8080/pedidos
```

Body JSON:

```json
{
  "clienteId": 999,
  "produtoId": 1,
  "quantidade": 2
}
```

Resposta esperada: `400 Bad Request`, pois o cliente informado nao existe.

## 8. Endpoints disponiveis

### Clientes

| Metodo | URL | Finalidade |
|---|---|---|
| POST | `http://localhost:8080/clientes` | Criar |
| GET | `http://localhost:8080/clientes` | Listar |
| GET | `http://localhost:8080/clientes/1` | Consultar por ID |
| PUT | `http://localhost:8080/clientes/1` | Atualizar |
| DELETE | `http://localhost:8080/clientes/1` | Excluir |

### Produtos

| Metodo | URL | Finalidade |
|---|---|---|
| POST | `http://localhost:8080/produtos` | Criar |
| GET | `http://localhost:8080/produtos` | Listar |
| GET | `http://localhost:8080/produtos/1` | Consultar por ID |
| PUT | `http://localhost:8080/produtos/1` | Atualizar |
| DELETE | `http://localhost:8080/produtos/1` | Excluir |

### Pedidos

| Metodo | URL | Finalidade |
|---|---|---|
| POST | `http://localhost:8080/pedidos` | Criar |
| GET | `http://localhost:8080/pedidos` | Listar |
| GET | `http://localhost:8080/pedidos/1` | Consultar por ID |
| PUT | `http://localhost:8080/pedidos/1` | Atualizar |
| DELETE | `http://localhost:8080/pedidos/1` | Excluir |

Status HTTP esperados:

- `201 Created`: registro criado.
- `200 OK`: consulta ou atualizacao realizada.
- `204 No Content`: registro excluido.
- `404 Not Found`: ID nao encontrado.
- `400 Bad Request`: pedido com cliente ou produto inexistente.

## 9. Limpar e reiniciar os dados

Como o banco H2 utiliza memoria, reiniciar o servidor apaga todos os registros e reinicia os IDs.

Para reiniciar:

1. Encerre o servidor com `Ctrl+C`.
2. Execute novamente `mvn spring-boot:run`.
3. Repita o cadastro do cliente e do produto antes de criar o pedido.

## 10. Problemas comuns

### Porta 8080 ja esta em uso

Outra aplicacao pode estar utilizando a porta. Encerrar o processo ou executar o projeto em outra porta pode resolver.

Para iniciar na porta 8081:

```powershell
java -jar "target\baozi-store-1.0.0.jar" --server.port=8081
```

Nesse caso, todas as URLs do Postman devem utilizar `8081`.

### Java nao reconhecido

Configure o `JAVA_HOME` ou adicione o diretorio `bin` do JDK ao `PATH`.

Exemplo:

```powershell
$env:JAVA_HOME="C:\Program Files\Eclipse Adoptium\jdk-17"
$env:Path="$env:JAVA_HOME\bin;$env:Path"
java -version
```

### Maven nao reconhecido

O comando `mvn` so funciona depois de instalar o Apache Maven e adicionar a pasta `bin` do Maven ao `PATH`. Feche e abra novamente o terminal depois da instalacao.

Se estiver usando o **Git Bash** ou o **terminal WSL**, os comandos e instalacoes do Windows podem nao estar disponiveis nesse ambiente. Para este projeto no Windows, abra um terminal **PowerShell** no VS Code (menu Terminal > Novo Terminal e selecione PowerShell) e execute os comandos a partir da pasta `baozi-store`.

Para executar um JAR que ja foi compilado, nao precisa instalar Maven: use o comando `java -jar` da secao acima. Se ainda nao existir o arquivo `target\baozi-store-1.0.0.jar`, sera necessario instalar/configurar Maven ou compilar pelo suporte Maven da IDE.

### Java nao reconhecido

Se `java` nao for encontrado no PowerShell, use o caminho completo do executavel `java.exe` no comando `java -jar`, como no exemplo da Opcao 2. Para compilar ou usar `mvn spring-boot:run`, Java 17 tambem precisa estar instalado e configurado.

### Erro ao acessar H2

Confirme que:

- a API esta em execucao;
- o JDBC URL e `jdbc:h2:mem:baozistore`;
- o usuario e `sa`;
- o campo Password esta vazio.
