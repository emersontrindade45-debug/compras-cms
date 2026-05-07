# PRD — Plataforma de Pesquisa de Preços e Referências Contratuais para a Divisão de Compras da Câmara Municipal de Santos

## 1. Visão do produto
Este produto é uma plataforma web funcional para acelerar a pesquisa de preços de bens e serviços no contexto de contratações públicas, com foco na Divisão de Compras da Câmara Municipal de Santos. A solução deve combinar pesquisa em fontes privadas confiáveis e em fontes públicas de contratações anteriores, gerar evidências auditáveis, preencher automaticamente planilhas operacionais e produzir relatórios padronizados aderentes à Lei nº 14.133/2021 e às boas práticas de pesquisa de preços [1][2][3].

A proposta não é construir um sistema sofisticado ou acadêmico, mas uma ferramenta prática, rápida e usável no dia a dia do servidor público. O sistema deve reduzir o tempo gasto com buscas manuais, aumentar a consistência metodológica e deixar a trilha documental pronta para conferência, revisão e instrução processual [4][5].

## 2. Problema
Hoje, a pesquisa de preços é lenta, repetitiva e operacionalmente desgastante. Para cada item, o servidor precisa procurar em websites, validar se a fonte é adequada, consultar contratações públicas semelhantes, organizar links, capturar evidências e depois consolidar tudo em planilhas e relatórios [2][4].

Esse trabalho manual aumenta o risco de inconsistências, perda de evidências, baixa padronização entre pesquisadores e dificuldade para justificar a metodologia adotada. A Lei nº 14.133/2021 exige compatibilidade com os valores praticados pelo mercado e considera fontes públicas e privadas específicas, o que torna essencial uma solução que organize essas consultas com método e rastreabilidade [1][4].

## 3. Objetivo
Permitir que o usuário informe um item e receba uma pesquisa estruturada com preços e referências contratuais similares, consolidada em planilha e relatório, com links, data e hora da coleta, justificativa metodológica e evidências visuais para conferência. O sistema deve operar com lógica de apoio à decisão, e não de decisão automática final, preservando a revisão humana em todas as etapas [3][5].

## 4. Base normativa
O Art. 23 da Lei nº 14.133/2021 estabelece que o valor estimado da contratação deve ser compatível com os valores praticados pelo mercado e admite como fontes bancos de dados públicos, contratações similares da Administração, sítios eletrônicos especializados ou de domínio amplo com data e hora de acesso e pesquisa direta com fornecedores, conforme o caso [1][4].

A IN SEGES/ME nº 65/2021 disciplina o procedimento de pesquisa de preços no âmbito federal e admite métodos como média, mediana ou menor valor, além de destacar o uso combinado de parâmetros e o aproveitamento de sistemas oficiais de governo, como os módulos de pesquisa de preços e bases correlatas [3][5]. O PNCP reúne funcionalidades de consulta a editais, contratos, atas de registro de preços e outros artefatos relevantes para compor referências públicas de contratação [6][7].

## 5. Escopo do produto
A plataforma deverá pesquisar automaticamente em duas grandes frentes:

- **Fontes públicas**, como PNCP, Compras.gov, atas de registro de preços, contratos anteriores e outras referências oficiais disponíveis para consulta [6][8][9].
- **Fontes privadas confiáveis**, como fabricantes, distribuidores, lojas especializadas e e-commerces com domínio próprio e identificação clara do fornecedor, excluindo marketplaces e sites não aderentes à política do órgão [2][4].

Além da coleta, o sistema deverá normalizar semanticamente o item pesquisado, preencher uma planilha operacional, gerar relatório documental e permitir a abertura do link final para conferência visual e captura manual de print pelo servidor.

## 6. Usuário principal
Servidor público da Divisão de Compras que passa grande parte do dia realizando pesquisas exaustivas e pouco produtivas para instrução de processos de contratação. Esse usuário precisa de agilidade, padrão, rastreabilidade e facilidade de conferência documental.

## 7. Proposta de solução
A solução ideal é uma plataforma com orquestração por workflow, agentes de IA especializados e conectores com fontes públicas e privadas. O usuário informa um item; o sistema interpreta o descritivo, gera variações inteligentes, pesquisa em bases públicas e websites privados, filtra resultados inadequados, consolida valores válidos, preenche Google Sheets e produz relatório final em Google Docs ou PDF.

