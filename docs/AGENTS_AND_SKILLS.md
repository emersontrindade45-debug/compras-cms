# Skills e Agentes — Compras CMS

Mapeamento de templates n8n reutilizáveis do repositório [awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates) para cada agente e workflow do projeto. Para cada componente: qual template usar como base, o que adaptar e onde fica no fluxo.

---

## Visão geral da arquitetura de agentes

```
Usuário
  │
  ▼
[Router Agent]  ←── identifica tipo de contratação (material / serviço / obra / SRP)
  │
  ├──▶ [Agente Normalizador]  ←── interpreta descrição, extrai atributos, gera variações
  │
  ├──▶ [Agente Coletor]
  │       ├── Fontes privadas (Firecrawl + Playwright)
  │       └── Fontes públicas (PNCP + Compras.gov)  [Fase 2]
  │
  ├──▶ [Agente Validador]  ←── mediana ±30% (determinístico) + aderência descritiva (IA)
  │
  └──▶ [Agente Documental]
          ├── Google Sheets (planilha operacional)
          └── Google Docs (relatório estruturado)
```

Todos os agentes são acionados pelo **workflow de orquestração n8n** via webhooks para a API Next.js. Cada agente tem um arquivo de prompt dedicado em `lib/agents/prompts/`.

---

## 1. Agente Normalizador

**Arquivo:** `lib/agents/normalizador.ts`
**Prompt:** `lib/agents/prompts/normalizador.txt`
**Endpoint:** `POST /api/pesquisa/normalizar`

### O que faz
Recebe a descrição livre do item, extrai atributos estruturados (marca, modelo, capacidade, unidade, voltagem, dimensão) e gera variações semânticas para ampliar a abrangência da busca.

### Template base do repositório
**`OpenAI_and_LLMs/AI Powered Web Scraping with Jina, Google Sheets and OpenAI _ the EASY way.json`**

O padrão `Information Extractor (LangChain)` desse template — que extrai campos estruturados de texto livre via schema JSON — é a base exata para extração de atributos do item. Adaptar:
- Substituir Jina pelo input de texto do usuário
- Substituir OpenAI por Claude (Anthropic SDK)
- Substituir Google Sheets pelo retorno JSON da API

### Configuração do nó de extração (adaptação)
```json
{
  "node": "Information Extractor",
  "model": "claude-sonnet-4-6",
  "schema": {
    "marca": "string | null",
    "modelo": "string | null",
    "capacidade": "string | null",
    "unidade": "string | null",
    "voltagem": "string | null",
    "dimensao": "string | null",
    "variacoes_semanticas": "string[]",
    "catmat_sugerido": "string | null"
  }
}
```

### Referências adicionais do repositório
- `AI_Research_RAG_and_Data_Analysis/DataForge Lite - AI URL Data Extractor.json` — padrão de webhook que aceita input e retorna schema estruturado via gpt-4o-mini; adaptar para receber descrição textual em vez de URL.

---

## 2. Agente Coletor — Fontes Privadas

**Arquivo:** `lib/agents/coletor.ts` (função `coletarFontesPrivadas`)
**Arquivo coleta:** `lib/coleta/firecrawl.ts` + `lib/coleta/playwright.ts`
**Endpoint:** `POST /api/coleta/privada`

### O que faz
Para cada variação semântica gerada, busca preços em fontes privadas (lojas especializadas, fabricantes, distribuidores), filtra domínios bloqueados e retorna resultados brutos com URL, preço, título e data/hora de coleta.

### Template base do repositório
**`AI_Research_RAG_and_Data_Analysis/Ultimate Scraper Workflow for n8n.json`**

O template mais completo para sites com JavaScript dinâmico. Usa Selenium Chrome com 70+ nós, captura de screenshots, análise com GPT-4O. Adaptar:
- Substituir Selenium por Firecrawl (mais simples para MVP; Playwright como fallback)
- Substituir GPT-4O por extração determinística de preço via regex brasileiro (`R$\s*[\d.,]+`)
- Adicionar filtro de domínios bloqueados antes de processar
- Substituir output genérico pelo schema `ResultadoBruto`

