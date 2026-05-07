# PLAN — Plano de Execução: Compras CMS

Ordem de construção: **interface primeiro, backend depois**. Cada milestone é uma branch isolada com objetivo claro, lista de entregas verificável e commit final padronizado. Não iniciar o próximo milestone antes de fechar o anterior.

---

## Visão geral dos milestones

| # | Branch | Foco | Fase do Produto |
|---|--------|------|-----------------|
| M0 | `setup/projeto-base` | Setup, scaffold e design system | — |
| M1 | `ui/autenticacao` | Telas de login e layout autenticado | MVP |
| M2 | `ui/fluxo-pesquisa` | Interface completa do fluxo de pesquisa | MVP |
| M3 | `ui/revisao-resultados` | Tela de revisão e confirmação humana | MVP |
| M4 | `ui/historico-relatorios` | Histórico e visualização de relatório | MVP |
| M5 | `backend/auth` | Auth real com NextAuth + banco | MVP |
| M6 | `backend/banco-schema` | Schema PostgreSQL + Drizzle migrations | MVP |
| M7 | `backend/agente-normalizador` | Agente IA de interpretação semântica | MVP |
| M8 | `backend/agente-coletor` | Coleta Firecrawl + bloqueio de marketplaces | MVP |
| M9 | `backend/agente-validador` | Validação, mediana ±30%, descarte | MVP |
| M10 | `backend/google-integration` | Google Sheets + Google Docs | MVP |
| M11 | `backend/orquestracao-n8n` | Workflow n8n conectando todo o fluxo | MVP |
| M12 | `integracao/pncp-compras-gov` | Fontes públicas PNCP + Compras.gov | Fase 2 |
| M13 | `integracao/rag-qdrant` | Vetorização e memória histórica | Fase 3 |
| M14 | `feature/painel-gerencial` | Dashboard, métricas, perfil revisor | Fase 4 |
| M15 | `deploy/producao` | Deploy, variáveis de ambiente, CI básico | — |

---

## M0 — Setup e design system

**Branch:** `setup/projeto-base`
**Objetivo:** Repositório configurado, stack instalada, paleta e tipografia aplicadas, componentes UI base disponíveis para todos os outros milestones.

### Entregas

- [ ] `npx create-next-app@latest` com TypeScript, Tailwind CSS e App Router
- [ ] Alias `@/` configurado em `tsconfig.json`
- [ ] `strict: true` ativado no TypeScript
- [ ] Paleta de cores definida em `tailwind.config.ts` com tokens: `primary`, `primary-light`, `success`, `warning`, `danger`, `neutral-*`
- [ ] Fonte Inter configurada via `next/font/google`
- [ ] shadcn/ui instalado e inicializado (`npx shadcn@latest init`)
- [ ] Componentes shadcn adicionados: `Button`, `Input`, `Badge`, `Table`, `Card`, `Dialog`, `Separator`, `Skeleton`
- [ ] `.env.local.example` criado com todas as variáveis documentadas no CLAUDE.md
- [ ] Estrutura de pastas criada: `app/(auth)`, `app/(dashboard)`, `components/ui`, `components/pesquisa`, `components/relatorio`, `lib/agents`, `lib/google`, `lib/coleta`, `lib/db`, `lib/utils`, `n8n/`, `drizzle/`
- [ ] `lib/utils/mediana.ts` — stub com assinatura da função (implementação no M9)
- [ ] `lib/utils/dominios-bloqueados.ts` — lista inicial de marketplaces bloqueados
- [ ] `README.md` com instruções de setup local
- [ ] Lint (ESLint) e Prettier configurados
- [ ] `npm run dev` sobe sem erros

**Commit final:**
```
chore: setup inicial — Next.js, Tailwind, shadcn/ui e design system base
```

---

## M1 — UI: Autenticação

**Branch:** `ui/autenticacao`
**Objetivo:** Telas de login funcionais visualmente (sem auth real), layout do dashboard autenticado com navegação lateral.

