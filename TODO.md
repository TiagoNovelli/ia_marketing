# TODO — Desenvolvimento da Plataforma de Tendências Sohome

Passo a passo de implementação, do zero ao MVP funcional.
Stack: n8n self-hosted · Supabase · Groq API (free tier) · Retool · Custo: R$ 0/mês

---

## Fase 1 — Infraestrutura (Dia 1)

- [ ] **Supabase**
  - [ ] Criar conta em supabase.com
  - [ ] Criar projeto `sohome-trends`
  - [ ] Copiar `SUPABASE_URL` e `SUPABASE_ANON_KEY` para um `.env` local

- [ ] **Groq**
  - [ ] Criar conta em console.groq.com
  - [ ] Gerar API key
  - [ ] Copiar `GROQ_API_KEY` para o `.env`

- [ ] **n8n**
  - [ ] Instalar: `npm install -g n8n`
  - [ ] Iniciar: `n8n start`
  - [ ] Confirmar acesso em `http://localhost:5678`
  - [ ] Criar credencial Supabase (HTTP Header Auth com `apikey`)
  - [ ] Criar credencial Groq (HTTP Header Auth com `Authorization: Bearer ...`)

- [ ] **Retool**
  - [ ] Criar conta em retool.com (free até 5 usuários)
  - [ ] Conectar ao Supabase via integração nativa

---

## Fase 2 — Banco de Dados (Dia 1–2)

Criar as tabelas no Supabase (SQL Editor):

- [ ] Tabela `articles`
  ```sql
  create table articles (
    id uuid primary key default gen_random_uuid(),
    source text not null,
    title text not null,
    url text unique not null,
    published_at timestamptz,
    summary text,
    tags text[],
    category text,
    raw_content text,
    created_at timestamptz default now()
  );
  ```

- [ ] Tabela `trends`
  ```sql
  create table trends (
    id uuid primary key default gen_random_uuid(),
    name text unique not null,
    category text not null,
    thi_score integer default 0,
    status text default 'estavel',
    mention_count integer default 0,
    first_seen_at timestamptz default now(),
    last_seen_at timestamptz default now(),
    updated_at timestamptz default now()
  );
  ```

- [ ] Tabela `thi_history`
  ```sql
  create table thi_history (
    id uuid primary key default gen_random_uuid(),
    trend_id uuid references trends(id),
    week date not null,
    score integer not null,
    mention_count integer not null
  );
  ```

- [ ] Criar índices de performance
  ```sql
  create index on articles(category);
  create index on articles(published_at desc);
  create index on trends(thi_score desc);
  create index on trends(category);
  ```

---

## Fase 3 — Pipeline de Coleta no n8n (Dia 2–3)

- [ ] **Workflow: RSS Collector**
  - [ ] Nó Schedule Trigger → todo dia às 8h
  - [ ] Nó HTTP Request para cada feed RSS:
    - `https://www.archdaily.com.br/br/feed`
    - `https://www.dezeen.com/interiors/feed/`
    - `https://casavogue.globo.com/rss.xml`
    - `https://www.casaejardim.com/feed/`
    - `https://www.architecturaldigest.com/feed/rss`
  - [ ] Nó XML Parser → extrai título, link, pubDate, description
  - [ ] Nó Supabase (upsert em `articles` com `url` como chave única para deduplicar)

- [ ] **Workflow: AI Processor**
  - [ ] Nó Schedule Trigger → todo dia às 8h30 (após coleta)
  - [ ] Nó Supabase → busca artigos das últimas 24h sem `summary`
  - [ ] Nó HTTP Request → Groq API (`llama-3.3-70b-versatile`)
    ```
    Prompt: Analise este artigo de arquitetura/design e retorne JSON com:
    - summary: resumo em 2 frases em português
    - tags: array com até 5 palavras-chave (materiais, estilos, cores)
    - category: uma de [mobiliario, acabamentos, comportamento, consumo]
    - trends: array com nomes de tendências identificadas (ex: Japandi, Quiet Luxury)
    
    Artigo: {título} — {descrição}
    ```
  - [ ] Nó Supabase → atualiza `articles` com `summary`, `tags`, `category`
  - [ ] Nó Supabase → upsert em `trends` para cada tendência identificada

- [ ] **Workflow: THI Calculator**
  - [ ] Nó Schedule Trigger → toda segunda-feira às 9h
  - [ ] Nó Supabase → conta menções por tendência nos últimos 7 dias
  - [ ] Nó Supabase → conta menções nos 7 dias anteriores (semana passada)
  - [ ] Calcular score THI:
    - volume atual: 30 pontos (normalizado sobre máximo da semana)
    - variação semana a semana: 25 pontos
    - diversidade de fontes: 20 pontos
    - recorrência (semanas consecutivas): 25 pontos
  - [ ] Definir status: `crescendo` (>65) · `estavel` (35–65) · `saturando` (<35)
  - [ ] Nó Supabase → atualiza `thi_score` e `status` em `trends`
  - [ ] Nó Supabase → insere snapshot em `thi_history`

---

## Fase 4 — Dashboard no Retool (Dia 3–4)

- [ ] **Página: Dashboard**
  - [ ] Query: top 5 tendências por THI score
  - [ ] Query: artigos das últimas 24h
  - [ ] Componente: cards com nome, categoria, score e badge (↑ ↔ ↓)
  - [ ] Componente: tabela de artigos recentes com link e tags

- [ ] **Página: Tendências**
  - [ ] Query: todas as tendências com filtro por categoria e status
  - [ ] Componente: tabela com THI score, status, última menção
  - [ ] Componente: filtros por categoria (Mobiliário / Acabamentos / Comportamento / Consumo)