A arquitetura deve privilegiar simplicidade operacional com tecnologia moderna de 2026, usando componentes estáveis e conhecidos. O foco não é sofisticação visual, mas robustez funcional, manutenção simples e implantação realista dentro da rotina administrativa.

## 8. Princípios do produto
- Simplicidade operacional.
- Rastreabilidade total da pesquisa.
- Revisão humana obrigatória antes da consolidação final.
- Reaproveitamento de histórico.
- Separação entre coleta, validação, cálculo e documentação.
- Aderência metodológica à Lei nº 14.133/2021 e às práticas de pesquisa de preços [1][3].

## 9. Requisitos funcionais principais

### 9.1 Login e autenticação
- O sistema deve possuir autenticação por usuário.
- O acesso deve distinguir, no mínimo, perfis de pesquisador e revisor.
- O histórico das pesquisas deve ficar vinculado ao usuário autenticado.

### 9.2 Cadastro e pesquisa de item
- O usuário deve inserir a descrição do item em linguagem livre.
- O sistema deve extrair atributos como marca, modelo, capacidade, unidade, dimensão, voltagem e termos equivalentes.
- O sistema deve sugerir variações semânticas da busca, inclusive descrições similares e classificações correlatas, como CATMAT/CATSER, quando aplicável.

### 9.3 Pesquisa em fontes públicas
- O sistema deve consultar referências públicas de contratações similares realizadas pela Administração, observando o período aplicável e a aderência do objeto [4].
- O sistema deve integrar, ao menos em fase evolutiva, PNCP, Compras.gov e outras bases oficiais úteis à formação de referência pública [6][5].
- O sistema deve identificar atas, contratos, editais ou registros correlatos ao item pesquisado [7][9].

### 9.4 Pesquisa em websites privados
- O sistema deve pesquisar websites de domínio próprio, lojas especializadas, fabricantes e distribuidores.
- O sistema deve excluir resultados de Mercado Livre, Shopee, Amazon, Magazine Luiza, Casas Bahia e demais marketplaces ou agregadores definidos pela política do órgão.
- O sistema deve permitir edição da lista de domínios bloqueados.

### 9.5 Normalização semântica
- O sistema deve entender que descrições diferentes podem representar o mesmo objeto licitável.
- O sistema deve agrupar descrições semanticamente equivalentes para melhorar a abrangência da pesquisa.
- O sistema deve diferenciar equivalência aceitável de incompatibilidade material.

### 9.6 Validação e limpeza dos resultados
- O sistema deve remover resultados incompatíveis com o descritivo.
- O sistema deve sinalizar preços possivelmente inexequíveis ou muito discrepantes.
- O sistema deve registrar o motivo do descarte de cada resultado.
- O sistema deve permitir revisão manual do aceite ou rejeição.

### 9.7 Regra de consolidação dos preços
- O sistema deve buscar **3 preços válidos de sites diferentes**, sempre que houver oferta suficiente.
- A **mediana** será a referência central para validação dos preços coletados.
- O sistema deve considerar como válidos apenas os preços dentro da faixa de **30% para cima ou para baixo em relação à mediana**.
- Preços fora dessa faixa devem ser descartados como discrepantes e não devem compor a cesta final.
- O sistema deve registrar os preços descartados e o motivo do descarte.

### 9.8 Evidências obrigatórias
Para cada resultado aceito, o sistema deve registrar:
- Nome do item.
- Nome da loja ou órgão de origem.
- Preço.
- Link direto do produto ou referência pública.
- Data e hora da coleta.
- Tipo de fonte, pública ou privada.
- Observação sobre aderência ao descritivo.
- Situação do resultado: aceito, descartado, divergente ou pendente de revisão.

### 9.9 Abertura do link para conferência visual
- Após a consolidação, o sistema deve permitir abrir cada link aceito diretamente no navegador.
- O link deve apontar para a página específica do item, não apenas para a home da loja ou portal.
- A página deve permanecer acessível para conferência visual e captura manual de print pelo servidor.
- Esse comportamento deve existir para permitir que outro agente público confira posteriormente se o print anexado corresponde ao conteúdo do link informado.