### Entregas

- [ ] `app/(auth)/login/page.tsx` — tela de login com campo e-mail + senha
  - Logo institucional placeholder
  - Botão "Entrar" com estado de loading (visual)
  - Mensagem de erro de credenciais (visual, mockada)
  - Layout centralizado, fundo `white`, card `border border-neutral-200`
- [ ] `app/(auth)/layout.tsx` — layout sem sidebar (só conteúdo centralizado)
- [ ] `app/(dashboard)/layout.tsx` — layout com sidebar fixa
  - Sidebar: logo, links de navegação (Pesquisa, Histórico, Relatórios), perfil do usuário (nome + badge de perfil), botão Sair
  - Conteúdo principal com padding adequado
  - Responsivo: sidebar recolhível em telas menores
- [ ] `components/ui/Sidebar.tsx` — componente de navegação lateral
- [ ] `components/ui/UserBadge.tsx` — exibe nome e perfil (`pesquisador` / `revisor`)
- [ ] Página `app/(dashboard)/page.tsx` — redirect para `/pesquisa` (placeholder)
- [ ] Estados visuais do link ativo na sidebar com `primary`
- [ ] Todas as telas passam em `npm run build` sem erros de tipo

**Commit final:**
```
feat(ui): telas de autenticação e layout do dashboard com sidebar
```

---

## M2 — UI: Fluxo de pesquisa

**Branch:** `ui/fluxo-pesquisa`
**Objetivo:** Interface completa do fluxo principal — do input do item até o disparo da pesquisa — com dados mockados.

### Entregas

- [ ] `app/(dashboard)/pesquisa/page.tsx` — página principal de pesquisa
- [ ] `components/pesquisa/FormPesquisa.tsx` — formulário de entrada do item
  - Campo de texto livre "Descrição do item" (react-hook-form + zod)
  - Botão "Pesquisar" com estado de loading/spinner
  - Validação: mínimo 10 caracteres
- [ ] `components/pesquisa/AtributosExtraidos.tsx` — exibe atributos identificados pela IA (mockado)
  - Tags para: marca, modelo, capacidade, unidade, voltagem
  - Botão "Confirmar atributos" / "Editar"
- [ ] `components/pesquisa/VariacoesSugeridas.tsx` — lista variações semânticas sugeridas
  - Checkboxes para selecionar quais variações incluir na busca
  - Botão "Iniciar coleta"
- [ ] `components/pesquisa/StatusColeta.tsx` — indicador de progresso da coleta
  - Etapas visuais: Normalizando → Coletando fontes privadas → Validando → Concluído
  - Barra de progresso ou step indicator
  - Contagem de resultados encontrados em tempo real (mockado com setTimeout)
- [ ] Dados mock em `lib/mocks/pesquisa.ts` para desenvolvimento sem backend
- [ ] Navegação: após "pesquisa concluída" redireciona para `/pesquisa/[id]/revisao`
- [ ] `app/(dashboard)/pesquisa/[id]/page.tsx` — redirect para revisão

**Commit final:**
```
feat(ui): fluxo de pesquisa — formulário, atributos, variações e status de coleta
```

---

## M3 — UI: Revisão de resultados

**Branch:** `ui/revisao-resultados`
**Objetivo:** Tela de revisão humana com tabela de resultados, ações de aceite/rejeição e painel de consolidação.

### Entregas

- [ ] `app/(dashboard)/pesquisa/[id]/revisao/page.tsx` — tela de revisão
- [ ] `components/pesquisa/TabelaResultados.tsx` — tabela principal de resultados coletados
  - Colunas: Fonte, Tipo (pública/privada), Preço, Aderência, Situação, Link, Data/Hora
  - Badge de situação colorido: `aceito` (success), `descartado` (danger), `pendente` (warning), `divergente` (neutral)
  - Linhas zebradas com `neutral-100`
  - Botões por linha: "Abrir link", "Aceitar", "Descartar", "Marcar como divergente"
  - Linha expandível com motivo do descarte automático
