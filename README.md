# Análise de Doadores de Sangue — API (Java / Spring Boot)

API feita em **Java (Spring Boot)** que recebe uma lista de pessoas em JSON, salva os dados e calcula automaticamente estatísticas de saúde e compatibilidade para doação de sangue.

Feita para trabalhar junto com a interface web **[doadores-sangue-web](https://github.com/Bruno-Ben/doadores-sangue-web)**.

## O que a API calcula
- Total de pessoas por estado.
- IMC médio por faixa etária (de 10 em 10 anos).
- Percentual de homens e mulheres com IMC alto.
- Idade média para cada tipo sanguíneo.
- Quantidade de possíveis doadores compatíveis para cada tipo sanguíneo (`A+`, `A-`, `B+`, `B-`, `AB+`, `AB-`, `O+`, `O-`).

## Endpoints principais
- `POST /api/data`: recebe o arquivo JSON com a lista de pessoas e salva/atualiza na base.
- `GET /api/data`: retorna todas as estatísticas calculadas.

## Como rodar

```bash
./mvnw spring-boot:run
```
