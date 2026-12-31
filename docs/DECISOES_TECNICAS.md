# Decisões Técnicas — Brazilian Football API (v1)

Este documento registra as decisões arquiteturais e técnicas adotadas na primeira versão da **Brazilian Football API**, incluindo o contexto, as alternativas descartadas e as consequências de cada escolha.

---

## ADR-001: Runtime Java 25 LTS e versão do Spring Boot

- **Status:** Aceita (com condição de validação)
- **Contexto:** O projeto busca utilizar tecnologias modernas do ecossistema Java com foco em longevidade, legibilidade (`records`, *pattern matching*) e estabilidade para desenvolvimento contínuo.
- **Decisão:** Adotar **Java 25 LTS** com **Spring Boot 4.x** (Spring Web MVC), condicionada à validação de compatibilidade estável com `springdoc-openapi` e Jackson 3. Caso haja conflito de dependências na inicialização do projeto, utilizar **Spring Boot 3.5.x** como alternativa pragmática.
- **Consequências:**
  - *Positivas:* Acesso aos recursos mais recentes da JVM LTS e código mais enxuto com `records`.
  - *Atenção:* Requer versão atualizada do Eclipse IDE com suporte nativo ao JDK 25.

---

## ADR-002: Cache em memória imutável sem banco de dados na V1

- **Status:** Aceita
- **Contexto:** A primeira versão da API é exclusivamente de leitura (`GET`) sobre um volume estimado de poucos milhares de clubes brasileiros (poucos megabytes em JSON).
- **Decisão:** Não introduzir PostgreSQL ou Redis na V1. Carregar os dados em memória na inicialização em um snapshot imutável (`ClubCatalog`) mantido em um `AtomicReference<ClubCatalog>` dentro de `InMemoryClubRepository`.
- **Alternativas descartadas:**
  - *PostgreSQL desde o início:* Aumenta custo operacional, complexidade de deploy e sincronização sem ganho real para o volume atual.
  - *`List`/`Map` mutável com `.clear()` no reload:* Risco de leitura inconsistente ou lista vazia durante atualizações concorrentes.
- **Consequências:**
  - *Positivas:* Leituras sem bloqueio (*lock-free*), latência na casa de milissegundos e troca atômica de versão em atualizações programadas.
  - *Evolução:* A interface `ClubRepository` isola o armazenamento, permitindo migrar para PostgreSQL no futuro sem alterar o `ClubService`.

---

## ADR-003: Consumo do `br-football-database` via Bundle único + `ETag`

- **Status:** Aceita
- **Contexto:** Os dados oficiais residem no repositório público `br-football-database`. Consultar a API REST do GitHub para listar e baixar múltiplos arquivos individuais sofre *rate limit* rigoroso (60 req/hora sem autenticação por IP).
- **Decisão:**
  1. Consumir um único arquivo consolidado (ex.: `clubes-bundle.json`) publicado nos **GitHub Releases** do `br-football-database`.
  2. Utilizar o `RestClient` nativo do Spring.
  3. Enviar o header `If-None-Match` (`ETag`) nas verificações agendadas (`@Scheduled`) para evitar reprocessamento quando o GitHub retornar `304 Not Modified`.
  4. Manter a origem configurável via `application.yml` (`GitHubClubDataProvider` e `LocalClubDataProvider`) para desenvolvimento offline e testes.
- **Consequências:**
  - *Positivas:* Leitura atômica (nunca lê commits parciais da `main`), imune ao *rate limit* da API REST do GitHub e proteção contra dados corrompidos (se a validação falhar no reload, o catálogo anterior permanece ativo).

---

## ADR-004: Organização de pacotes por domínio (*Package-by-Feature*)

- **Status:** Aceita
- **Contexto:** A API começará com clubes e estados, mas evoluirá futuramente para competições, estádios e partidas.
- **Decisão:** Organizar o código por domínio (`club/`) deixando apenas infraestrutura transversal em `shared/` (`config`, `pagination`, `text`, `web`), em vez de separar na raiz por camadas técnicas (`controller/`, `service/`, `repository/`).
- **Consequências:**
  - *Positivas:* Alta coesão, facilidade para adicionar novos domínios sem misturar classes e possibilidade de usar visibilidade *package-private* do Java.

---

## ADR-005: Separação de modelos e interfaces apenas nas fronteiras