- [ ] `components/pesquisa/PainelConsolidacao.tsx` — painel lateral/inferior de resumo
  - Mediana calculada
  - Faixa válida (mediana ×0,7 a ×1,3)
  - Contador: N aceitos / N descartados / N pendentes
  - Alerta quando há menos de 3 preços aceitos
  - Botão "Confirmar e gerar documentos" (habilitado só com ≥3 aceitos)
- [ ] `components/pesquisa/MotorDescarte.tsx` — modal com detalhamento do descarte automático
  - Exibe: preço, mediana de referência, desvio percentual, motivo
- [ ] `components/pesquisa/LinkAbertura.tsx` — botão que abre link em nova aba com aviso de conferência visual
- [ ] Filtros na tabela: por situação, por tipo de fonte
- [ ] Dados mock expandidos em `lib/mocks/resultados.ts` com ao menos 8 resultados variados

**Commit final:**
```
feat(ui): tela de revisão — tabela de resultados, consolidação e ações humanas
```

---

## M4 — UI: Histórico e relatórios

**Branch:** `ui/historico-relatorios`
**Objetivo:** Telas de histórico de pesquisas e visualização/exportação de relatório gerado.

### Entregas

- [ ] `app/(dashboard)/historico/page.tsx` — lista de pesquisas anteriores
  - Tabela: item pesquisado, data, usuário, status (em andamento / concluída / aguardando revisão), ações
  - Busca por descrição do item
  - Paginação (visual, mockada)
  - Botão "Ver detalhes" → abre pesquisa específica
- [ ] `app/(dashboard)/relatorios/page.tsx` — lista de relatórios gerados
  - Cards por relatório: item, data, link para Google Docs, link para PDF, status de exportação
- [ ] `app/(dashboard)/relatorios/[id]/page.tsx` — visualização do relatório
  - Preview em texto estruturado com: objeto pesquisado, metodologia, tabela comparativa, links, fundamentação legal
  - Botões: "Abrir no Google Docs", "Exportar PDF", "Exportar planilha"
- [ ] `components/relatorio/PreviewRelatorio.tsx` — componente de preview textual
- [ ] `components/relatorio/BotoesExportacao.tsx` — ações de exportação
- [ ] `components/relatorio/TabelaComparativa.tsx` — tabela dos 3 preços válidos com mediana destacada
- [ ] Estado vazio (empty state) em histórico e relatórios quando não há dados

**Commit final:**
```
feat(ui): histórico de pesquisas e visualização/exportação de relatórios
```

---

## M5 — Backend: Autenticação real

**Branch:** `backend/auth`
**Objetivo:** Login funcional com NextAuth.js, sessão persistida, proteção de rotas, perfis pesquisador/revisor.

### Entregas

- [ ] Instalar e configurar NextAuth.js v5
- [ ] Provider: Credentials (e-mail + senha com bcrypt)
- [ ] `app/api/auth/[...nextauth]/route.ts` — handler do NextAuth
- [ ] Middleware `middleware.ts` — protege todas as rotas `(dashboard)`, redireciona para `/login` se sem sessão
- [ ] Schema inicial de usuários no banco (integrado com M6): `id`, `email`, `password_hash`, `role`, `name`, `created_at`
- [ ] Seed de usuários de teste: 1 pesquisador + 1 revisor
- [ ] `lib/auth.ts` — helpers: `getSession()`, `requireRole()`, `getCurrentUser()`
- [ ] Substituir mock de usuário nos componentes pela sessão real
- [ ] Botão "Sair" funcional na sidebar
- [ ] Página de erro de autenticação (`app/(auth)/login/error/page.tsx`)
- [ ] Variáveis `NEXTAUTH_SECRET` e `NEXTAUTH_URL` documentadas e validadas no startup

