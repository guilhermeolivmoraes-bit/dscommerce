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
