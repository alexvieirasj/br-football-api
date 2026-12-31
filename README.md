# 🇧🇷 Brazilian Football API ⚽

<p align="center">
  <img alt="Project Status" src="[https://img.shields.io/badge/status-development-informational](https://img.shields.io/badge/status-development-informational)">
  <img alt="Data Format" src="[https://img.shields.io/badge/data-JSON-brightgreen](https://img.shields.io/badge/data-JSON-brightgreen)">
  <img alt="Version" src="[https://img.shields.io/badge/version-1.0-yellow](https://img.shields.io/badge/version-1.0-yellow)">
  <img alt="GitHub Last Commit" src="[https://img.shields.io/github/last-commit/alexvieirasj/br-football-api](https://img.shields.io/github/last-commit/alexvieirasj/br-football-api)">
  <img alt="License" src="[https://img.shields.io/badge/license-to%20be%20defined-green](https://img.shields.io/badge/license-to%20be%20defined-green)">
</p>

## 💻 Sobre o projeto

O **Brazilian Football API** é um projeto de código aberto que tem como objetivo disponibilizar uma API REST para consulta de informações sobre clubes de futebol masculino do Brasil.

A API será construída utilizando Java e Spring Boot, tendo como principal fonte de dados o projeto [Brazilian Football Database](https://github.com/alexvieirasj/br-football-database).

A proposta é transformar os dados organizados em arquivos JSON em uma interface de consulta padronizada, permitindo que desenvolvedores, pesquisadores, jornalistas, criadores de jogos e outras aplicações consumam informações sobre o futebol brasileiro de maneira simples e estruturada.

O projeto deverá contemplar clubes atuais e históricos, incluindo equipes ativas, licenciadas, inativas e extintas.

A API será desenvolvida de forma independente da base de dados, permitindo que sua arquitetura evolua conforme novas entidades e funcionalidades sejam incorporadas.

## 🎯 Objetivos do projeto

- Disponibilizar informações dos clubes brasileiros por meio de uma API REST.
- Consumir os dados do Brazilian Football Database de forma segura e atômica.
- Preservar os identificadores únicos e permanentes dos clubes.
- Oferecer consultas por identificador, estado, cidade, situação e categoria (com busca tolerante a acentos e maiúsculas/minúsculas).
- Implementar paginação com limite seguro, ordenação controlada e filtros combinados.
- Padronizar respostas e tratamento de erros (RFC 7807 — `ProblemDetail`).
- Disponibilizar documentação interativa da API.
- Criar testes automatizados focados em regras de negócio e contrato HTTP.
- Implementar integração e validação contínua com formatação automática.
- Manter uma arquitetura modular preparada para futuras expansões.
- Disponibilizar uma API pública, rápida e acessível à comunidade.

## 🔗 Integração com o Brazilian Football Database

O projeto utilizará como fonte principal de dados o repositório:

[**Brazilian Football Database**](https://github.com/alexvieirasj/br-football-database)

O Brazilian Football Database será responsável pela organização e manutenção dos registros dos clubes. O Brazilian Football API será responsável por disponibilizar esses registros por meio de endpoints HTTP.

### Estratégia de consumo e atualização

- **Bundle único via GitHub Releases:** Em vez de consultar a API REST do GitHub (sujeita a rate limit) ou baixar múltiplos arquivos soltos, a API consumirá um arquivo consolidado (ex.: `clubes-bundle.json`) publicado nos *Releases* da base.
- **Cliente HTTP moderno:** Consumo realizado com `RestClient` nativo do Spring.
- **Economia de banda com `ETag`:** Nas checagens programadas (`@Scheduled`), a API enviará o header `If-None-Match`. Caso o GitHub responda `304 Not Modified`, o reprocessamento é ignorado.
- **Fallback local:** A origem dos dados será configurável (`application.yml`), permitindo carregar arquivos locais (`classpath:` ou `file:`) para desenvolvimento offline e testes automatizados.
- **Resiliência:** Caso uma atualização programada traga dados inválidos (JSON corrompido ou ID duplicado), a atualização é rejeitada e o catálogo anterior permanece ativo em memória.

## 🏗️ Arquitetura do projeto

A aplicação será organizada por domínio (*package-by-feature*), separando modelos externos, domínio interno e contratos públicos para evitar acoplamento.

### Decisões arquiteturais principais

- **Separação de modelos:**
  - `ClubJson`: representa fielmente o formato do JSON do `br-football-database`.
  - `Club`: modelo interno imutável (`record`) usado pela aplicação.
  - `ClubResponse`: contrato público devolvido pela API (mudanças na base não quebram a `/api/v1`).
- **Interfaces apenas nas fronteiras:** Uso de interfaces apenas em `ClubDataProvider` (troca entre GitHub e arquivo local) e `ClubRepository` (troca futura de memória para PostgreSQL), evitando abstrações desnecessárias em serviços.
- **Cache imutável com troca atômica:** Os dados carregados formam um snapshot imutável (`ClubCatalog`) mantido em um `AtomicReference<ClubCatalog>`, garantindo leituras sem bloqueio e atualizações sem estado parcial.

### Fluxo simplificado

```text
Brazilian Football Database (Release Bundle)
            |
            v
    ClubDataProvider (RestClient + ETag)
            |
            v
  Validação + Normalização + ClubCatalog
            |
            v
  InMemoryClubRepository (AtomicReference)
            |
            v
       ClubService (Filtros / Paginação)
            |
            v
      ClubController (ClubResponse)
            |
            v
          API REST
```

## 📡 Endpoints planejados

A API utilizará versionamento de rotas para facilitar futuras evoluções.

Versão inicial: `/api/v1`

### Clubes

| Método | Endpoint                                | Descrição                           |
| ------ | --------------------------------------- | ----------------------------------- |
| GET    | `/api/v1/clubes`                        | Listar clubes.                      |
| GET    | `/api/v1/clubes/{id}`                   | Consultar clube pelo identificador. |
| GET    | `/api/v1/clubes?estado=RS`              | Filtrar clubes por estado.          |
| GET    | `/api/v1/clubes?cidade=Porto Alegre`    | Filtrar clubes por cidade.          |
| GET    | `/api/v1/clubes?situacao=ativo`         | Filtrar clubes por situação.        |
| GET    | `/api/v1/clubes?categoria=profissional` | Filtrar clubes por categoria.       |

### Estados

| Método | Endpoint          | Descrição                   |
| ------ | ----------------- | --------------------------- |
| GET    | `/api/v1/estados` | Listar estados disponíveis. |

### Infraestrutura

| Método | Endpoint           | Descrição                                                 |
| ------ | ------------------ | --------------------------------------------------------- |
| GET    | `/actuator/health` | Consultar a saúde da aplicação (único endpoint exposto).  |
| GET    | `/swagger-ui.html` | Acessar a documentação interativa, conforme configuração. |

## 📋 Padrões da API

### Requisições e Filtros

- Rotas organizadas e versionadas (`/api/v1`).
- Filtros combináveis via query parameters.
- **Busca tolerante a acentos:** Filtros de texto (como `cidade` ou `nome`) ignoram acentuação e maiúsculas/minúsculas (ex.: `?cidade=sao paulo` encontra `"São Paulo"`).
- Validação rigorosa dos parâmetros recebidos.

### Respostas e Erros

As respostas utilizarão JSON e códigos HTTP apropriados (`200 OK`, `400 Bad Request`, `404 Not Found`, `500 Internal Server Error`).

- **Padronização de erros:** Utilização do padrão **RFC 7807 (`ProblemDetail`)** nativo do Spring Boot via `@RestControllerAdvice`, sem jamais expor stack traces.

### Paginação e Ordenação

A API utilizará um DTO próprio (`PageResponse<T>`) em vez do `Page<T>` do Spring Data, mantendo o contrato limpo e desacoplado.

Parâmetros planejados:

- `page`: número da página (padrão `0`).
- `size`: quantidade de registros por página (padrão `20`, **limite máximo `100`**).
- `sort`: campo e direção de ordenação, restrito a uma lista explícita (*allowlist* via `enum`).

## 🛠️ Tecnologias utilizadas

### Backend

- [Java 25 LTS](https://www.oracle.com/java/technologies/downloads/) — Linguagem principal (`records`, pattern matching).
- [Spring Boot 4.x](https://spring.io/projects/spring-boot) — Framework principal *(nota: validar compatibilidade do `springdoc-openapi` com Jackson 3; utilizar Spring Boot 3.5.x como fallback pragmático caso haja conflito de dependências)*.
- [Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html) & `RestClient` — API REST e cliente HTTP.
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html) — Monitoramento de saúde.
- [Jakarta Bean Validation](https://beanvalidation.org/) — Validação de parâmetros e dados.

### Documentação

- `springdoc-openapi-starter-webmvc-ui` (OpenAPI 3 + Swagger UI).

### Testes e qualidade

- JUnit 5 e MockMvc (`@SpringBootTest`).
- **Spotless** — Formatação automática de código no build.

### Build e infraestrutura

- [Maven](https://maven.apache.org/) + Maven Wrapper (`mvnw`).
- [Git](https://git-scm.com/) e [GitHub Actions](https://github.com/features/actions) — CI (`./mvnw verify` + validação de build Docker).
- **Docker** (multi-stage build com JRE enxuto) + **Dependabot**.

### Armazenamento

Na primeira versão, os dados serão mantidos em cache imutável em memória (`AtomicReference<ClubCatalog>`). A adoção de PostgreSQL será avaliada em etapas futuras, caso a complexidade das consultas justifique.

## 📁 Estrutura planejada do projeto

Organização por domínio (*package-by-feature*):

```text
br-football-api/
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       └── ci.yml
├── docs/
│   ├── ARQUITETURA.md
│   └── DECISOES_TECNICAS.md
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── br/com/brfootball/api/
│   │   │       ├── BrFootballApiApplication.java
│   │   │       ├── club/
│   │   │       │   ├── Club.java
│   │   │       │   ├── ClubCatalog.java
│   │   │       │   ├── ClubController.java
│   │   │       │   ├── ClubFilter.java
│   │   │       │   ├── ClubRepository.java
│   │   │       │   ├── InMemoryClubRepository.java
│   │   │       │   ├── ClubService.java
│   │   │       │   ├── dto/
│   │   │       │   │   └── ClubResponse.java
│   │   │       │   └── provider/
│   │   │       │       ├── ClubDataProvider.java
│   │   │       │       ├── ClubJson.java
│   │   │       │       ├── GitHubClubDataProvider.java
│   │   │       │       └── LocalClubDataProvider.java
│   │   │       └── shared/
│   │   │           ├── config/
│   │   │           ├── pagination/
│   │   │           ├── text/
│   │   │           └── web/
│   │   └── resources/
│   │       └── application.yml
│   └── test/
├── .editorconfig
├── .gitignore
├── Dockerfile
├── mvnw
├── mvnw.cmd
├── pom.xml
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

## 🧪 Testes e qualidade

Os testes serão focados no que traz segurança real, usando fixtures JSON locais (sem chamadas reais ao GitHub no CI):

- **Testes unitários de lógica pura:** Filtros combinados, busca sem acento, ordenação, bordas de paginação e rejeição de JSON inválido (ID duplicado, campo obrigatório ausente).
- **Testes de integração HTTP (`@SpringBootTest` + `MockMvc`):** Validação de status HTTP (`200`, `400`, `404`), contrato JSON e `ProblemDetail`.
- **Teste de contrato de leitura:** Validação do parser contra uma amostra real do `br-football-database`.

## 🔐 Segurança e disponibilidade

- **Actuator restrito:** Expor apenas `/actuator/health` com `management.endpoint.health.show-details=never` em produção.
- **Cache HTTP e borda:** Retornar headers `Cache-Control` e `ETag` nas respostas, permitindo cache via Cloudflare na frente da API.
- **Rate Limiting:** Proteção contra uso abusivo na borda (Cloudflare WAF/Rate Limiting) ou via `Bucket4j`.
- **CORS explícito:** Permitir apenas métodos `GET` e `HEAD`.
- **Segredos protegidos:** Nenhuma credencial versionada no repositório; uso exclusivo de variáveis de ambiente.

## 📌 Lista de ajustes e melhorias

### Fundação
- [ ] Criar o repositório GitHub.
- [ ] Validar compatibilidade Spring Boot 4.x + `springdoc-openapi` (ou definir 3.5.x).
- [ ] Criar o projeto Spring Boot com Maven Wrapper e Spotless.
- [ ] Configurar estrutura *package-by-feature* (`club/` e `shared/`).
- [ ] Criar `Dockerfile` multi-stage e pipeline no GitHub Actions (`./mvnw verify`).
- [ ] Habilitar Dependabot.

### Integração de dados
- [ ] Criar workflow de geração de bundle único nos Releases do `br-football-database`.
- [ ] Implementar `ClubDataProvider` (`GitHubClubDataProvider` com `RestClient` + `ETag` e `LocalClubDataProvider`).
- [ ] Implementar validação de dados e `ClubCatalog` imutável.
- [ ] Implementar `InMemoryClubRepository` com `AtomicReference<ClubCatalog>`.
- [ ] Configurar atualização programada (`@Scheduled`) com proteção contra dados corrompidos.

### API de clubes
- [ ] Implementar normalizador de texto (sem acento e lowercase).
- [ ] Criar `PageResponse<T>` com limite máximo (`maxSize=100`) e `enum` de ordenação.
- [ ] Criar endpoints `GET /api/v1/clubes`, `GET /api/v1/clubes/{id}` e `GET /api/v1/estados`.
- [ ] Implementar filtros combinados (`estado`, `cidade`, `situacao`, `categoria`).
- [ ] Configurar tratamento global de erros com `ProblemDetail` (RFC 7807).

### Qualidade e publicação
- [ ] Implementar testes unitários (filtros, paginação, validação) e de integração (`MockMvc`).
- [ ] Configurar Swagger UI / OpenAPI.
- [ ] Configurar `/actuator/health` restrito, CORS (`GET`, `HEAD`) e headers `Cache-Control`.
- [ ] Publicar a primeira versão da API (com Cloudflare na borda).

### Evolução futura
- [ ] Expandir a base para todos os estados brasileiros.
- [ ] Avaliar persistência com PostgreSQL quando novas entidades exigirem.
- [ ] Adicionar novas entidades (competições, estádios, partidas).

## 🚀 Como executar o projeto

```bash
# Clonar o repositório
git clone https://github.com/alexvieirasj/br-football-api.git

# Entrar no diretório
cd br-football-api

# Executar testes e validação de formatação
./mvnw verify

# Executar a aplicação
./mvnw spring-boot:run
```

No Windows, utilize `mvnw.cmd` no lugar de `./mvnw`.

## 🤝 Como contribuir

Toda contribuição será bem-vinda! Abra uma Issue ou envie um Pull Request. Consulte o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) para orientações.

## 👨🏻‍💻 Criador e colaboradores

Projeto idealizado e desenvolvido por **Alex Vieira** — GitHub: [@alexvieirasj](https://github.com/alexvieirasj)

## 📝 Licença

A licença será definida antes da primeira versão pública estável, separando a licença do código da API da licença dos dados do Brazilian Football Database.

[⬆ Voltar ao topo](#-brazilian-football-api-)
