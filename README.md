# Baozi Store – API REST

Projeto acadêmico simples para a disciplina Desenvolvimento Web Back-End.

## Tecnologias
- Java 17
- Spring Boot 3.4.5
- Spring Web
- Spring Data JPA
- H2 (configuração padrão para testes)
- MySQL (configuração opcional)
- Maven

## Como executar
1. Abra a pasta `baozi-store` no IntelliJ IDEA, Eclipse ou VS Code com suporte a Java.
2. Certifique-se de ter o JDK 17 (ou superior compatível) instalado.
3. Aguarde o Maven baixar as dependências.
4. Execute a classe `BaoziStoreApplication.java`.
5. Quando aparecer a mensagem de inicialização concluída, a API estará em `http://localhost:8080`.

A configuração padrão usa H2 em memória. Não é necessário instalar ou configurar MySQL para realizar os testes.
Os dados são apagados quando a aplicação é encerrada.

## Banco H2 (opcional para visualizar)
- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:baozidb`
- User: `sa`
- Password: deixe em branco

## Endpoints
| Método | Caminho | Descrição |
|---|---|---|
| POST | `/clientes` | Cadastrar cliente |
| GET | `/clientes` | Listar clientes |
| GET | `/clientes/{id}` | Consultar cliente por ID |
| DELETE | `/clientes/{id}` | Excluir cliente |
| POST | `/produtos` | Cadastrar produto |
| GET | `/produtos` | Listar produtos |
| GET | `/produtos/{id}` | Consultar produto por ID |
| DELETE | `/produtos/{id}` | Excluir produto |
| POST | `/pedidos` | Cadastrar pedido |
| GET | `/pedidos` | Listar pedidos |
| GET | `/pedidos/{id}` | Consultar pedido por ID |
| DELETE | `/pedidos/{id}` | Excluir pedido |

## Teste rápido no Postman

Use `http://localhost:8080` como endereço base e selecione Body > raw > JSON nos três POST.

### 1. Cadastrar cliente
POST `http://localhost:8080/clientes`
```json
{
  "nome": "WASHINGTON SILVA5202747",
  "clienteDesde": "2026-11-30"
}
```

### 2. Cadastrar produto
POST `http://localhost:8080/produtos`
```json
{
  "nome": "Baozi Tradicional"
}
```

### 3. Cadastrar pedido
Use os IDs retornados nos dois cadastros. Se ambos forem 1:
POST `http://localhost:8080/pedidos`
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 5
}
```

### 4. Consultas
- GET `http://localhost:8080/clientes`
- GET `http://localhost:8080/clientes/1`
- GET `http://localhost:8080/produtos`
- GET `http://localhost:8080/produtos/1`
- GET `http://localhost:8080/pedidos`
- GET `http://localhost:8080/pedidos/1`

### 5. Exclusões
Faça os prints de GET antes de excluir:
- DELETE `http://localhost:8080/pedidos/1`
- DELETE `http://localhost:8080/produtos/1`
- DELETE `http://localhost:8080/clientes/1`

Uma exclusão bem-sucedida retorna status `204 No Content`.

## Observação sobre os pedidos
Conforme o enunciado simplificado, o pedido armazena `clienteId` e `produtoId` como campos Long, além da quantidade. O projeto mantém essa estrutura direta para corresponder aos atributos solicitados no trabalho.
