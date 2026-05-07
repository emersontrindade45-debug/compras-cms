# Compras CMS — Briefing do Projeto

Plataforma de pesquisa de preços e referências contratuais para a Divisão de Compras da Câmara Municipal de Santos. Automatiza buscas em fontes públicas (PNCP, Compras.gov) e privadas (lojas especializadas, fabricantes), aplica regra da mediana com tolerância de 30%, preenche Google Sheets e gera relatórios no Google Docs, tudo aderente à Lei nº 14.133/2021.

PRD completo: [docs/PRD.md](docs/PRD.md)

---

## Stack

| Camada | Tecnologia |
|--------|------------|
| Frontend | Next.js (App Router) + React + Tailwind CSS |
| Orquestração | n8n |
| IA | Claude (Sonnet/Opus) como primário; GPT-4.1 ou Gemini como suporte |
| Coleta web | Firecrawl (scraping estruturado), Playwright (fallback), Browser Use |
| Banco transacional | PostgreSQL |
| Banco vetorial / RAG | Qdrant |
| Documentos | Google Sheets + Google Docs + PDF export |
| E-mail | Resend |
| Auth | NextAuth.js (ou Supabase Auth) |

---

## Estrutura de pastas

```
compras-cms/
├── app/                        # Next.js App Router
│   ├── (auth)/
│   │   ├── login/
│   │   └── layout.tsx
│   ├── (dashboard)/
│   │   ├── pesquisa/           # Fluxo principal de pesquisa
│   │   ├── historico/          # Pesquisas anteriores
│   │   ├── relatorios/         # Visualização e exportação
│   │   └── layout.tsx
│   ├── api/
│   │   ├── pesquisa/           # Endpoints de orquestração
│   │   ├── coleta/             # Agentes coletores
│   │   ├── validacao/          # Agente validador
│   │   └── documentos/         # Integração Google Docs/Sheets
│   └── layout.tsx
├── components/
│   ├── ui/                     # Primitivos (Button, Input, Table, Badge)
│   ├── pesquisa/               # Componentes do fluxo de pesquisa
│   └── relatorio/              # Componentes de relatório
├── lib/
│   ├── agents/                 # Lógica dos agentes de IA
│   │   ├── router.ts
│   │   ├── normalizador.ts
│   │   ├── coletor.ts
│   │   ├── validador.ts
│   │   └── documental.ts
│   ├── google/                 # Integração Google Sheets/Docs
│   ├── coleta/                 # Firecrawl, Playwright
│   ├── db/                     # PostgreSQL (Drizzle ORM)
│   ├── qdrant/                 # Cliente vetorial
│   └── utils/
│       ├── mediana.ts          # Lógica estatística (determinística)
│       └── dominios-bloqueados.ts
├── docs/
│   └── PRD.md
├── n8n/                        # Workflows exportados do n8n (.json)
├── drizzle/                    # Migrations
├── public/
├── .env.local.example
└── CLAUDE.md
```

---

## Convenções de código

**Geral**
- TypeScript estrito em todo o projeto (`strict: true`).
- Imports absolutos com alias `@/` mapeado para a raiz do projeto.
- Nomes de arquivos em kebab-case; componentes React em PascalCase.
- Funções de servidor em arquivos `*.server.ts` ou dentro de `app/api/`.