- **Status:** Aceita
- **Contexto:** Acoplar o JSON externo diretamente à resposta da API faz com que qualquer renomeação na base de dados quebre os consumidores da `/api/v1`. Por outro lado, criar interfaces para todas as classes gera código burocrático sem benefício.
- **Decisão:**
  - Separar explicitamente `ClubJson` (formato da base), `Club` (modelo interno imutável) e `ClubResponse` (contrato público da API).
  - Criar interfaces **apenas nas fronteiras arquiteturais**: `ClubDataProvider` e `ClubRepository`. Não criar `ClubService` + `ClubServiceImpl`.
- **Consequências:**
  - *Positivas:* Contrato HTTP protegido contra mudanças internas da base e código mais direto e fácil de manter.

---

## ADR-006: Paginação própria, limite máximo e ordenação controlada

- **Status:** Aceita
- **Contexto:** A V1 não utiliza Spring Data, e expor o `Page<T>` do framework acopla o JSON de resposta a detalhes internos do Spring. Além disso, parâmetros abertos sem limite permitem abuso de memória/serialização.
- **Decisão:**
  - Criar um `record PageResponse<T>(List<T> content, int page, int size, long totalElements, int totalPages)`.
  - Definir `size` padrão como `20` e **limite máximo (`maxSize`) de `100`**.
  - Restringir o parâmetro `sort` a uma *allowlist* explícita via `enum`.
- **Consequências:**
  - *Positivas:* Contrato JSON limpo, estável e protegido contra requisições abusivas (`?size=100000`).

---

## ADR-007: Normalização de texto nos filtros de busca

- **Status:** Aceita
- **Contexto:** Nomes de clubes e cidades brasileiras contêm acentuação variada (ex.: `"São Paulo"`, `"Caxias do Sul"`, `"Grêmio"`), mas consumidores frequentemente enviam parâmetros sem acento ou em minúsculas.
- **Decisão:** Normalizar strings (decomposição Unicode NFD + remoção de diacríticos + *lowercase*) na camada de comparação/índice para filtros textuais (`cidade`, `nome`).
- **Consequências:**
  - *Positivas:* Melhor experiência de uso da API (`?cidade=sao paulo` encontra `"São Paulo"`).

---

## ADR-008: Padronização de erros HTTP com RFC 7807 (`ProblemDetail`)

- **Status:** Aceita
- **Contexto:** APIs públicas precisam de respostas de erro previsíveis e padronizadas sem vazar *stack traces* ou detalhes internos da JVM.
- **Decisão:** Utilizar o suporte nativo do Spring Boot ao padrão **RFC 7807 (`ProblemDetail`)** centralizado em um `@RestControllerAdvice` (`shared/web`).
- **Consequências:**
  - *Positivas:* Elimina a necessidade de inventar um formato proprietário de erro e segue o padrão de mercado para APIs REST.

---

## ADR-009: Qualidade de código com Spotless e testes com fixtures locais

- **Status:** Aceita
- **Contexto:** Ferramentas apenas de análise (como Checkstyle) geram atrito manual na formatação. Além disso, testes que dependem de chamadas reais ao GitHub tornam o CI lento e instável.
- **Decisão:**
  - Adotar **Spotless** integrado ao `./mvnw verify` no GitHub Actions para formatação automática e padronizada.
  - Priorizar testes unitários de lógica pura (filtros, acentos, paginação, validação de JSON inválido) e testes de integração HTTP (`@SpringBootTest` + `MockMvc`) usando exclusivamente **fixtures JSON locais**.
- **Consequências:**
  - *Positivas:* Pipeline de CI rápido, determinístico e sem falhas por indisponibilidade externa.

---

## ADR-010: Segurança, Actuator restrito e Cache HTTP na borda

- **Status:** Aceita
- **Contexto:** Mesmo sendo uma API pública somente leitura, a exposição acidental de endpoints administrativos ou a ausência de cache pode comprometer a disponibilidade e a segurança.
- **Decisão:**
  - Expor **apenas** `/actuator/health` com `management.endpoint.health.show-details=never` em produção.
  - Configurar CORS explicitamente apenas para `GET` e `HEAD`.
  - Retornar headers `Cache-Control` e `ETag` nas respostas da API, permitindo absorção de tráfego via CDN/Cloudflare na borda (com *Rate Limiting* na borda).
- **Consequências:**
  - *Positivas:* Superfície de ataque reduzida ao mínimo e alta capacidade de resposta com baixíssimo consumo de recursos no servidor.
