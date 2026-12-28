# DSCommerce

API REST de comércio com catálogo de produtos, pedidos, login e controle de acesso por perfil.

Projeto desenvolvido na trilha **Java Spring Profissional**, da [DevSuperior](https://devsuperior.com.br), seguindo as aulas e o documento de requisitos do curso.

## Tecnologias

- Java 21
- Spring Boot 4.1
- Spring Data JPA e Hibernate
- Spring Security, OAuth2 e JWT
- Bean Validation
- Banco de dados H2 (em memória)
- Maven

## Funcionalidades

- Catálogo de produtos com busca paginada por nome
- Cadastro, atualização e exclusão de produtos, só para administradores
- Registro de pedidos pelo cliente logado
- Consulta de pedido permitida só ao dono do pedido ou a um administrador
- Validação de dados e respostas de erro padronizadas

## Requisitos

O escopo vem do documento de requisitos do curso, que descreve uma loja com catálogo, carrinho, pedidos e área administrativa. Este repositório cobre a parte de back-end destes casos de uso:

| Caso de uso | Quem acessa | O que faz |
|---|---|---|
| Consultar catálogo | Todos | Lista os produtos em páginas, com filtro opcional pelo nome |
| Login | Todos | Troca e-mail e senha por um token de acesso |
| Manter produtos | ADMIN | Cadastra, altera e exclui produtos |
| Registrar pedido | CLIENT | Grava os itens escolhidos em nome do usuário logado |
| Consultar pedido | Dono do pedido ou ADMIN | Mostra itens, subtotais, total e situação do pedido |

Regras de negócio aplicadas no código:

- O preço é copiado para o item no momento da compra, então mudar o preço do produto não altera pedidos antigos.
- Todo pedido novo começa como `WAITING_PAYMENT`.
- O produto precisa de nome com 3 a 80 caracteres, descrição com pelo menos 10, preço positivo e ao menos uma categoria.
- O pedido precisa ter pelo menos um item.

Cadastro de usuários e registro de pagamentos ainda não têm endpoints.

O protótipo das telas, criado pela DevSuperior, está no [Figma do DSCommerce](https://www.figma.com/file/ZrGNVNG0kZL6txDv4G8P6s/DSCommerce).

## Modelo de domínio

```mermaid
classDiagram
    direction LR
    class User {
        Long id
        String name
        String email
        String phone
        LocalDate birthDate
        String password
    }
    class Role {
        Long id
        String authority
    }
    class Order {
        Long id
        Instant moment
        OrderStatus status
    }
    class OrderStatus {
        <<enumeration>>
        WAITING_PAYMENT
        PAID
        SHIPPED
        DELIVERED
        CANCELLED
    }
    class Payment {
        Long id
        Instant moment
    }
    class OrderItem {
        Integer quantity
        Double price
    }
    class Product {
        Long id
        String name
        String description
        Double price
        String imgUrl
    }
    class Category {
        Long id
        String name
    }
    User "*" -- "*" Role
    User "1" -- "*" Order : client
    Order "1" -- "0..1" Payment
    Order ..> OrderStatus
    Order "1" -- "*" OrderItem
    Product "1" -- "*" OrderItem
    Product "*" -- "*" Category
```

## Arquitetura

A aplicação é dividida em camadas:

| Camada | Responsabilidade |
|---|---|
| `controllers` | Recebe as requisições HTTP e devolve as respostas |
| `services` | Regras de negócio e transações |
| `repositories` | Acesso ao banco com Spring Data JPA |
| `dto` | Dados que entram e saem da API, sem expor as entidades |
| `entities` | Modelo de domínio mapeado com JPA |

O modelo usa relacionamentos muitos-para-um, um-para-um e muitos-para-muitos, incluindo uma classe de associação com chave composta (`OrderItem`).

## Como executar

Pré-requisitos: Git e JDK 21 ou superior.

```bash
git clone https://github.com/guilhermeolivmoraes-bit/dscommerce.git
cd dscommerce
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`, com dados de exemplo carregados do arquivo `import.sql`. O console do H2 fica em `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:testdb`, usuário `sa`, sem senha).

### Variáveis de ambiente

Todas têm valor padrão para uso local.

| Variável | Padrão | Uso |
|---|---|---|
| `CLIENT_ID` | `myclientid` | Identificação da aplicação cliente no OAuth2 |
| `CLIENT_SECRET` | `myclientsecret` | Senha da aplicação cliente no OAuth2 |
| `JWT_DURATION` | `86400` | Validade do token, em segundos |
| `CORS_ORIGINS` | `http://localhost:3000,http://localhost:5173` | Origens liberadas no CORS |

## Endpoints

| Método | Rota | Acesso |
|---|---|---|
| `POST` | `/oauth2/token` | Público (login) |
| `GET` | `/products?name=&page=0&size=12&sort=name` | Público |
| `GET` | `/products/{id}` | Público |
| `POST` | `/products` | ADMIN |
| `PUT` | `/products/{id}` | ADMIN |
| `DELETE` | `/products/{id}` | ADMIN |
| `GET` | `/categories` | Público |
| `GET` | `/users/me` | CLIENT ou ADMIN |
| `GET` | `/orders/{id}` | Dono do pedido ou ADMIN |
| `POST` | `/orders` | CLIENT |

## Exemplos de uso

Usuários de exemplo, só para teste local. A senha dos dois é `123456`.

| E-mail | Perfis |
|---|---|
| `maria@gmail.com` | CLIENT |
| `alex@gmail.com` | CLIENT e ADMIN |

**Login**

```bash
curl -u myclientid:myclientsecret \
  -d grant_type=password \
  -d username=maria@gmail.com \
  -d password=123456 \
  http://localhost:8080/oauth2/token
```

A resposta traz o `access_token`, enviado nas rotas protegidas.

**Registro de pedido**

```bash
curl -X POST http://localhost:8080/orders \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productId":1,"quantity":2},{"productId":5,"quantity":1}]}'
```

## Exemplos de resposta

Requisições feitas no Postman, com a API rodando localmente.

**Login** (`POST /oauth2/token`), com o token oculto na imagem:

![Resposta 200 do login, com tipo Bearer e validade do token](docs/images/login.png)

**Catálogo de produtos** (`GET /products`), paginado e ordenado por nome:

![Resposta 200 com a lista de produtos](docs/images/produtos.png)

**Registro de pedido** (`POST /orders`), com cliente, itens e subtotais:

![Resposta 201 com o pedido criado](docs/images/pedido.png)

## Tratamento de erros

| Status | Quando ocorre |
|---|---|
| `400` | Exclusão que viola a integridade referencial |
| `401` | Token inválido ou ausente em rota protegida |
| `403` | Usuário sem permissão para o recurso |
| `404` | Recurso não encontrado |
| `422` | Dados inválidos, com a mensagem de cada campo |

## Autor

Guilherme Oliveira Moraes: [LinkedIn](https://www.linkedin.com/in/guilherme-oliveira-193356241) | [GitHub](https://github.com/guilhermeolivmoraes-bit)