**`AI_Research_RAG_and_Data_Analysis/Autonomous AI crawler.json`**

Segundo template de referência — agente autônomo com LangChain + Supabase/PostgreSQL. Adaptar:
- LangChain AI Agent → Claude com ferramentas de HTTP
- Supabase → PostgreSQL via Drizzle (já no projeto)
- Substituir armazenamento genérico pela tabela `resultados` com `situacao = 'pendente'`

### Referência complementar
- `OpenAI_and_LLMs/AI agent that can scrape webpages.json` — agente ReAct que decide quando/como fazer scraping via HTTP, limpa HTML, converte para markdown. Usar como lógica de fallback quando Firecrawl não suportar o site.

### Schema de saída (`ResultadoBruto`)
```typescript
interface ResultadoBruto {
  url: string
  dominio: string
  titulo: string
  preco_raw: string        // string original extraída da página
  preco: number            // número parseado
  data_hora_coleta: string // ISO 8601
  tipo_fonte: 'privada' | 'publica'
}
```

### Lógica de bloqueio de domínios
Antes de processar qualquer resultado, verificar contra `lib/utils/dominios-bloqueados.ts`:
```typescript
const DOMINIOS_BLOQUEADOS = [
  'mercadolivre.com.br',
  'shopee.com.br',
  'amazon.com.br',
  'magazineluiza.com.br',
  'casasbahia.com.br',
  'americanas.com.br',
  'submarino.com.br',
  'pontofrio.com',
]
```

---

## 3. Agente Coletor — Fontes Públicas (Fase 2)

**Arquivo:** `lib/agents/coletor.ts` (função `coletarFontesPublicas`)
**Arquivos:** `lib/coleta/pncp.ts` + `lib/coleta/compras-gov.ts`
**Endpoint:** `POST /api/coleta/publica`

### O que faz
Consulta a API REST do PNCP e Compras.gov por contratos, atas de registro de preços e editais similares ao item pesquisado. Retorna referências públicas com: órgão, objeto, valor unitário, data, número de processo, URL.

### Template base do repositório
**`AI_Research_RAG_and_Data_Analysis/Host Your Own AI Deep Research Agent with n8n, Apify and OpenAI o3.json`**

Padrão de pesquisa autônoma recursiva: formulário → queries geradas por IA → scrape → análise → armazenamento. Adaptar:
- Formulário → webhook acionado pelo n8n orquestrador
- Apify search → chamadas diretas à API REST do PNCP (`api.pncp.gov.br`)
- OpenAI o3-mini → Claude para interpretar e filtrar resultados relevantes
- Notion → PostgreSQL tabela `resultados` com `tipo_fonte = 'publica'`

**`AI_Research_RAG_and_Data_Analysis/Hacker News Job Listing Scraper and Parser.json`**

Padrão de composição de múltiplas APIs (Algolia + HN API) com parsing estruturado por IA. Adaptar:
- Algolia API → API PNCP
- HN API → Compras.gov API
- Airtable → PostgreSQL

### Endpoints da API PNCP relevantes
```
GET https://api.pncp.gov.br/api/pncp/v1/contratos
  ?descricaoObjeto={query}
  &dataInicial={YYYY-MM-DD}
  &dataFinal={YYYY-MM-DD}

GET https://api.pncp.gov.br/api/pncp/v1/atas
  ?descricaoObjeto={query}
```

---

## 4. Agente Validador

**Arquivo:** `lib/agents/validador.ts`
**Prompt:** `lib/agents/prompts/validador.txt`
**Utilitário:** `lib/utils/mediana.ts` (determinístico, sem IA)
**Endpoint:** `POST /api/validacao`