**Frontend**
- App Router com Server Components por padrão; `"use client"` apenas quando necessário (interatividade, hooks).
- Tailwind CSS — sem CSS Modules nem styled-components.
- Componentes UI com [shadcn/ui](https://ui.shadcn.com/) como base; personalizados conforme identidade visual.
- Formulários com `react-hook-form` + `zod`.

**Banco de dados**
- ORM: Drizzle com PostgreSQL.
- Migrations versionadas em `drizzle/`.
- Nunca escrever SQL cru em componentes ou rotas de API — sempre via Drizzle queries.

**IA e agentes**
- IA usada apenas para: interpretação semântica, normalização, classificação de compatibilidade e preenchimento de trechos variáveis do relatório.
- IA **nunca** controla cálculo estatístico, estrutura de planilha ou redação integral de documentos.
- Regra da mediana ± 30% implementada em `lib/utils/mediana.ts` como lógica determinística pura.
- Prompts de sistema em arquivos `.txt` separados em `lib/agents/prompts/`.

**n8n**
- Workflows exportados como JSON em `n8n/` para versionamento.
- n8n aciona os endpoints da API Next.js para operações pesadas (coleta, validação, escrita no Google).

---

## Identidade visual

**Referência:** HubSpot minimalista — ferramenta de trabalho séria, limpa e funcional. Sem elementos decorativos desnecessários.

**Paleta**
| Token | Valor | Uso |
|-------|-------|-----|
| `primary` | `#0F4C81` | Azul institucional (ações primárias, links) |
| `primary-light` | `#EBF2FA` | Fundos de destaque, badges informativos |
| `success` | `#16A34A` | Preço aceito, status positivo |
| `warning` | `#D97706` | Pendente de revisão, atenção |
| `danger` | `#DC2626` | Descartado, erro, outlier |
| `neutral-900` | `#111827` | Texto principal |
| `neutral-500` | `#6B7280` | Texto secundário, labels |
| `neutral-100` | `#F3F4F6` | Fundo de tabelas, cards |
| `white` | `#FFFFFF` | Background principal |

**Tipografia**
- Fonte: `Inter` (Google Fonts).
- Títulos de seção: `text-base font-semibold text-neutral-900`.
- Labels de campo: `text-sm font-medium text-neutral-500`.
- Valores monetários: `font-mono text-neutral-900`.

**Componentes-chave**
- Tabela de resultados: linhas zebradas em `neutral-100`, badge colorido por situação (aceito / descartado / pendente / divergente).
- Botão primário: `bg-primary text-white rounded-md px-4 py-2` — sem sombras pesadas.
- Inputs: borda `neutral-300`, focus `ring-primary`.
- Cards: `bg-white border border-neutral-200 rounded-lg p-4` — sem elevação excessiva.

---

## Perfis de usuário

| Perfil | Permissões |
|--------|------------|
| `pesquisador` | Criar e executar pesquisas, revisar resultados, abrir links, exportar |
| `revisor` | Tudo do pesquisador + aprovar/rejeitar pesquisas de terceiros |

---

## Regras de negócio críticas

1. **Mediana ± 30%:** preços fora do intervalo `[mediana × 0,7 ; mediana × 1,3]` são automaticamente descartados e registrados com justificativa.
2. **Mínimo de 3 fontes distintas:** a pesquisa só é considerada válida quando há ao menos 3 preços aceitos de domínios diferentes.
3. **Marketplaces bloqueados:** Mercado Livre, Shopee, Amazon, Magazine Luiza, Casas Bahia e demais definidos em `lib/utils/dominios-bloqueados.ts`. Lista editável por administrador.
4. **Rastreabilidade obrigatória:** cada resultado (aceito ou descartado) deve ter: item, loja/órgão, preço, link direto, data/hora da coleta, tipo de fonte (pública/privada), observação de aderência, situação.
5. **Revisão humana antes da consolidação final:** o sistema sugere, o servidor confirma.
6. **Links diretos:** os links devem apontar para a página específica do produto, não para a home.

---

## Fases do produto

| Fase | Foco |
|------|------|
| MVP (Fase 1) | Login, pesquisa em fontes privadas, planilha Google Sheets, 3 preços válidos, relatório básico no Google Docs |
| Fase 2 | PNCP + Compras.gov, motor de aderência, histórico em PostgreSQL |
| Fase 3 | RAG em Qdrant, CATMAT/CATSER, reuso de histórico |
| Fase 4 | Painel gerencial, métricas, notificações, landing page |

**Entregar MVP antes de evoluir para Fase 2.**

---

## Variáveis de ambiente necessárias (`.env.local`)

```
# Banco
DATABASE_URL=

# Qdrant
QDRANT_URL=
QDRANT_API_KEY=

# IA
ANTHROPIC_API_KEY=
OPENAI_API_KEY=

# Google
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_SERVICE_ACCOUNT_JSON=

# Firecrawl
FIRECRAWL_API_KEY=

# Resend
RESEND_API_KEY=

# Auth
NEXTAUTH_SECRET=
NEXTAUTH_URL=

# n8n
N8N_WEBHOOK_SECRET=
```

---

## O que NÃO fazer

- Não usar marketplaces como fonte de preço.
- Não deixar a IA calcular mediana, média ou estatísticas — isso é código determinístico.
- Não gerar o documento inteiro com IA — apenas os trechos variáveis dentro de templates fixos.
- Não avançar para Fase 2 antes do MVP estar validado em uso real.
- Não criar abstrações antecipadas — resolver o que o fluxo atual exige.
