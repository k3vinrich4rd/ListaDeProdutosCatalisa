# Lista de Produtos (Catalisa)
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- API de produtos em camadas (`ProdutosController`, `ProdutosService`, `ProdutosRepository`)
- Regra de desconto isolada em `CalculoDesconto` (pacote `valoresprodutos`)
- Endpoint de status (`StatusController`)

## Stack
- Java 11 · Spring Boot 2.7.2 · Spring Data JPA · PostgreSQL · Lombok · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `postgres` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/com/aula42/listaDeProdutos/controller/ProdutosController.java`](src/main/java/com/aula42/listaDeProdutos/controller/ProdutosController.java) — endpoints
- [`src/main/java/com/aula42/listaDeProdutos/model/valoresprodutos/CalculoDesconto.java`](src/main/java/com/aula42/listaDeProdutos/model/valoresprodutos/CalculoDesconto.java) — regra de desconto
- [`src/main/java/com/aula42/listaDeProdutos/service/ProdutosService.java`](src/main/java/com/aula42/listaDeProdutos/service/ProdutosService.java) — regras

## O que eu faria diferente hoje
- Validar toda entrada com Bean Validation (`@Valid` + mensagens claras) já nos DTOs.
- Cobrir com testes JUnit 5 + Mockito (e Testcontainers para o banco), em vez de testar só chamando a API na mão.