### O que faz
Duas etapas em sequência:
1. **Determinística** (`lib/utils/mediana.ts`): calcula mediana, define faixa ±30%, classifica cada resultado como `aceito` ou `descartado` com justificativa textual gerada por código.
2. **IA** (`lib/agents/validador.ts`): para resultados `aceitos`, classifica aderência descritiva ao item original (score + observação). Não interfere nos preços.

### Template base do repositório
**`OpenAI_and_LLMs/Qualify new leads in Google Sheets via OpenAI's GPT-4.json`**

Padrão de pipeline de validação: trigger → IA avalia → atualiza status. Adaptar:
- Google Sheets Trigger → array de `ResultadoBruto` recebido via POST
- GPT-4 evaluation → Claude avaliando aderência descritiva
- Google Sheets Update → atualização da tabela `resultados` via Drizzle

### Implementação da mediana (sem IA)

```typescript
// lib/utils/mediana.ts

export function calcularMediana(precos: number[]): number {
  const sorted = [...precos].sort((a, b) => a - b)
  const mid = Math.floor(sorted.length / 2)
  return sorted.length % 2 !== 0
    ? sorted[mid]
    : (sorted[mid - 1] + sorted[mid]) / 2
}

export function calcularFaixaValida(mediana: number) {
  return { min: mediana * 0.7, max: mediana * 1.3 }
}

export function gerarJustificativaDescarte(preco: number, mediana: number): string {
  const desvio = ((preco - mediana) / mediana) * 100
  const direcao = desvio > 0 ? 'acima' : 'abaixo'
  return `Preço R$ ${preco.toFixed(2)} está ${Math.abs(desvio).toFixed(1)}% ${direcao} da mediana (R$ ${mediana.toFixed(2)}), fora da faixa de ±30%.`
}
```

### Prompt do agente validador (aderência descritiva)
```
Você é um especialista em compras públicas. Analise se o resultado abaixo
corresponde ao item pesquisado.

Item pesquisado: {descricao_original}
Atributos esperados: {atributos}

Resultado encontrado:
- Título: {titulo_resultado}
- Fonte: {dominio}
- URL: {url}

Responda em JSON:
{
  "aderencia": "compativel" | "parcialmente_compativel" | "incompativel",
  "score": 0.0-1.0,
  "observacao": "texto curto explicando a decisão"
}

Seja conservador: marque como incompatível se houver dúvida sobre atributos
críticos (voltagem, capacidade, modelo). Não invente informações.
```

---

## 5. Agente Documental

**Arquivo:** `lib/agents/documental.ts`
**Prompt:** `lib/agents/prompts/documental.txt`
**Dependências:** `lib/google/sheets.ts` + `lib/google/docs.ts`
**Endpoints:** `POST /api/documentos/sheets` e `POST /api/documentos/docs`

### O que faz
Recebe os resultados validados e aceitos, preenche a planilha Google Sheets com cálculos automáticos e gera o relatório no Google Docs preenchendo apenas os trechos variáveis dentro de um template fixo.

### Template base — Google Sheets
**`AI_Research_RAG_and_Data_Analysis/Scrape Trustpilot Reviews with DeepSeek, Analyze Sentiment with OpenAI.json`**

Pipeline completo de: coleta → análise IA → persistência em Google Sheets. Adaptar:
- Trustpilot scraping → resultados já validados passados por POST
- DeepSeek → sem IA (dados já processados)
- Google Sheets append → `lib/google/sheets.ts` com Service Account

**`Google_Drive_and_Google_Sheets/Qualify new leads in Google Sheets via OpenAI's GPT-4.json`**

Padrão de atualização de linhas no Sheets com status e observações. Adaptar:
- Trigger → POST endpoint
- GPT-4 scoring → resultados já classificados
- Sheets Update → append de novas linhas + fórmulas de consolidação