**Commit final:**
```
feat(auth): NextAuth com credentials, sessão, middleware de proteção e perfis
```

---

## M6 — Backend: Schema do banco e migrations

**Branch:** `backend/banco-schema`
**Objetivo:** Schema PostgreSQL completo com Drizzle ORM, migrations versionadas e queries base.

### Entregas

- [ ] Instalar Drizzle ORM + `drizzle-kit` + `postgres` driver
- [ ] `lib/db/index.ts` — instância do cliente Drizzle
- [ ] `lib/db/schema.ts` — definição das tabelas:
  - `users` — id, email, password_hash, name, role, created_at
  - `pesquisas` — id, user_id, descricao_original, status, created_at, updated_at
  - `atributos_extraidos` — id, pesquisa_id, tipo, valor
  - `resultados` — id, pesquisa_id, nome_item, loja_orgao, preco, link, data_hora_coleta, tipo_fonte, situacao, motivo_descarte, observacao_aderencia
  - `relatorios` — id, pesquisa_id, google_docs_url, google_sheets_url, pdf_url, created_at
- [ ] Migration inicial gerada com `drizzle-kit generate`
- [ ] `drizzle/` com arquivo de migration versionado
- [ ] `lib/db/queries/` — queries tipadas por entidade (sem SQL cru fora desse diretório)
- [ ] Script `npm run db:migrate` e `npm run db:seed`
- [ ] `DATABASE_URL` validada no startup com mensagem clara de erro se ausente

**Commit final:**
```
feat(db): schema Drizzle, migrations e queries base para todas as entidades
```

---

## M7 — Backend: Agente normalizador

**Branch:** `backend/agente-normalizador`
**Objetivo:** Agente de IA que interpreta a descrição livre do item, extrai atributos e gera variações semânticas de busca.

### Entregas

- [ ] `lib/agents/prompts/normalizador.txt` — prompt de sistema do agente
- [ ] `lib/agents/normalizador.ts` — função `normalizarItem(descricao: string)` que retorna:
  - `atributos`: `{ marca?, modelo?, capacidade?, unidade?, voltagem?, dimensao?, outros[] }`
  - `variacoes`: string[] com descrições semânticas equivalentes
  - `catmat_sugerido?`: código CATMAT quando identificável
- [ ] Integração com Anthropic SDK (Claude Sonnet como primário)
- [ ] `app/api/pesquisa/normalizar/route.ts` — POST endpoint que recebe `{ descricao }` e retorna normalização
- [ ] Substituir mock de `AtributosExtraidos` e `VariacoesSugeridas` pelo endpoint real
- [ ] Tratamento de erro: timeout, falha da API, resposta malformada
- [ ] Logs estruturados da chamada (modelo usado, tokens, latência)

**Commit final:**
```
feat(agent): agente normalizador — extração de atributos e variações semânticas via Claude
```

---

## M8 — Backend: Agente coletor

**Branch:** `backend/agente-coletor`
**Objetivo:** Coleta real de preços em fontes privadas via Firecrawl, com bloqueio de marketplaces e registro de evidências.

### Entregas

- [ ] `lib/coleta/firecrawl.ts` — cliente Firecrawl com função `buscarPreco(query: string, dominio?: string)`
- [ ] `lib/coleta/playwright.ts` — fallback de coleta com Playwright para sites sem suporte Firecrawl
- [ ] `lib/utils/dominios-bloqueados.ts` — lista exportável e configurável de marketplaces bloqueados
- [ ] `lib/agents/coletor.ts` — função `coletarFontesPrivadas(variacoes: string[])` que:
  - Para cada variação, executa buscas em múltiplas fontes
  - Filtra resultados de domínios bloqueados
  - Retorna array de `ResultadoBruto` com: url, dominio, preco_raw, titulo, data_hora
