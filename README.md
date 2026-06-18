# Sohome Trend Intelligence Platform

> Radar criativo e estratégico para arquitetura, design e comportamento de consumo — inspirado na arquitetura do [worldmonitor](https://github.com/koala73/worldmonitor), adaptado para o mercado de interiores brasileiro.

---

## O que é

Uma plataforma de inteligência de tendências em tempo real que agrega **15+ fontes curadas** do setor de arquitetura, design e decoração, processa com IA e entrega insights visuais e acionáveis para o time Sohome — sem busca manual.

**Analogia com worldmonitor:**

| worldmonitor | Sohome Trend Platform |
|---|---|
| 500+ feeds globais de notícias | 15+ fontes de design e arquitetura |
| 15 categorias geopolíticas | 5 módulos temáticos |
| Country Instability Index (CII) | Trend Heat Index (THI) |
| Correlação militar + econômica | Correlação material + estilo + consumo |
| Radar financeiro (29 bolsas) | Radar de tendências (crescendo / estável / saturando) |
| 6 variantes de site | Painel unificado com filtros por módulo |
| Análise em 24 idiomas | Português + inglês para fontes globais |

---

## Arquitetura do Sistema

```mermaid
flowchart TD
    subgraph SOURCES["Fontes de Dados"]
        RSS["RSS Feeds\nArchDaily · Dezeen · Casa Vogue\nCasa e Jardim · Architectural Digest"]
        SCRAPE["Scraping\nPinterest Trends · CASACOR\nArchitecture Hunter · DW Design Week"]
        API["APIs Abertas\nGoogle Trends · TrendHunter"]
    end

    subgraph INGEST["Ingestão (n8n self-hosted)"]
        SCHED["Scheduler Diário 08h"]
        NORM["Normalização e Deduplicação"]
        FRESH["Monitor de Frescor\nverifica se fonte respondeu"]
    end

    subgraph AI["Processamento IA (Groq)"]
        SUM["Resumo Inteligente\ntítulo · insight · oportunidade"]
        TAG["Extração de Entidades\nmaterial · cor · estilo · ambiente"]
        CLUS["Clusterização\nJapandi · Quiet Luxury · Wabi-sabi\nMinimalismo Quente · Curvas Orgânicas"]
        VIS["Análise Visual de Imagens\nGroq Vision llama-3.2-11b"]
        THI["Trend Heat Index\nvelocidade · volume · recorrência"]
    end

    subgraph STORE["Banco de Dados (Supabase)"]
        ARTS["Artigos Processados"]
        TRENDS["Tendências Identificadas"]
        PRODS["Catálogo Sohome"]
        SCORES["Scores THI por semana"]
    end

    subgraph UI["Interface (Retool → Next.js)"]
        DASH["Dashboard Semanal"]
        RADAR["Radar de Tendências"]
        MOOD["Moodboards Automáticos"]
        MOB["Módulo Mobiliário"]
        ACAB["Módulo Acabamentos"]
        COMP["Módulo Comportamento"]
        CONS["Módulo Consumo"]
    end

    subgraph NOTIFY["Notificações"]
        EMAIL["E-mail Semanal"]
        SLACK["Slack Webhook"]
    end

    RSS --> NORM
    SCRAPE --> NORM
    API --> NORM
    SCHED --> NORM
    NORM --> FRESH
    FRESH --> SUM
    SUM --> TAG
    TAG --> CLUS
    CLUS --> VIS
    VIS --> THI
    SUM --> ARTS
    CLUS --> TRENDS
    THI --> SCORES
    ARTS --> DASH
    SCORES --> RADAR
    TRENDS --> MOOD
    TRENDS --> MOB
    TRENDS --> ACAB
    TRENDS --> COMP
    TRENDS --> CONS
    PRODS --> MOOD
    SCORES --> EMAIL
    SCORES --> SLACK
```

---

## Trend Heat Index (THI)

Equivalente ao Country Instability Index do worldmonitor — um score calculado automaticamente para cada tendência identificada.

```mermaid
flowchart LR
    A["Artigos mencionando\na tendência"] --> S
    B["Velocidade de crescimento\n(semana atual vs. anterior)"] --> S
    C["Diversidade de fontes\n(quantas fontes diferentes)"] --> S
    D["Volume de buscas\nGoogle Trends"] --> S
    S["THI Score\n0–100"] --> R1["↑ Crescendo\nTHI > 65"]
    S --> R2["→ Estável\nTHI 35–65"]
    S --> R3["↓ Saturando\nTHI < 35"]
```

**Sinais compostos no THI:**
| Sinal | Peso | Fonte |
|---|---|---|
| Volume de menções na semana | 30% | RSS + Scraping |
| Variação semana a semana | 25% | Histórico Supabase |
| Diversidade de fontes | 20% | Metadados de ingestão |
| Volume de buscas Google | 15% | Google Trends API |
| Engajamento visual (saves Pinterest) | 10% | Pinterest Trends |

---

## Fluxo Ponta a Ponta

```mermaid
sequenceDiagram
    participant F as Fonte
    participant M as n8n
    participant AI as Groq
    participant DB as Supabase
    participant UI as Painel
    participant T as Time Sohome

    F->>M: Novo artigo publicado (RSS/Scraping)
    M->>M: Normaliza · Deduplica · Verifica frescor
    M->>AI: Envia conteúdo + prompt de análise
    AI->>AI: Resume · Extrai entidades · Classifica
    AI->>DB: Salva artigo processado com tags
    DB->>DB: Recalcula THI das tendências afetadas
    DB->>UI: Dados disponíveis via API
    UI->>UI: Atualiza cards · Radar · Moodboards
    DB->>T: Digest semanal (e-mail + Slack)\nevery Monday 08h
```

---

## Módulos da Plataforma

### 5 Módulos Temáticos

```mermaid
mindmap
  root((Sohome\nTrend Platform))
    Dashboard
      Top 5 tendências da semana
      Materiais em alta
      Cores emergentes
      Palavras-chave crescendo
    Mobiliário
      Formatos e volumetrias
      Materiais e acabamentos
      Estilos identificados
      Marcas referenciadas
    Acabamentos
      Porcelanatos em alta
      Mármores e pedras
      Metais e texturas
      Paletas dominantes
    Comportamento
      Wellness e biofilia
      Sustentabilidade
      Quiet Luxury
      Novas gerações
    Consumo
      Crescimento de buscas
      Produtos mais salvos
      Intenção de compra
      Segmentos aquecendo
```

---

## Fontes de Dados

| Fonte | Categoria | Método | Atualização |
|---|---|---|---|
| ArchDaily Brasil | Projetos e arquitetura | RSS | Diária |
| Dezeen Interiors | Tendências globais | RSS | Diária |
| Casa Vogue | Decoração BR | RSS | Diária |
| Casa e Jardim | Decoração BR | RSS | Diária |
| Architectural Digest | Design global | RSS | Diária |
| CASACOR | Arquitetura BR | Scraping | Semanal |
| Architecture Hunter | Arquitetura global | RSS | Diária |
| TrendHunter | Comportamento | API | Semanal |
| Pinterest Trends | Consumo digital | Scraping | Semanal |
| Google Trends | Buscas em alta | API | Diária |
| DW Design Week | Feiras e lançamentos | RSS | Eventual |

---

## Stack Tecnológica

### Por que a stack do PowerPoint precisa de ajustes

| Ferramenta original | Problema | Substituto recomendado |
|---|---|---|
| **ChatGPT Plus** (R$ 110/mês) | Interface manual — não conecta a Make nem a nenhuma automação. Para automatizar é preciso a **API**, não o Plus. | **Claude API** (haiku) ~R$ 10/mês |
| **Make free** | Limite de 1.000 ops/mês. O projeto precisa de ~5.000–8.000 ops/mês (RSS + IA + banco). Estoura em dias. | **n8n self-hosted** no servidor interno (grátis, sem limite) |
| **Airtable free** | Limite de 1.000 linhas. Em 3 meses de coleta (~5.000 artigos) estoura. | **Supabase free** (PostgreSQL sem limite prático) |
| **Framer** (R$ 80/mês) | Ferramenta de design estático — não conecta a banco de dados dinamicamente. | **Softr** (conecta nativamente ao Supabase/Airtable) ou **Retool** (free) |

> O worldmonitor usa `@anthropic-ai/sdk` (Claude API), Convex (banco real-time), Vercel Edge Functions e Clerk — nenhuma ferramenta no-code. Para o MVP da Sohome o no-code ainda faz sentido, mas com as ferramentas certas.

---

### Fase 1 — MVP no-code (R$ 0/mês)

| Camada | Ferramenta | Custo | Por quê |
|---|---|---|---|
| **Banco de dados** | Supabase (free) | R$ 0 | PostgreSQL real, sem limite de linhas, API REST nativa |
| **Automação** | n8n self-hosted | R$ 0 | Roda no servidor interno — sem limite de operações |
| **IA texto** | Groq free tier (`llama-3.3-70b-versatile`) | R$ 0 | 14.400 req/dia — projeto usa ~55/dia |
| **IA imagens** | Groq free tier (`llama-3.2-11b-vision-preview`) | R$ 0 | ~100 imagens/dia dentro do free tier |
| **Interface** | Retool (free até 5 usuários) | R$ 0 | Dashboard dinâmico conectado ao Supabase |
| **Notificações** | n8n + Gmail / Slack | R$ 0 | Digest semanal automático via workflow |

### Fase 2 — Web App (~R$ 200–350/mês)

| Camada | Ferramenta | Função |
|---|---|---|
| **Frontend** | Next.js + Tailwind | Dashboard interativo — mesmo stack do worldmonitor |
| **Backend** | Vercel Edge Functions | API routes + processamento — idem worldmonitor |
| **Banco** | Supabase (PostgreSQL) | Histórico completo + full-text search |
| **Automação** | n8n self-hosted (Railway) | Pipelines sem limite de operações |
| **Cache** | Redis via Upstash (free) | Performance — idem worldmonitor |
| **IA sumário** | Claude API `claude-haiku-4-5` | Barato para volume (~R$ 15/mês) |
| **IA análise** | Claude API `claude-sonnet-4-6` | Clusterização e insights complexos |
| **IA imagens** | Groq Vision (`llama-3.2-11b-vision-preview`) | Análise visual de materiais e cores |
| **Auth** | Clerk (free até 10k MAU) | Acesso por time — idem worldmonitor |

### Fase 3 — Produto Completo

| Camada | Ferramenta | Função |
|---|---|---|
| **Visualização** | D3.js / Recharts | Radar de tendências e gráficos THI |
| **RSS parsing** | `fast-xml-parser` (Node.js) | Mesmo lib do worldmonitor, sem depender de Make |
| **Local AI** | Ollama | Modo offline sem API key — idem worldmonitor |
| **Validação** | Zod | Contratos de dados tipados — idem worldmonitor |
| **Desktop** | Tauri 2 (Rust) | App nativo opcional — idem worldmonitor |

---

## Roadmap de Implementação

```mermaid
gantt
    title Roadmap — Sohome Trend Platform
    dateFormat  YYYY-MM-DD
    section Fase 1 · MVP (2 semanas)
    Setup Supabase + tabelas                 :f1a, 2026-07-01, 3d
    Instalar n8n + conectar 4 RSS            :f1b, 2026-07-04, 4d
    Prompt IA no Groq + análise e resumo     :f1c, 2026-07-08, 3d
    Painel básico no Retool                  :f1d, 2026-07-11, 3d
    Teste com o time e ajustes               :f1e, 2026-07-14, 2d

    section Fase 2 · Expansão (1 mês)
    Expandir para 11+ fontes                 :f2a, 2026-07-16, 5d
    Implementar THI score                    :f2b, 2026-07-21, 7d
    Dashboard visual com cards e filtros     :f2c, 2026-07-28, 7d
    Moodboards automáticos                   :f2d, 2026-08-04, 5d
    Digest semanal por e-mail/Slack          :f2e, 2026-08-09, 3d

    section Fase 3 · Produto (2–3 meses)
    Migrar para Next.js + Supabase           :f3a, 2026-08-12, 14d
    Análise visual de imagens (Vision API)   :f3b, 2026-08-26, 14d
    Radar interativo de previsão             :f3c, 2026-09-09, 10d
    Área de favoritos por projeto            :f3d, 2026-09-19, 7d
    App desktop com Tauri (opcional)         :f3e, 2026-09-26, 14d
```

---

## Custo Estimado (corrigido)

O custo é determinístico — não sobe sozinho. Ele só muda se você adicionar fontes, aumentar frequência de coleta ou expandir para mais usuários.

**MVP: 11 fontes × 5 artigos/dia × 1 coleta/dia × ~5 usuários**

| Item | Custo mensal | Notas |
|---|---|---|
| Supabase | R$ 0 | Free tier comporta anos de histórico nesse volume |
| Retool | R$ 0 | Free até 5 usuários |
| Groq API (free tier) | R$ 0 | 14.400 req/dia — projeto usa ~55/dia (< 0,4% do limite) |
| n8n self-hosted | R$ 0 | Roda no servidor interno da Sohome — sem limite de operações |
| **Total MVP** | **R$ 0/mês** | |

> **Requisito do n8n self-hosted:** o servidor precisa estar ligado no horário da coleta. Agendar para horário comercial (ex: 8h) resolve se a máquina não fica ligada 24h.
>
> ```bash
> npm install -g n8n
> n8n start
> # acessa em http://localhost:5678
> ```

**Modelos recomendados no Groq:**

| Modelo | Uso | Qualidade | Custo |
|---|---|---|---|
| `llama-3.3-70b-versatile` | Análise, clusterização, THI | ótima | free tier |
| `llama-3.1-8b-instant` | Resumos rápidos em volume | boa | free tier |
| `llama-3.2-11b-vision-preview` | Análise visual de imagens | boa | free tier |
| `llama-3.2-90b-vision-preview` | Análise visual mais precisa | ótima | free tier |

**Groq Vision — análise de imagens:**

O `llama-3.2-11b-vision-preview` analisa imagens de arquitetura e extrai materiais, cores, estilo e tipo de ambiente — tudo no free tier.

Para ~100 imagens/dia (55 artigos × ~2 imagens cada), o volume está dentro do free tier. Referência de custo por volume:

Cada imagem gera ~1.500 tokens (imagem + prompt + resposta JSON).

| Volume | Tokens/mês | `llama-3.2-11b-vision` ($0,18/1M) | `llama-3.2-90b-vision` ($0,90/1M) |
|---|---|---|---|
| 100 imagens/dia | 4,5M | **R$ 0** (free tier) | **R$ 0** (free tier) |
| 1.000 imagens/dia | 45M | ~R$ 45/mês | ~R$ 225/mês |

> 1.000 imagens/dia exigiria muito mais fontes ou coleta de galerias inteiras — fora do escopo atual (11 fontes × ~2 imagens/artigo = ~110/dia).
>
> Preços do Groq mudam com frequência — confirmar em **console.groq.com/settings/billing** antes de ir para produção.

> **Groq ≠ Ollama.** Groq é cloud (sem instalar nada, free tier generoso). Ollama roda localmente na máquina — útil para modo offline, mas exige hardware dedicado. O worldmonitor suporta ambos; para o MVP da Sohome, Groq é o caminho mais simples.

**O que faria o custo subir (e só se você quiser):**

| Decisão | Impacto |
|---|---|
| Adicionar mais fontes (Instagram, Houzz...) | +chamadas de API |
| Coletar a cada hora em vez de 1x/dia | 24× mais req/dia no Groq → ainda no free tier |
| Expandir para outros times / lojas da rede | Retool pago (~$10/usuário) |
| Guardar imagens no banco | Supabase Storage pago |
| Migrar para web app próprio (Next.js) | +Vercel ~R$ 100/mês |

> O worldmonitor parece "grátis" porque o código é open-source (AGPL-3.0) — mas quem hospeda paga Vercel, Redis, APIs e afins. Eles inclusive têm `dodopayments-checkout` no código para cobrar pelo serviço hospedado.

---

## Próximos Passos

- [ ] Validar fontes prioritárias e módulos com o time
- [ ] Criar conta **Supabase** (não Airtable) e estruturar tabelas
- [ ] Instalar **n8n** no servidor (`npm install -g n8n`) e configurar primeiros 4 RSS
- [ ] Gerar **chave da Groq API** (console.groq.com) — free tier
- [ ] Escrever e testar prompt de análise (resumo + tags + categoria)
- [ ] Montar painel no **Retool** conectado ao Supabase
- [ ] Apresentar MVP funcional em 2 semanas
- [ ] Definir se avança para web app (Next.js) ou mantém no-code

---

## Referências

- [worldmonitor](https://github.com/koala73/worldmonitor) — Inspiração de arquitetura: aggregation + AI synthesis + visual dashboard
- [ArchDaily RSS](https://www.archdaily.com.br/rss) — Feed principal de projetos
- [Dezeen RSS](https://www.dezeen.com/rss/) — Tendências globais de design
- [Google Trends API](https://trends.google.com/trends/) — Volume de buscas
- [Claude API](https://docs.anthropic.com) — Motor de IA para análise e resumos