### Template base — Google Docs
**`Google_Drive_and_Google_Sheets/Summarize the New Documents from Google Drive and Save Summary in Google Sheet.json`**

Padrão de geração de conteúdo em Google Docs via API. Adaptar:
- Google Drive Trigger → POST com dados do relatório
- OpenAI summarize → Claude preenchendo apenas trechos variáveis
- Output → Google Docs com template fixo de relatório de pesquisa de preços

**`AI_Research_RAG_and_Data_Analysis/AI-Powered RAG Workflow For Stock Earnings Report Analysis.json`** (no repositório como `OpenAI_and_LLMs/`)

Pipeline completo: Google Drive PDF → RAG → OpenAI analysis → **salva em Google Docs**. A etapa de escrita no Docs é o padrão exato a replicar.

### Estrutura do template do relatório (Google Docs)
```
PESQUISA DE PREÇOS — CÂMARA MUNICIPAL DE SANTOS
Divisão de Compras

1. OBJETO PESQUISADO
   {objeto}

2. METODOLOGIA
   A pesquisa foi realizada em conformidade com o Art. 23 da Lei nº 14.133/2021
   e a IN SEGES/ME nº 65/2021, utilizando as seguintes fontes:
   {lista_de_fontes}

3. TABELA COMPARATIVA
   {tabela_resultados}

4. CONSOLIDAÇÃO
   Mediana: R$ {mediana}
   Faixa válida: R$ {faixa_min} a R$ {faixa_max}
   Preço de referência: R$ {preco_referencia}

5. FUNDAMENTAÇÃO LEGAL
   [texto fixo — Art. 23, Lei nº 14.133/2021]

6. OBSERVAÇÕES
   {observacoes_variaveis}

Data: {data}
Pesquisador: {nome_pesquisador}
```

A IA preenche apenas os campos entre `{}`. O restante é texto fixo no template.

### Prompt do agente documental (trechos variáveis)
```
Você é um auxiliar de redação de documentos de compras públicas.
Preencha APENAS os campos variáveis indicados abaixo com linguagem técnica,
clara e aderente às normas de compras públicas brasileiras.
Não reescreva, não expanda e não altere os campos fixos do template.

Dados da pesquisa:
{dados_json}

Campos a preencher:
- lista_de_fontes: enumere as fontes usadas (privadas e públicas, se houver)
- observacoes_variaveis: síntese dos critérios de aceite e descarte aplicados

Responda em JSON com os campos acima.
```

---

## 6. Router Agent

**Arquivo:** `lib/agents/router.ts`
**Endpoint:** `POST /api/pesquisa/rotear`

### O que faz
Classifica o tipo de contratação (material, serviço, obra, contratação direta, SRP) com base na descrição do item e define qual fluxo de coleta e quais fontes devem ser acionadas.

### Template base do repositório
**`OpenAI_and_LLMs/AI web researcher for sales.json`**

Padrão de agente de classificação: item → SerpAPI + ScrapingBee → Google Sheets com campos estruturados (domain, pricing, integrations, trial). Adaptar:
- Input de empresa → descrição do item de compras
- SerpAPI → sem pesquisa externa (classificação só por texto)
- Output de campos comerciais → `{ tipo_contratacao, fontes_recomendadas, observacao }`

### Prompt do router
```
Classifique o item abaixo para fins de pesquisa de preços em compras públicas.

Item: {descricao}

Responda em JSON:
{
  "tipo": "material" | "servico" | "obra" | "contratacao_direta" | "srp",
  "fontes_recomendadas": ["privada", "publica"] | ["privada"] | ["publica"],
  "justificativa": "texto curto"
}

Exemplos:
- "caneta esferográfica azul 1.0mm" → material, privada + publica
- "manutenção de ar-condicionado" → servico, privada + publica
- "reforma de banheiro" → obra, publica
- "fornecimento de água" → contratacao_direta, publica
```

---

## 7. Workflow n8n de Orquestração