### 9.10 Preenchimento automático de planilha
- O sistema deve preencher automaticamente uma planilha operacional no Google Sheets.
- A planilha deve registrar item, fonte, tipo de fonte, valor, data, link, situação, observações e histórico.
- A planilha deve calcular automaticamente média, mediana, menor preço válido e outros indicadores definidos pelo órgão.
- A planilha deve destacar outliers e itens descartados.

### 9.11 Geração de relatório
- O sistema deve gerar relatório padronizado em Google Docs.
- O relatório deve conter objeto pesquisado, metodologia, tabela comparativa, links, horários de coleta, justificativa e fundamentação legal básica [1][3].
- O relatório deve poder ser exportado em PDF.
- O texto jurídico e metodológico deve ser estruturado por template, com a IA preenchendo apenas trechos variáveis e não o documento inteiro.

### 9.12 Relatórios e exportação
- Exportação para Google Docs.
- Exportação para PDF.
- Exportação para planilha.
- Exportação de evidências consolidadas por item.

### 9.13 Landing page
- O produto deve ter uma landing page institucional simples.
- A landing page deve explicar o propósito da ferramenta, seus ganhos operacionais e o público-alvo.
- A landing page não é prioridade do MVP.

### 9.14 Integrações (API)
- Integração com Google Sheets.
- Integração com Google Docs.
- Integração com Google Drive para armazenamento documental.
- Integração com serviços de IA.
- Integração com fontes públicas consultáveis.
- Integração futura com e-mail via Resend para envio de relatórios e notificações.

## 10. Arquitetura funcional proposta
A arquitetura deve seguir um modelo de orquestração com módulos especializados:

### 10.1 Router Agent
Responsável por entender se a pesquisa envolve material, serviço, obra, contratação direta, SRP ou outro contexto de compra, definindo o fluxo de coleta mais adequado.

### 10.2 Agente de normalização
Responsável por interpretar semanticamente o item, gerar palavras-chave inteligentes, descrições equivalentes, marcas correlatas e associações úteis para busca.

### 10.3 Agente coletor
Responsável por consultar PNCP, Compras.gov, bases públicas, websites privados e outras fontes configuradas.

### 10.4 Agente validador
Responsável por remover descrições incompatíveis, detectar discrepâncias e classificar aderência do item.

### 10.5 Agente documental
Responsável por preencher planilha, montar o relatório final, inserir metodologia, estruturar justificativas e organizar links e horários de coleta.

## 11. Stack tecnológica proposta
A stack deve ser moderna, funcional e compatível com implantação gradual em 2026:

- **Frontend:** Next.js + React + Tailwind CSS.
- **Orquestração:** n8n.
- **IA:** Claude e/ou GPT-4.1, com eventual apoio de Gemini para tarefas específicas.
- **Navegação e coleta web:** Browser Use, Firecrawl e Playwright.
- **Banco vetorial / RAG:** Qdrant.
- **Banco transacional e histórico:** PostgreSQL.
- **Documentos e planilhas:** Google Docs, Google Sheets e PDF.
- **E-mails e notificações:** Resend.
- **Automação complementar:** n8n + APIs externas.

## 12. Estratégia de dados
A plataforma deve trabalhar com três camadas de dados:

- **Banco operacional:** estado atual das pesquisas em andamento.
- **Banco histórico:** itens pesquisados, resultados aceitos, descartes, vínculos com processos e evolução de preços.
- **Camada vetorial/RAG:** descrições normalizadas, equivalências semânticas, histórico de objetos e apoio à recuperação inteligente.

## 13. Estratégia de IA
A IA deve ser usada principalmente para:
- interpretação do descritivo;
- normalização semântica;
- classificação de compatibilidade;
- apoio à justificativa textual;
- preenchimento de trechos variáveis do relatório.

A IA **não** deve ser responsável sozinha por cálculo, estrutura da planilha, método estatístico ou redação integral do documento final. Estrutura, templates, regras e cálculos devem estar controlados por workflow e regras determinísticas.