- [ ] **Página: Artigos**
  - [ ] Query: artigos com filtro por categoria, data e fonte
  - [ ] Componente: lista com título, fonte, resumo, tags e link original

- [ ] **Página: Radar THI**
  - [ ] Query: `thi_history` das últimas 8 semanas por tendência
  - [ ] Componente: gráfico de linha (evolução do score ao longo do tempo)

---

## Fase 5 — Notificações (Dia 4–5)

- [ ] **Workflow: Digest Semanal**
  - [ ] Nó Schedule Trigger → toda segunda-feira às 9h30
  - [ ] Nó Supabase → busca top 5 tendências crescendo
  - [ ] Nó Supabase → busca top 10 artigos da semana
  - [ ] Nó Gmail (ou SMTP) → monta e envia e-mail com resumo semanal
  - [ ] (opcional) Nó HTTP Request → Slack Webhook com resumo

---

## Fase 6 — Testes e Ajustes (Dia 5–7)

- [ ] Rodar coleta manualmente e verificar artigos salvos no Supabase
- [ ] Verificar qualidade dos resumos e tags gerados pelo Groq
- [ ] Ajustar prompt se necessário (idioma, formato do JSON, categorias)
- [ ] Verificar cálculo do THI com dados reais
- [ ] Apresentar painel para o time e coletar feedback
- [ ] Ajustar categorias e fontes conforme necessidade

---

## Fase 7 — Pipeline de Imagens (Semana 2)

- [ ] **Tabela `article_images` no Supabase**
  ```sql
  create table article_images (
    id uuid primary key default gen_random_uuid(),
    article_id uuid references articles(id),
    url text not null,
    storage_path text,
    colors text[],
    materials text[],
    style text,
    room_type text,
    analyzed boolean default false,
    created_at timestamptz default now()
  );
  ```

- [ ] **Workflow n8n: Image Extractor**
  - [ ] Nó Schedule Trigger → todo dia às 9h (após AI Processor)
  - [ ] Nó Supabase → busca artigos das últimas 24h
  - [ ] Nó XML/HTML Parser → extrai URLs de imagens das tags `<media:content>` e `<enclosure>`
  - [ ] Nó Supabase Storage → faz download e salva imagem em `/images/{article_id}/`
  - [ ] Nó Supabase → insere registro em `article_images` com `analyzed = false`

- [ ] **Workflow n8n: Image Analyzer (Groq Vision)**
  - [ ] Nó Schedule Trigger → todo dia às 9h30
  - [ ] Nó Supabase → busca imagens com `analyzed = false`
  - [ ] Nó HTTP Request → Groq API (`llama-3.2-11b-vision-preview`)
    ```
    Prompt: Analise esta imagem de arquitetura/design de interiores.
    Retorne JSON com:
    - colors: array com até 3 cores dominantes em português (ex: "verde-musgo", "bege")
    - materials: array com materiais identificados (ex: "mármore", "madeira natural", "aço escovado")
    - style: estilo predominante (ex: "Japandi", "Minimalismo", "Quiet Luxury", "Industrial")
    - room_type: tipo de ambiente (ex: "sala de estar", "cozinha", "quarto", "banheiro")
    ```
  - [ ] Nó Supabase → atualiza `article_images` com dados extraídos e `analyzed = true`
  - [ ] Nó Supabase → adiciona `colors` e `materials` nas `tags` do artigo pai

- [ ] **Página Retool: Moodboards**
  - [ ] Query: imagens agrupadas por `style` ou `trend`
  - [ ] Componente: grade de imagens estilo Pinterest com filtro por estilo/material/cor
  - [ ] Componente: painel lateral com cores e materiais mais frequentes da semana

---

## Fase 8 — Expansão de Fontes (Semana 2–3)

- [ ] Adicionar fontes restantes via RSS:
  - [ ] Architecture Hunter
  - [ ] DW Design Week
- [ ] Implementar scraping para fontes sem RSS:
  - [ ] CASACOR (n8n HTTP Request + CSS Selector)
  - [ ] Pinterest Trends (n8n HTTP Request + parsing manual)
- [ ] Integrar Google Trends API (pytrends via script Python ou serviço externo)

---

## Fase 9 — Web App (Opcional — Mês 2–3)

- [ ] Inicializar projeto Next.js: `npx create-next-app sohome-trends`
- [ ] Instalar dependências: `supabase-js`, `groq-sdk`, `tailwindcss`, `recharts`
- [ ] Migrar lógica de coleta para Vercel Edge Functions (ou manter n8n)
- [ ] Construir dashboard com componentes React
- [ ] Implementar autenticação com Clerk
- [ ] Deploy na Vercel: `vercel deploy`
- [ ] Configurar domínio `trends.sohome.com.br`

---

## Variáveis de Ambiente necessárias

Criar arquivo `.env` na raiz:

```
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_ANON_KEY=xxxx
GROQ_API_KEY=gsk_xxxx
SMTP_HOST=smtp.gmail.com
SMTP_USER=seuemail@gruposohome.com
SMTP_PASS=xxxx
SLACK_WEBHOOK_URL=https://hooks.slack.com/xxxx  # opcional
```

---

## Definição de Pronto (MVP)

O MVP está pronto quando:
- [ ] Coleta automática roda todo dia às 8h sem intervenção manual
- [ ] Artigos chegam com resumo, tags e categoria em português
- [ ] Painel no Retool mostra tendências com score THI atualizado
- [ ] Time recebe digest semanal por e-mail toda segunda
- [ ] Qualquer pessoa do time consegue acessar o painel sem ajuda