**Arquivo n8n:** `n8n/fluxo-pesquisa-mvp.json`
**Webhook entry:** `POST /api/pesquisa/iniciar`

### Template base do repositório
**`AI_Research_RAG_and_Data_Analysis/Host Your Own AI Deep Research Agent with n8n, Apify and OpenAI o3.json`**

A lógica recursiva desse template (form → queries → search → analyze → store) é o padrão de orquestração mais próximo do fluxo do projeto. Adaptar:
- Form Trigger → Webhook acionado pela API Next.js
- Apify → chamadas para `/api/coleta/*`
- OpenAI análise → chamadas para `/api/validacao`
- Notion → chamadas para `/api/documentos/*`

### Sequência do workflow n8n (MVP)
```
1. Webhook Entrada
   POST { pesquisa_id, descricao, variacoes[] }
   Header: X-Webhook-Secret: {N8N_WEBHOOK_SECRET}

2. HTTP Request → POST /api/pesquisa/rotear
   Retorna: { tipo_contratacao, fontes_recomendadas }

3. HTTP Request → POST /api/pesquisa/normalizar
   Retorna: { atributos, variacoes }

4. HTTP Request → POST /api/coleta/privada
   Retorna: ResultadoBruto[]

5. HTTP Request → POST /api/validacao
   Retorna: ResultadoClassificado[]

6. [Condicional] Se fontes_recomendadas inclui 'publica' [Fase 2]:
   HTTP Request → POST /api/coleta/publica
   HTTP Request → POST /api/validacao (resultados públicos)

7. HTTP Request → POST /api/documentos/sheets
   Retorna: { spreadsheet_url }

8. HTTP Request → POST /api/documentos/docs
   Retorna: { docs_url, pdf_url }

9. Webhook Saída → notifica frontend
   POST /api/pesquisa/{id}/concluir
   Body: { status: 'concluida', spreadsheet_url, docs_url, pdf_url }
```

---

## 8. Pipeline RAG — Memória Histórica (Fase 3)

**Arquivo:** `lib/qdrant/colecoes.ts` + `lib/qdrant/embeddings.ts`
**Integrado em:** `lib/agents/normalizador.ts` (consulta antes de chamar Claude)

### Template base do repositório

**`AI_Research_RAG_and_Data_Analysis/Build a Tax Code Assistant with Qdrant, Mistral.ai and OpenAI.json`**

O template mais relevante para RAG com Qdrant + metadados estruturados. Usa:
- Qdrant collection com campos `chapter`, `section`, `title`
- Mistral para embeddings
- Filtros de metadata nas queries
- OpenAI para resposta final

Adaptar para o projeto:
- Coleção `pesquisas_historico` com campos: `item_normalizado`, `categoria`, `unidade`, `data_pesquisa`
- Embeddings via OpenAI `text-embedding-3-small` (ou Anthropic quando disponível)
- Filtros: `data_pesquisa > hoje - 365 dias` (preços do último ano)
- Threshold de similaridade: score > 0,85 para sugerir reaproveitamento

**`AI_Research_RAG_and_Data_Analysis/Building RAG Chatbot for Movie Recommendations with Qdrant and Open AI.json`**

Demonstra busca com `positive` e `negative examples` no Qdrant — útil para refinar resultados: buscar itens similares mas excluir os que foram descartados.

**`AI_Research_RAG_and_Data_Analysis/Vector Database as a Big Data Analysis Tool for AI Agents [1_3 anomaly].json`**

Detecção de anomalias com Qdrant — adaptar para detectar preços outliers em lote (preços muito fora do histórico para o mesmo item).

### Estrutura da coleção Qdrant
```json
{
  "collection": "pesquisas_historico",
  "vector_size": 1536,
  "distance": "Cosine",
  "payload_schema": {
    "pesquisa_id": "uuid",
    "item_normalizado": "string",
    "atributos": "object",
    "preco_mediana": "float",
    "data_pesquisa": "datetime",
    "total_aceitos": "integer"
  }
}
```