- [ ] `app/api/coleta/privada/route.ts` — POST endpoint acionado pelo n8n ou diretamente
- [ ] Extração de preço: regex + parsing de string monetária brasileira (R$)
- [ ] Registro de data e hora no momento exato da coleta (ISO 8601)
- [ ] Persistência dos resultados brutos na tabela `resultados` com situacao = `pendente`
- [ ] Limite configurável de resultados por variação (default: 10 candidatos)
- [ ] Log de cada URL tentada, resultado e motivo de descarte por domínio bloqueado

**Commit final:**
```
feat(agent): agente coletor — Firecrawl, bloqueio de marketplaces e persistência de evidências
```

---

## M9 — Backend: Agente validador e regra da mediana

**Branch:** `backend/agente-validador`
**Objetivo:** Validação determinística dos preços coletados com regra da mediana ±30% e classificação de aderência por IA.

### Entregas

- [ ] `lib/utils/mediana.ts` — implementação completa:
  - `calcularMediana(precos: number[]): number`
  - `calcularFaixaValida(mediana: number): { min: number; max: number }`
  - `classificarPrecos(resultados: ResultadoBruto[]): ResultadoClassificado[]` — aplica a faixa e marca cada resultado como `aceito` ou `descartado`
  - `gerarJustificativaDescarte(preco: number, mediana: number): string` — texto determinístico do motivo
- [ ] `lib/agents/prompts/validador.txt` — prompt de sistema para classificação de aderência
- [ ] `lib/agents/validador.ts` — função `validarAderencia(resultado: ResultadoBruto, descricaoOriginal: string)` que retorna score e observação de aderência via IA
- [ ] `app/api/validacao/route.ts` — POST endpoint que recebe resultados brutos e retorna classificados
- [ ] Atualização da tabela `resultados`: `situacao`, `motivo_descarte`, `observacao_aderencia`
- [ ] A mediana é calculada **antes** da IA — IA só classifica aderência descritiva, não o preço
- [ ] Substituir mock do `PainelConsolidacao` pelos dados reais vindos do endpoint
- [ ] Testes unitários para `lib/utils/mediana.ts` (Jest): casos com outliers, lista pequena, valores iguais

**Commit final:**
```
feat(agent): validador determinístico — mediana ±30%, aderência por IA e persistência de descartes
```

---

## M10 — Backend: Integração Google

**Branch:** `backend/google-integration`
**Objetivo:** Preenchimento automático de Google Sheets e geração de relatório estruturado em Google Docs.

### Entregas

- [ ] `lib/google/auth.ts` — autenticação via Service Account (JSON da variável de ambiente)
- [ ] `lib/google/sheets.ts` — funções:
  - `criarPlanilha(titulo: string): Promise<string>` — retorna spreadsheetId
  - `preencherResultados(spreadsheetId, resultados)` — preenche aba "Resultados"
  - `aplicarFormulasConsolidacao(spreadsheetId)` — insere MEDIAN, AVERAGE, MIN nas células corretas
  - `destacarOutliers(spreadsheetId)` — conditional formatting nos descartados
- [ ] `lib/google/docs.ts` — funções:
  - `criarRelatorio(titulo: string): Promise<string>` — retorna documentId
  - `preencherTemplate(documentId, dados: DadosRelatorio)` — substitui placeholders no template fixo
  - Template com seções: objeto pesquisado, metodologia, tabela comparativa, links com data/hora, fundamentação legal (Art. 23 Lei 14.133/2021)
- [ ] `lib/google/drive.ts` — `exportarPdf(documentId): Promise<string>` — retorna URL do PDF
- [ ] `app/api/documentos/sheets/route.ts` e `app/api/documentos/docs/route.ts`
- [ ] Persistência das URLs geradas na tabela `relatorios`
- [ ] Substituir botões de exportação mockados pelas URLs reais
- [ ] Variáveis `GOOGLE_*` validadas com mensagem clara de erro

**Commit final:**
```
feat(google): integração Sheets e Docs — planilha automática e relatório estruturado por template
```

