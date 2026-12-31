# 🇧🇷 Brazilian Football API ⚽

<p align="center">
  <img alt="Project Status" src="https://img.shields.io/badge/status-development-informational">
  <img alt="Data Format" src="https://img.shields.io/badge/data-JSON-brightgreen">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0-yellow">
  <img alt="GitHub Last Commit" src="https://img.shields.io/github/last-commit/alexvieirasj/br-football-api">
  <img alt="License" src="https://img.shields.io/badge/license-to%20be%20defined-green">
</p>

## 💻 Sobre o projeto

O **Brazilian Football API** é um projeto de código aberto que tem como objetivo disponibilizar uma API REST para consulta de informações sobre clubes de futebol masculino do Brasil.

A API será construída utilizando Java e Spring Boot, tendo como principal fonte de dados o projeto [Brazilian Football Database](https://github.com/alexvieirasj/br-football-database).

A proposta é transformar os dados organizados em arquivos JSON em uma interface de consulta padronizada, permitindo que desenvolvedores, pesquisadores, jornalistas, criadores de jogos e outras aplicações consumam informações sobre o futebol brasileiro de maneira simples e estruturada.

O projeto deverá contemplar clubes atuais e históricos, incluindo equipes ativas, licenciadas, inativas e extintas.

A API será desenvolvida de forma independente da base de dados, permitindo que sua arquitetura evolua conforme novas entidades e funcionalidades sejam incorporadas.

## 🎯 Objetivos do projeto

- Disponibilizar informações dos clubes brasileiros por meio de uma API REST.
- Consumir os dados do Brazilian Football Database.
- Preservar os identificadores únicos e permanentes dos clubes.
- Oferecer consultas por identificador, estado, cidade, situação e categoria.
- Implementar paginação, ordenação e filtros combinados.
- Padronizar respostas e tratamento de erros.
- Disponibilizar documentação interativa da API.
- Criar testes automatizados.
- Implementar integração e validação contínua.
- Manter uma arquitetura preparada para futuras expansões.
- Disponibilizar uma API pública e acessível à comunidade.

## 🔗 Integração com o Brazilian Football Database

O projeto utilizará como fonte principal de dados o repositório:

[**Brazilian Football Database**](https://github.com/alexvieirasj/br-football-database)

O Brazilian Football Database será responsável pela organização e manutenção dos registros dos clubes.

O Brazilian Football API será responsável por disponibilizar esses registros por meio de endpoints HTTP.

A integração deverá preservar:

- Os identificadores originais dos clubes.
- O padrão de dados definido pela base.
- Os campos e seus respectivos significados.
- As informações de situação e categoria.
- A consistência dos registros.

A API não deverá modificar diretamente a base original.

A origem dos dados deverá ser configurável, evitando dependência de caminhos fixos ou endereços espalhados pelo código.

Os dados deverão ser carregados e mantidos em cache, evitando consultas externas ao GitHub a cada requisição recebida.

## 🏗️ Arquitetura do projeto

A aplicação será desenvolvida utilizando uma arquitetura organizada em camadas e componentes com responsabilidades bem definidas.

### Componentes principais

| Componente | Responsabilidade                           |
| ---------- | ------------------------------------------ |
| Controller | Receber e responder às requisições HTTP.   |
| Service    | Implementar regras de negócio e consultas. |
| Provider   | Obter dados das fontes externas.           |
| Repository | Disponibilizar os dados carregados.        |
| DTO        | Padronizar os dados de entrada e saída.    |
| Config     | Centralizar configurações da aplicação.    |
| Exception  | Padronizar tratamento de erros.            |

A arquitetura deverá permitir a substituição da fonte de dados e a inclusão de novos domínios sem comprometer os recursos existentes.

### Fluxo simplificado

```text
Brazilian Football Database
            |
            v
       Data Provider
            |
            v
    Validação dos dados
            |
            v
     Cache em memória
            |
            v
        Repository
            |
            v
         Service
            |
            v
        Controller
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
| GET    | `/actuator/health` | Consultar a saúde da aplicação.                           |
| GET    | `/swagger-ui.html` | Acessar a documentação interativa, conforme configuração. |

Os endpoints e parâmetros poderão evoluir conforme as necessidades identificadas durante o desenvolvimento.

## 📋 Padrões da API

A API deverá seguir padrões consistentes de desenvolvimento e comunicação.

### Requisições

- Utilização dos métodos HTTP apropriados.
- Rotas organizadas e versionadas.
- Parâmetros de consulta para filtros.
- Paginação para listagens.
- Validação dos parâmetros recebidos.

### Respostas

As respostas deverão utilizar JSON e códigos HTTP apropriados.

Exemplos:

- `200 OK`: consulta realizada com sucesso.
- `400 Bad Request`: parâmetros inválidos.
- `404 Not Found`: registro não encontrado.
- `500 Internal Server Error`: erro inesperado.

Os erros deverão possuir estrutura padronizada, sem expor informações internas da aplicação.

### Paginação

As listagens deverão oferecer paginação para evitar respostas excessivamente grandes.

Parâmetros planejados:

- `page`: número da página.
- `size`: quantidade de registros por página.
- `sort`: campo e direção de ordenação.

## 🛠️ Tecnologias utilizadas

### Backend

- [Java 25 LTS](https://www.oracle.com/java/technologies/downloads/) — Linguagem principal.
- [Spring Boot 4.2.1](https://spring.io/projects/spring-boot) — Framework de desenvolvimento.
- [Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html) — Construção da API REST.
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html) — Monitoramento e saúde da aplicação.
- [Jakarta Bean Validation](https://beanvalidation.org/) — Validação de dados.

### Documentação

- [OpenAPI](https://www.openapis.org/) — Especificação da API.
- Swagger UI — Documentação interativa.

### Testes e qualidade

- JUnit 5.
- Mockito.
- Checkstyle ou Spotless.
- Testes automatizados de integração.

### Build e infraestrutura

- [Maven](https://maven.apache.org/) — Gerenciamento de dependências e build.
- Maven Wrapper — Padronização do ambiente de build.
- [Git](https://git-scm.com/) — Controle de versão.
- [GitHub Actions](https://github.com/features/actions) — Integração contínua.

### Armazenamento

Na primeira versão, os dados serão obtidos do Brazilian Football Database, utilizando JSON como formato de origem e cache em memória para atender às consultas.

A adoção de PostgreSQL será avaliada em etapas futuras, conforme a complexidade dos dados e das consultas justificar sua utilização.

## 📁 Estrutura planejada do projeto

```text
br-football-api/
├── .github/
│   └── workflows/
│       └── ci.yml
├── docs/
│   ├── ARQUITETURA.md
│   ├── MODELO_DE_DADOS.md
│   ├── ROADMAP.md
│   └── DECISOES_TECNICAS.md
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── br/com/brfootball/api/
│   │   │       ├── config/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── provider/
│   │   │       ├── dto/
│   │   │       ├── exception/
│   │   │       └── BrFootballApiApplication.java
│   │   └── resources/
│   │       └── application.yml
│   └── test/
├── .editorconfig
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

A estrutura poderá ser ajustada conforme a implementação, preservando a separação de responsabilidades.

## 🧪 Testes e qualidade

O projeto deverá possuir testes automatizados para garantir a confiabilidade das funcionalidades.

Serão considerados:

- Testes unitários dos serviços.
- Testes dos controllers.
- Testes de integração dos endpoints.
- Validação da leitura dos arquivos JSON.
- Verificação da integridade dos identificadores.
- Testes de filtros e paginação.
- Verificação dos códigos HTTP e respostas de erro.

A integração contínua deverá executar os testes e validar o build a cada alteração enviada ao repositório.

## 🔐 Segurança e disponibilidade

A API será inicialmente orientada à consulta pública de informações.

Serão considerados:

- Não armazenar credenciais no repositório.
- Utilizar variáveis de ambiente para configurações sensíveis.
- Padronizar tratamento de erros.
- Configurar CORS conforme os consumidores autorizados.
- Implementar controles de utilização quando necessário.
- Monitorar a saúde da aplicação.
- Evitar exposição de informações internas.

## 📌 Lista de ajustes e melhorias

O projeto está em planejamento e desenvolvimento. As próximas etapas incluem:

### Fundação

- [ ] Criar o repositório GitHub.
- [ ] Definir e documentar a arquitetura.
- [ ] Definir as versões das tecnologias.
- [ ] Criar o projeto Spring Boot.
- [ ] Configurar Maven Wrapper.
- [ ] Configurar estrutura de pacotes.
- [ ] Criar documentação técnica.

### Integração de dados

- [ ] Integrar o Brazilian Football Database.
- [ ] Implementar leitura dos arquivos JSON.
- [ ] Validar a estrutura dos dados recebidos.
- [ ] Implementar cache em memória.
- [ ] Preservar os identificadores originais.
- [ ] Planejar atualização automática dos dados.

### API de clubes

- [ ] Criar endpoint de listagem.
- [ ] Criar endpoint de consulta por ID.
- [ ] Implementar filtros por estado.
- [ ] Implementar filtros por cidade.
- [ ] Implementar filtros por situação.
- [ ] Implementar filtros por categoria.
- [ ] Implementar paginação e ordenação.
- [ ] Padronizar respostas e erros.

### Qualidade e publicação

- [ ] Implementar testes automatizados.
- [ ] Configurar documentação OpenAPI.
- [ ] Configurar Spring Boot Actuator.
- [ ] Configurar GitHub Actions.
- [ ] Publicar a primeira versão da API.
- [ ] Documentar exemplos de utilização.

### Evolução futura

- [ ] Expandir as consultas para todos os estados brasileiros.
- [ ] Avaliar persistência com PostgreSQL.
- [ ] Preparar suporte a novas entidades.
- [ ] Avaliar autenticação e controle de utilização.
- [ ] Integrar novos domínios de dados esportivos.

## 🚀 Como executar o projeto

Após a implementação inicial, o projeto poderá ser executado localmente utilizando Maven Wrapper.

```bash
# Clonar o repositório
git clone https://github.com/alexvieirasj/br-football-api.git

# Entrar no diretório
cd br-football-api

# Executar os testes
./mvnw test

# Executar a aplicação
./mvnw spring-boot:run
```

No Windows, utilize `mvnw.cmd` no lugar de `./mvnw`.

As configurações necessárias para executar a aplicação serão documentadas conforme a implementação.

## 🤝 Como contribuir

Toda contribuição será bem-vinda!

Você poderá ajudar com:

- Melhorias na arquitetura.
- Novos endpoints.
- Correções de problemas.
- Testes automatizados.
- Documentação.
- Melhorias de desempenho.
- Integrações com fontes de dados.

Para contribuir, abra uma Issue ou envie um Pull Request com as alterações propostas.

Consulte o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) para conhecer as orientações de contribuição.

## 👨🏻‍💻 Criador e colaboradores

Projeto idealizado e desenvolvido por **Alex Vieira**.

GitHub: [@alexvieirasj](https://github.com/alexvieirasj)

## 📝 Licença

A licença será definida antes da primeira versão pública estável.

A licença do código da API deverá ser tratada separadamente da licença e das condições de utilização dos dados fornecidos pelo Brazilian Football Database.

[⬆ Voltar ao topo](#-brazilian-football-api-)