---

## 9. Integração Google Sheets (detalhe técnico)

**Arquivo:** `lib/google/sheets.ts`

### Template base do repositório
**`Google_Drive_and_Google_Sheets/Chat with a Google Sheet using AI.json`**

O nó `Google Sheets Tools` desse template (com sub-ferramentas para listar colunas, buscar registros e valores) mostra a API correta do Google Sheets no n8n. Adaptar a autenticação OAuth2 → Service Account para uso server-side.

### Estrutura da planilha gerada
```
Aba: Resultados
Colunas: Item | Loja/Órgão | Tipo Fonte | Preço | Data/Hora | Link | Situação | Observação Aderência | Motivo Descarte

Aba: Consolidação (gerada automaticamente)
- Mediana: =MEDIAN(D2:D{n})
- Média: =AVERAGE(D2:D{n})
- Menor válido: =MINIFS(D2:D{n}, G2:G{n}, "aceito")
- Outliers: formatação condicional nas linhas com Situação = "descartado"
```

---

## 10. Referência rápida: template → componente do projeto

| Template do repositório | Componente no projeto | Milestone |
|------------------------|-----------------------|-----------|
| `Ultimate Scraper Workflow` | `lib/coleta/firecrawl.ts` (base lógica) | M8 |
| `Autonomous AI Crawler` | `lib/agents/coletor.ts` | M8 |
| `AI agent that can scrape webpages` | `lib/coleta/playwright.ts` (fallback) | M8 |
| `AI Powered Web Scraping with Jina` | `lib/agents/normalizador.ts` (extração) | M7 |
| `DataForge Lite - AI URL Data Extractor` | `POST /api/pesquisa/normalizar` | M7 |
| `Build a Tax Code Assistant with Qdrant` | `lib/qdrant/colecoes.ts` | M13 |
| `Building RAG Chatbot with Qdrant` | `lib/qdrant/embeddings.ts` | M13 |
| `Vector DB anomaly detection` | detecção de outliers históricos | M13 |
| `Chat with Google Sheet using AI` | `lib/google/sheets.ts` | M10 |
| `Qualify new leads in Google Sheets` | `lib/agents/validador.ts` | M9 |
| `Summarize docs → Save in Google Sheet` | `lib/google/docs.ts` | M10 |
| `RAG Workflow Stock Analysis → Google Docs` | `lib/agents/documental.ts` | M10 |
| `AI Agent to chat with PostgreSQL` | `lib/db/queries/` (padrão de queries) | M6 |
| `Chat with Postgresql Database` | `POST /api/pesquisa/historico` | M6 |
| `Host Your Own AI Deep Research Agent` | `n8n/fluxo-pesquisa-mvp.json` | M11 |
| `Hacker News Scraper and Parser` | `lib/coleta/pncp.ts` (padrão multi-API) | M12 |
| `RAG:Context-Aware Chunking` | indexação histórico no Qdrant | M13 |
| `Supabase Insertion & Upsertion` | alternativa a Qdrant puro (pgvector) | M13 |
| `AI web researcher for sales` | `lib/agents/router.ts` | M5/M7 |
| `RAG Chatbot Google Drive + Gemini` | fallback de RAG com Google Drive | M13 |

---

## Como usar os templates

1. Acessar o arquivo `.json` no repositório pelo caminho indicado na tabela.
2. Importar no n8n: **Workflows → Import from File**.
3. Usar como referência para:
   - Estrutura de nós (quais nós conectar e em que ordem)
   - Configuração de credenciais (Service Account, API Keys)
   - Lógica de tratamento de erros (nós de error handling)
4. **Não usar o template diretamente em produção** — adaptá-lo ao schema do projeto e aos endpoints da API Next.js.
5. Exportar o workflow adaptado e versionar em `n8n/`.