---

## M11 — Backend: Orquestração n8n

**Branch:** `backend/orquestracao-n8n`
**Objetivo:** Workflow n8n conectando todo o fluxo do MVP — do webhook de entrada ao relatório final.

### Entregas

- [ ] Workflow `n8n/fluxo-pesquisa-mvp.json` exportado e versionado com as etapas:
  1. Webhook de entrada: recebe `{ pesquisa_id, descricao, variacoes }`
  2. Chama `POST /api/coleta/privada`
  3. Chama `POST /api/validacao`
  4. Chama `POST /api/documentos/sheets`
  5. Chama `POST /api/documentos/docs`
  6. Webhook de saída: notifica frontend sobre conclusão
- [ ] `app/api/pesquisa/iniciar/route.ts` — dispara o workflow n8n via webhook
- [ ] `app/api/pesquisa/[id]/status/route.ts` — polling de status para o frontend atualizar `StatusColeta`
- [ ] Autenticação do webhook n8n via `N8N_WEBHOOK_SECRET` no header
- [ ] Tratamento de falha em qualquer etapa: status da pesquisa atualizado para `erro` com mensagem
- [ ] `StatusColeta.tsx` atualizado para consumir o endpoint de status real (polling a cada 3s)
- [ ] Instruções em `n8n/README.md` de como importar e configurar o workflow

**Commit final:**
```
feat(n8n): workflow de orquestração MVP — coleta, validação e documentação via webhooks
```

---

## M12 — Integração: Fontes públicas (Fase 2)

**Branch:** `integracao/pncp-compras-gov`
**Objetivo:** Coleta de referências contratuais públicas via PNCP e Compras.gov.

### Entregas

- [ ] `lib/coleta/pncp.ts` — cliente da API REST do PNCP:
  - Busca por descrição de item em contratos e atas de registro de preços
  - Filtro por período (últimos 12 meses por padrão)
  - Retorna `ResultadoPublico[]` com: órgão, objeto, valor, data, número do processo, URL
- [ ] `lib/coleta/compras-gov.ts` — cliente de consulta ao Compras.gov
- [ ] `lib/agents/coletor.ts` atualizado com função `coletarFontesPublicas(variacoes: string[])`
- [ ] Tabela `resultados` — campo `tipo_fonte = 'publica'` populado corretamente
- [ ] Workflow n8n atualizado: etapa de coleta pública em paralelo com privada
- [ ] `TabelaResultados.tsx` com filtro por tipo de fonte habilitado
- [ ] Relatório no Google Docs atualizado: seção de "Referências Públicas" com contratos/atas encontrados
- [ ] Tratamento de indisponibilidade das APIs públicas (fallback gracioso, não bloqueia o fluxo)

**Commit final:**
```
feat(integracao): coleta de fontes públicas — PNCP e Compras.gov com referências contratuais
```

---

## M13 — Inteligência: RAG e memória histórica (Fase 3)

**Branch:** `integracao/rag-qdrant`
**Objetivo:** Vetorização do histórico de pesquisas para reuso semântico e redução de buscas redundantes.

### Entregas

- [ ] `lib/qdrant/index.ts` — cliente Qdrant configurado
- [ ] `lib/qdrant/embeddings.ts` — geração de embeddings com `text-embedding-3-small` (OpenAI) ou equivalente
- [ ] `lib/qdrant/colecoes.ts` — coleção `pesquisas_historico` com vetores das descrições normalizadas
- [ ] Após cada pesquisa concluída: vetorizar e indexar item + resultados aceitos no Qdrant
- [ ] `lib/agents/normalizador.ts` atualizado: antes de chamar Claude, consulta Qdrant por similaridade
  - Se encontrar pesquisa similar (score > 0,85): sugere reaproveitar resultados anteriores
