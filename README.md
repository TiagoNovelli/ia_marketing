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

    subgraph INGEST["Ingestão (Make / n8n)"]
        SCHED["Scheduler Diário 06h"]
        NORM["Normalização e Deduplicação"]
        FRESH["Monitor de Frescor\nverifica se fonte respondeu"]
    end

    subgraph AI["Processamento IA (Claude / GPT-4)"]
        SUM["Resumo Inteligente\ntítulo · insight · oportunidade"]
        TAG["Extração de Entidades\nmaterial · cor · estilo · ambiente"]
        CLUS["Clusterização\nJapandi · Quiet Luxury · Wabi-sabi\nMinimalismo Quente · Curvas Orgânicas"]
        VIS["Análise Visual de Imagens\nGPT-4 Vision / Claude Vision"]
        THI["Trend Heat Index\nvelocidade · volume · recorrência"]
    end

    subgraph STORE["Banco de Dados (Airtable → Supabase)"]
        ARTS["Artigos Processados"]
        TRENDS["Tendências Identificadas"]
        PRODS["Catálogo Sohome"]
        SCORES["Scores THI por semana"]
    end

    subgraph UI["Interface (Softr MVP → Next.js)"]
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
| Variação semana a semana | 25% | Histórico Airtable/Supabase |
| Diversidade de fontes | 20% | Metadados de ingestão |
| Volume de buscas Google | 15% | Google Trends API |
| Engajamento visual (saves Pinterest) | 10% | Pinterest Trends |

---

## Fluxo Ponta a Ponta

```mermaid
sequenceDiagram
    participant F as Fonte
    participant M as Make/n8n
    participant AI as IA (Claude)
    participant DB as Airtable/Supabase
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

### Fase 1 — MVP sem código (R$ 190/mês)

| Camada | Ferramenta | Função |
|---|---|---|
| **Banco de dados** | Airtable (free) | Tendências, artigos e catálogo |
| **Automação** | Make / Integromat (free) | Pipeline RSS → IA → Airtable |
| **IA** | Claude API / ChatGPT Plus | Resumo, tags, clusterização |
| **Interface** | Softr ou Framer (R$ 80/mês) | Painel visual para o time |
| **Notificações** | Make + Gmail | Digest semanal |

### Fase 2 — Web App (R$ 300–500/mês)

| Camada | Ferramenta | Função |
|---|---|---|
| **Frontend** | Next.js + Tailwind | Dashboard interativo |
| **Backend** | Vercel Edge Functions | API routes + processamento |
| **Banco** | Supabase (PostgreSQL) | Escalabilidade + histórico |
| **Automação** | n8n (self-hosted) | Pipelines avançados |
| **Cache** | Redis (Upstash) | Performance do dashboard |
| **IA** | Claude API (claude-sonnet-4-6) | Análise + clusterização |
| **Imagens** | Claude Vision | Análise visual de fotos |

### Fase 3 — Produto Completo

| Camada | Ferramenta | Função |
|---|---|---|
| **Desktop** | Tauri 2 (Rust) | App nativo Windows/Mac |
| **Visualização** | deck.gl ou D3.js | Gráficos de tendências |
| **Local AI** | Ollama | Modo offline sem API key |
| **Protobuf** | Protocol Buffers | Contratos de dados tipados |
| **Auth** | Clerk ou Supabase Auth | Autenticação do time |

---

## Roadmap de Implementação

```mermaid
gantt
    title Roadmap — Sohome Trend Platform
    dateFormat  YYYY-MM-DD
    section Fase 1 · MVP (2 semanas)
    Setup Airtable + catálogo de produtos    :f1a, 2026-07-01, 3d
    Conectar 4 fontes RSS no Make            :f1b, 2026-07-04, 4d
    Prompt IA de análise e resumo            :f1c, 2026-07-08, 3d
    Painel básico no Softr/Notion            :f1d, 2026-07-11, 3d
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

## Custo Estimado

| Fase | Custo mensal | O que está incluso |
|---|---|---|
| **MVP (teste)** | R$ 0 | Airtable free + Make free + ChatGPT Plus já assinado |
| **MVP funcional** | R$ 190/mês | + Softr/Framer básico |
| **Web App** | R$ 400–600/mês | Next.js/Vercel + Supabase + Claude API + n8n |
| **Produto completo** | R$ 800–1.200/mês | Stack completa + domínio + infra robusta |

---

## Próximos Passos

- [ ] Validar fontes prioritárias e módulos com o time
- [ ] Criar conta Airtable e estruturar base de dados
- [ ] Configurar primeiros 4 RSS no Make (ArchDaily, Dezeen, Casa Vogue, Architectural Digest)
- [ ] Escrever e testar prompt de análise com Claude
- [ ] Montar painel MVP no Softr ou Notion
- [ ] Apresentar MVP funcional em 2 semanas
- [ ] Definir se avança para web app (Fase 2) ou mantém no-code

---

## Referências

- [worldmonitor](https://github.com/koala73/worldmonitor) — Inspiração de arquitetura: aggregation + AI synthesis + visual dashboard
- [ArchDaily RSS](https://www.archdaily.com.br/rss) — Feed principal de projetos
- [Dezeen RSS](https://www.dezeen.com/rss/) — Tendências globais de design
- [Google Trends API](https://trends.google.com/trends/) — Volume de buscas
- [Claude API](https://docs.anthropic.com) — Motor de IA para análise e resumos