## 14. Requisitos não funcionais
- Interface simples e objetiva.
- Tempo de resposta compatível com uso operacional.
- Trilhas de auditoria completas.
- Facilidade de manutenção.
- Possibilidade de implantação incremental.
- Segurança básica por autenticação e segregação de perfis.
- Transparência das decisões automatizadas.

## 15. Fluxo operacional do usuário
1. Usuário faz login.
2. Informa o item a ser pesquisado.
3. O sistema gera variações semânticas e atributos do item.
4. O orquestrador aciona pesquisa em fontes públicas e privadas.
5. O agente validador remove lixo e itens incompatíveis.
6. O sistema consolida preços e aplica a regra da mediana com tolerância de 30%.
7. O usuário revisa os 3 preços válidos e as referências públicas encontradas.
8. O usuário abre os links aceitos para conferência visual e realiza os prints manualmente.
9. O sistema preenche a planilha do Google Sheets.
10. O sistema gera o relatório no Google Docs.
11. O relatório é exportado em PDF, se necessário.

## 16. Roadmap por fases

### Fase 1 — MVP funcional
- Login básico.
- Cadastro e pesquisa de item.
- Busca em websites privados sem marketplaces.
- Preenchimento automático de Google Sheets.
- Consolidação de 3 preços válidos.
- Abertura dos links para print manual.
- Geração inicial de relatório no Google Docs.

### Fase 2 — Fontes públicas e validação ampliada
- Integração com PNCP e Compras.gov.
- Captura de atas, contratos e referências públicas.
- Motor de validação de aderência.
- Histórico persistente em PostgreSQL.
- Relatório com metodologia mais completa.

### Fase 3 — Inteligência semântica e memória histórica
- Vetorização e RAG em Qdrant.
- Sugestão de CATMAT/CATSER.
- Reuso de pesquisas anteriores.
- Alertas de discrepância histórica.
- Evolução de preço por item.

### Fase 4 — Governança e escala
- Painel gerencial.
- Métricas por usuário e setor.
- Revisão por segundo perfil.
- Integrações avançadas e notificações.
- Landing page institucional.

## 17. Critérios de aceite do MVP
- O usuário consegue pesquisar um item e obter resultados privados sem marketplaces bloqueados.
- O sistema retorna, sempre que possível, 3 preços válidos de sites diferentes.
- O sistema aplica a validação com base na mediana e descarta preços fora da faixa de 30%.
- O usuário consegue abrir o link de cada resultado aceito e tirar o print manualmente.
- A planilha do Google Sheets é preenchida automaticamente.
- O Google Docs é gerado com a estrutura mínima do relatório.
- O sistema registra data, hora, link e situação de cada resultado.

## 18. Métricas de sucesso
- Redução do tempo médio de pesquisa por item.
- Percentual de pesquisas concluídas com 3 preços válidos.
- Percentual de resultados descartados automaticamente com justificativa correta.
- Tempo médio para geração de relatório final.
- Taxa de reaproveitamento de histórico em novas pesquisas.

## 19. Riscos
- Mudanças de layout em websites e portais públicos.
- Instabilidade em fontes oficiais de consulta [5].
- Ambiguidade excessiva em descrições fornecidas pelo usuário.
- Excesso de dependência de scraping em fontes não padronizadas.
- Necessidade de calibração contínua das regras de similaridade.

## 20. Design e experiência
A linguagem visual deve seguir referência **HubSpot minimalista**, com foco em clareza, poucos elementos, boa leitura e baixa curva de aprendizado. O produto deve transmitir sensação de ferramenta de trabalho séria e limpa, e não de software experimental.

## 21. Processo de desenvolvimento
O build deve ser dividido em marcos lógicos, cada um com entrega utilizável. O time deve priorizar primeiro o núcleo funcional, depois as integrações e por fim as camadas de inteligência e refinamento. Cada marco deve ser testado antes da evolução para o próximo.

## 22. Diretriz final
A ferramenta deve ser pensada para implantação real na Divisão de Compras da Câmara Municipal de Santos. Isso significa que o produto precisa funcionar bem com baixa fricção, ter rastreabilidade suficiente para revisão, ser compreensível para servidores e entregar ganho operacional concreto, sem depender de fluxos excessivamente complexos ou frágeis.