- [ ] `components/pesquisa/SugestaoHistorico.tsx` — banner com "Encontramos uma pesquisa similar de [data]. Reaproveitar?"
- [ ] `app/api/pesquisa/similar/route.ts` — endpoint de consulta de similaridade
- [ ] Sugestão de CATMAT/CATSER no agente normalizador quando similaridade alta com item catalogado
- [ ] `QDRANT_URL` e `QDRANT_API_KEY` validados no startup

**Commit final:**
```
feat(rag): vetorização com Qdrant — memória histórica, reuso semântico e sugestão de CATMAT
```

---

## M14 — Feature: Painel gerencial (Fase 4)

**Branch:** `feature/painel-gerencial`
**Objetivo:** Dashboard com métricas operacionais, fluxo de revisão pelo perfil revisor e notificações por e-mail.

### Entregas

- [ ] `app/(dashboard)/painel/page.tsx` — visível apenas para `revisor`
- [ ] `components/painel/MetricasCards.tsx` — cards com:
  - Total de pesquisas no mês
  - Percentual com 3 preços válidos
  - Tempo médio de pesquisa
  - Taxa de reaproveitamento de histórico
- [ ] `components/painel/FilaPendentes.tsx` — lista de pesquisas aguardando revisão do revisor
  - Ações: "Aprovar", "Devolver para ajuste", "Rejeitar"
- [ ] `app/api/revisao/[id]/route.ts` — PATCH endpoint para aprovação/rejeição pelo revisor
- [ ] Notificação por e-mail via Resend:
  - Para o pesquisador: quando revisor aprova ou devolve
  - Para o revisor: quando nova pesquisa aguarda revisão
- [ ] `lib/email/templates/` — templates HTML dos e-mails
- [ ] `RESEND_API_KEY` validada e integrada
- [ ] Middleware atualizado: `/painel` acessível apenas por `revisor`

**Commit final:**
```
feat(painel): dashboard gerencial, fluxo de revisão por perfil e notificações via Resend
```

---

## M15 — Deploy em produção

**Branch:** `deploy/producao`
**Objetivo:** Aplicação publicada, variáveis de ambiente configuradas, CI básico e checklist de go-live.

### Entregas

- [ ] Deploy no Vercel (recomendado) ou servidor equivalente
- [ ] Todas as variáveis de ambiente configuradas no painel do provedor (não no repositório)
- [ ] Banco PostgreSQL em produção provisionado (Supabase, Neon ou Railway)
- [ ] Qdrant em produção (Qdrant Cloud ou self-hosted)
- [ ] n8n em produção (n8n Cloud ou self-hosted via Docker)
- [ ] Domínio configurado com HTTPS
- [ ] `NEXTAUTH_URL` atualizado para o domínio de produção
- [ ] GitHub Actions: workflow de CI com `npm run build` e `npm run lint` em cada PR
- [ ] Health check: `app/api/health/route.ts` — retorna status de banco, IA e Qdrant
- [ ] Smoke test manual do fluxo completo em produção: login → pesquisa → revisão → planilha → relatório
- [ ] `docs/DEPLOY.md` com instruções de reprodução do ambiente

**Commit final:**
```
chore(deploy): configuração de produção, CI e smoke test do fluxo completo
```

---

## Regras de execução

1. **Nunca pular milestone.** Cada entrega deve estar funcional antes de iniciar a próxima branch.
2. **Interface antes do backend.** M1–M4 constroem a UI com mocks; M5–M11 substituem os mocks pela lógica real.
3. **MVP (M0–M11) antes da Fase 2.** Não iniciar M12 sem o MVP validado em uso real.
4. **Commit final padronizado** exatamente como descrito — serve como marcador de conclusão do milestone.
5. **Mediana nunca pela IA.** `lib/utils/mediana.ts` é lógica determinística, nunca delegada ao modelo.
6. **Sem abstrações antecipadas.** Implementar o mínimo necessário para o milestone atual; refatorar só se necessário para o próximo.
