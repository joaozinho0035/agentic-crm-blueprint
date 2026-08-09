# Agentic CRM Blueprint

> Compêndio técnico sobre **arquitetura, métricas, governança e engenharia de agentes de IA integrados a CRM e atendimento conversacional** — resultado de ~1 ano de estudo, leitura de fontes primárias, benchmarks de mercado e prática de implementação.

Todo o conteúdo está em **[`archirtect-completed-full.md`](./archirtect-completed-full.md)** (~23.000 palavras). Este README é o **índice estruturado e a síntese executiva** — nada foi removido do documento original.

---

## Índice

- [O que é este repositório](#o-que-é-este-repositório)
- [Anatomia do documento](#anatomia-do-documento)
- [Os 12 princípios não-negociáveis](#os-12-princípios-não-negociáveis)
- [Arquitetura de referência](#arquitetura-de-referência)
- [Buffer de coesão (message debouncing)](#buffer-de-coesão-message-debouncing)
- [Handoff IA ↔ humano](#handoff-ia--humano)
- [Governança, guardrails e autonomia](#governança-guardrails-e-autonomia)
- [Métricas e benchmarks](#métricas-e-benchmarks)
- [Modelo de dados do CRM](#modelo-de-dados-do-crm)
- [SDR, follow-up e cadências](#sdr-follow-up-e-cadências)
- [Compliance (LGPD / WhatsApp / CAN-SPAM)](#compliance-lgpd--whatsapp--can-spam)
- [Roadmap de MVP (12 semanas)](#roadmap-de-mvp-12-semanas)
- [Stack e ecossistema citados](#stack-e-ecossistema-citados)
- [Caveats sobre as fontes](#caveats-sobre-as-fontes)
- [Como usar](#como-usar)

---

## O que é este repositório

Um **corpo de conhecimento consolidado**, não uma biblioteca de código. Ele responde, com evidência e números, às perguntas que aparecem quando você sai do protótipo e tenta colocar um agente de IA em produção conversando com clientes reais e escrevendo num banco de dados corporativo:

- Que arquitetura sobrevive à produção — agente autônomo ou grafo de estados?
- Como fazer o agente parecer humano sem virar um robô que responde a cada "Oi"?
- Quando e como passar a conversa para um humano — e como não destruir o CSAT nesse handoff?
- Quais guardrails impedem que o agente gaste milhões de tokens ou corrompa o CRM?
- Que métricas realmente importam, e quais números de vendor são marketing?
- O que a LGPD exige de um agente que faz outbound no WhatsApp?

O tema central é **CRM + atendimento + SDR conversacional**, com foco em WhatsApp/chat e stack majoritariamente open-source e self-hosted.

---

## Anatomia do documento

O arquivo é a fusão de **três camadas de pesquisa independentes**, propositalmente mantidas lado a lado porque se validam (e às vezes se contradizem) mutuamente:

| # | Bloco | Natureza | Conteúdo |
|---|-------|----------|----------|
| **I** | Arquitetura, Métricas e Engenharia (seções 1–8) | Relatório acadêmico/estruturado, com 17 referências citadas | Ecossistema, engenharia de contexto e memória, arquitetura schema-first, 4 camadas de governança, espectro de autonomia, buffer de coesão com formalização matemática, máquina de estados do handoff, especificação do painel de CRM, métricas com fórmulas, evals/shadow mode |
| **II** | Relatório Técnico com benchmarks | Pesquisa com fontes primárias, números auditados e ressalvas metodológicas | Caso Klarna (os dois capítulos), deflection/containment reais vs. vendor claims, CSAT e custo por resolução, MIT/InsideSales lead response, cadências de SDR, funding/ARR do mercado, por que os projetos falham, modelo de dados SQL, prompts de sistema, tool definitions JSON, roadmap priorizado |
| **III** | Práticas de campo (WhatsApp/CRM 2.0) | Conhecimento tácito de implementadores — erros reais em produção | Poluição de memória e a regra do agente duplo, MCP como "braços e mãos", max tool calls, message splitting, doutrinas em Markdown, self-hosted/BYOD, regra 90/10, follow-up por silêncio e por demanda, CRM 2.0 (lead scoring justificado, alertas de lead esfriando) |

> A repetição entre os blocos **não é ruído** — é convergência. Quando um relatório com fontes primárias e um implementador de campo chegam ao mesmo buffer de 6–30s independentemente, isso é sinal.

---

## Os 12 princípios não-negociáveis

1. **Grafo de estados > agente autônomo.** A IA cuida dos nós não-determinísticos (NLU, extração de entidades, geração); regra de negócio e transação ficam em máquina de estados finita.
2. **Um agente ≠ todas as funções.** Sobrecarregar um agente causa **poluição de memória**: ele perde a identidade e vaza ID de banco, JSON bruto e regras de prompt no chat do cliente. Separe **Agente Conversacional (SDR)** de **Agente Assistente de CRM** (background, não fala com o lead).
3. **Schema-first.** Toda tool exposta ao LLM tem JSON Schema estrito de entrada e saída, classificada como leitura idempotente ou escrita mutacional.
4. **Idempotência obrigatória em escrita.** `idempotency_key` derivada de message_id + transaction_id — retry de rede não pode cobrar duas vezes.
5. **Propose-then-commit.** Gate *antes* do efeito colateral. "Gate depois do efeito colateral não é aprovação, é documentação de incidente."
6. **Fail closed.** Se a classificação de risco, a validação de aprovação, o lookup de política ou o log de auditoria falharem — **não age**.
7. **Buffer de coesão sempre.** Sem debounce, cada fragmento dispara uma inferência: respostas atropeladas, custo multiplicado e race condition no CRM.
8. **O cliente sempre pode chegar a um humano.** É a lição literal do walk-back da Klarna.
9. **Handoff carrega contexto.** Forçar o cliente a re-explicar destrói o CSAT mesmo quando a resposta da IA estava certa.
10. **Trava contra loop (max tool calls 8–12).** Sem teto, uma falha de busca vira consumo de milhões de tokens numa única mensagem.
11. **Prompt nunca guarda dado mutável.** Preço, estoque e agenda vêm do banco via tool — divergência prompt↔banco gera conflito com o cliente.
12. **Auditoria imutável com before-image.** Todo write do agente registra estado anterior, posterior e chave de idempotência, viabilizando transação compensatória.

---

## Arquitetura de referência

```
[Widget Web / WhatsApp] --ws/webhook--> [Ingest API] --> [Buffer/Debounce (Redis)]
      --> [Orchestrator (LangGraph)] --state--> {classifica intent + confiança}
            |-> [RAG node]        -> [Resposta ancorada + citação de fonte]
            |-> [Tool node]       -> [CRM write idempotente + aprovação]
            |-> [Escalation node] -> muda status p/ "open" -> [Inbox humano]
      todos os eventos -> [Event log / Audit] + [Métricas / Observability]
```

**As 4 camadas de governança**, em sequência:

| Camada | Responsabilidade |
|---|---|
| **Ingress** | Redação de PII/DLP, moderação, bloqueio de prompt injection |
| **Planejamento** | Valida escopo da intenção, consulta o DAG de transições válidas, checa permissões |
| **Execução de tools** | Valida JSON Schema, separa read de write, exige HITL onde a política manda, aplica idempotency key |
| **Egress** | Formatação estruturada, checagem de groundedness/alucinação, log de auditoria imutável |

**Espectro de autonomia** (não é binário):

| Nível | Comportamento |
|---|---|
| 1 — Observação | Sugere rascunho, visível só para o operador |
| 2 — Recomendação | Decide e abre card de aprovação de 1 clique |
| 3 — Execução auditada | Age em baixo risco e registra log imutável |
| 4 — Autonomia total | Só leitura, FAQ e triagem inicial |

---

## Buffer de coesão (message debouncing)

O usuário manda `"Oi"` · `"tudo bem?"` · `"preciso de ajuda com meu pedido"` em rajada. Sem buffer: três inferências, três respostas desconexas, três tentativas concorrentes de escrever no CRM.

**Janela de espera adaptativa:**

```
t_espera = min( t_ocioso + Δt_debounce , T_max − t_inicio )
```

**Parâmetros observados na prática** (calibre com seus dados — vêm de templates de comunidade e blogs de UX, não de estudo controlado):

| Parâmetro | Faixa | Observação |
|---|---|---|
| `Δt_debounce` | 4–8 s (relatório) · 6–7 s (n8n) · 10–30 s (campo WhatsApp) | Reset a cada nova mensagem |
| `T_max` | ~20 s | Teto absoluto — força o flush |
| Typing delay | 20–25 ms/char, mín. 500 ms, máx. ~3000 ms | Abaixo de 500ms parece "jaggy" |
| Message split | 2–3 bolhas curtas, 1–2 s entre elas | Estilo WhatsApp/Slack |
| Anti-ban WhatsApp | ~6 s simulando digitação | Evita flag de automação |

**Mecânica:** push em lista Redis por `conversation_id` → token de execução marca a mais recente → se chega mensagem nova, a execução antiga **aborta silenciosamente** → flush concatena preservando ordem cronológica, sob lock distribuído (Redlock) e scripts Lua atômicos. Se uma mensagem chega **durante a geração**, cancela a geração e re-enfileira com o contexto agregado.

Pseudo-código Node/Redis completo: seção 14 do documento.

---

## Handoff IA ↔ humano

```
[pending/bot] --resolve simples-------------------> [resolved]
[pending/bot] --baixa confiança/VIP/ação sensível-> [open/humano]
[open/humano] --humano resolve--------------------> [resolved]
[open/humano] --devolve---------------------------> [pending/bot]
[qualquer]    --cliente some + timeout------------> [snoozed/auto-close]
```

**Gatilhos de disparo:** intenção explícita de falar com humano · sentimento de insatisfação severa · confiança abaixo do limiar (`<0.75` / `<0.6` conforme a fonte) · duas falhas consecutivas de schema · ação de alto risco que exige aprovação por política.

**No instante do handoff:** o middleware **bloqueia** o processamento de novas mensagens pelo motor de IA naquela conversa, e o agente troca de modo **Autônomo → Copiloto** (continua lendo o contexto, mas passa a sugerir rascunhos no painel interno em vez de responder ao cliente).

**Framework de escalonamento por confiança:**

- `>0.90` responde direto · `0.60–0.90` responde com ressalva ou pergunta de clarificação · `<0.60` escala
- Melhor que threshold global único: **dois thresholds + quatro gatilhos** (confiança baixa, ação irreversível/cara, anomalia comportamental, classificação regulatória)
- *"O threshold é um preço, não uma porcentagem"* — regra de rejeição de Chow (1970): custo de erro alto ⇒ threshold sobe (ex.: 0,998 ⇒ sempre escalar)
- Config prática: base `0.6`; `0.8` em intents de risco (refund, billing, cancelamento); repeat-fail cap de 2 turnos; regra VIP (LTV > $X) → humano direto; aprovação de ação (refund > $X) → escala **independente** da confiança

---

## Governança, guardrails e autonomia

- **Human-in-the-loop na "fronteira do dinheiro":** enrichment, log e rascunho podem ser autônomos; qualquer coisa que mova o forecast (`amount`, `close_date`, `stage`, `forecast_category`) exige aprovação explícita.
- **Nunca:** autonomia em ação irreversível de alto impacto · enviar dado sensível sem redação · adivinhar com confiança quando incerto · tratar envio de mensagem como ação "pequena" (é customer-visible — gate por política).
- **Escopos mínimos:** OAuth scopes, RBAC, rate limits, limites de output. Sem permissão global de delete ou update em massa.
- **Self-correction loop:** falha de validação realimenta o modelo com prompt de correção *antes* de responder ao usuário. Métrica: **ARR (Auto-Repair Rate)**.
- **Evals:** Golden Dataset com transcrições reais (happy path + edge cases + prompt injection + áudio ruidoso), **shadow mode** em paralelo à produção, e **circuit breakers** operacionais (>15 mensagens sem resolução ⇒ corta a automação e alerta).

---

## Métricas e benchmarks

### Fórmulas

| Métrica | Fórmula |
|---|---|
| Taxa de contenção | `CR = conversas resolvidas pela IA / total × 100` |
| Taxa de escalonamento | `ER = conversas transferidas / total × 100` |
| Falha de validação de schema | `SVF = tool calls com erro / total de execuções × 100` |
| Taxa de reparo automático | `ARR = retries de schema bem-sucedidos / total de falhas × 100` |
| Custo por atendimento | `CPC = (custo de tokens + infra) / casos resolvidos` |

### Benchmarks de referência

| Métrica | Benchmark | Fonte |
|---|---|---|
| Deflection | 40–60% ano 1; 65–75% maduro | Zendesk/Salesforce |
| Containment | 70–80% best-in-class; 40–55% médio; <35% bot de regra | Decagon |
| **Mediana enterprise tier-1** | **41,2%** (quartil superior 58,7%) | Zendesk CX Trends 2026 |
| CSAT | IA 4,10/5 vs humano 4,30/5 — gap cai para **0,05** com handoff bom | Zendesk CX Trends 2026 |
| Custo por resolução | IA US$ 0,41–2,37 vs humano US$ 2,70–60 | McKinsey / Aissist |
| Lead response | **<5 min = 21× mais qualificação** (vs 30 min) | MIT Sloan / InsideSales, Oldroyd 2007 |
| Latência de resposta | <30 s; primeiro minuto = até **+300%** de conversão | Prática de campo |
| Tempo de qualificação | 3–4 min (~5 mensagens) | Prática de campo |
| Max tool calls | 8–12 por interação; max iterations <10 | Prática de campo |

### O caso Klarna — os dois capítulos

- **Fev/2024:** 2,3M conversas, dois terços do atendimento, equivalente a 700 agentes FTE, resolução de 11 min → <2 min, −25% de reincidência, ~US$ 40M de melhoria de lucro (US$ 60M e 853 agentes-equivalentes no Q3/2025).
- **Mai/2025 — o walk-back:** o CEO à Bloomberg: *"custo aparentemente foi um fator de avaliação predominante demais… o que você acaba tendo é qualidade inferior"* e *"é tão crítico que você seja claro com o cliente de que sempre haverá um humano se ele quiser"*.

**Lição:** IA escala o tier-1; humanos sobem na cadeia de valor. O diferencial arquitetural da Klarna foi o agente ter **contexto autenticado** (compras, status de pagamento) *antes da primeira mensagem* — não era chatbot genérico.

### Por que os projetos falham

- ~50% incompreensão de capacidade · ~47% problemas de integração (milhares de contatos duplicados no CRM na primeira semana) · **62% das falhas de AI SDR vêm de dados ruins** — o *confidently wrong*: o agente acerta o nome e a rodada de captação e oferece um produto que o prospect jamais compraria.
- Regra de ouro relatada: *"Seu AI SDR só amplifica as suas melhores práticas. Se o outbound não funcionava com humanos, a IA não vai salvar."*
- Caso positivo: agente inbound gerou US$ 1M em 90 dias com ~US$ 100K — **mas exige 15–20h/semana de gestão**.

> **Cuidado metodológico (Gartner 2025):** 64% dos líderes de CX não conseguem defender suas métricas de IA para o financeiro. "Resolução" varia de clique em joinha a workflow completo. Defina se contenção conta abandono frustrado, use janela de 24h para confirmar resolução, e meça CSAT de IA **separado** do humano.

---

## Modelo de dados do CRM

Schema PostgreSQL completo na seção 16 do documento: `contacts`, `companies`, `deals`, `deal_contacts` (many-to-many), `conversations`, `messages`, `activities`, `audit_log`.

Decisões de modelagem que importam:

- `tenant_id` **obrigatório** em toda tabela — multi-tenancy desde o dia 1
- Dedupe por `email CITEXT UNIQUE` (contatos) e `domain CITEXT UNIQUE` (empresas)
- `deal ↔ contatos` é **many-to-many** — um deal tem 5 stakeholders da mesma empresa
- `probability` por stage gera **weighted pipeline** (deal de US$ 50k a 40% = US$ 20k no forecast)
- `consent_whatsapp` e `consent_email` **separados** — LGPD trata canais como bases distintas
- `messages.confidence` armazena o score do agente por mensagem, para auditoria
- `audit_log` com `before_image` + `after_image` + `idempotency_key UNIQUE`
- `handled_by` (`bot`/`human`) e `status` (`pending`/`open`/`resolved`/`snoozed`) governam o handoff

**Higiene de dados:** 94% das empresas suspeitam ter dados imprecisos; reps perdem ~550h/ano com CRM ruim. Processo de 6 passos — auditar → padronizar → matching (exato + fuzzy + regra) → survivorship ("last updated wins") → **merge, nunca deletar** → manter via enrichment. Dedupe a cada 1–3 meses.

---

## SDR, follow-up e cadências

| Segmento | Toques | Janela | Mix de canais |
|---|---|---|---|
| Inbound quente | 5–12 | 17–21 dias | telefone-first + email + social |
| Cold outbound | 8–16 | 21–30 dias | 55% telefone / 30% email / 15% social |
| ABM 1:1 | 8–14 | 60–90 dias | multicanal, personalização alta |

- **SLA de lead inbound: <5 min.** Dia 1 agressivo: ligação + email personalizado no mesmo dia.
- Distribuição de replies: o email 1 gera 20–30% das respostas; emails 7+ ainda geram 5–8%.
- Reply rates: cold 1:many 2–5% (mediana 3,4%); ABM 1:1 8–15% (mediana 11%).
- **Regra 90/10:** a IA faz 90% do burocrático (captação, pré-atendimento, qualificação, agendamento); o humano fecha os 10%.
- **Follow-up por silêncio** com intervalos "quebrados" (ex.: 144 minutos) soa menos robótico; **follow-up por demanda** ("me chame na próxima quinta") exige a IA calcular a data e agendar gatilho autônomo.
- **Máximo 3 follow-ups sem resposta**, com progressão exponencial (24h · 72h · 168h). Opt-out suspende tudo imediatamente.
- **Frameworks de qualificação:** BANT (IBM, anos 1950 — inbound/SMB/ciclo curto) · MEDDIC/MEDDPICC (PTC, ~1996 — enterprise com comitê) · CHAMP (~2007, atribuição mais fraca — mid-market consultivo).

---

## Compliance (LGPD / WhatsApp / CAN-SPAM)

- **LGPD:** base legal para marketing é **consentimento** (opt-in explícito, checkbox não pré-marcado). Para B2B cold, "legítimo interesse" (art. 7º, IX) exige **LIA documentado** — email corporativo que identifica pessoa natural **é dado pessoal**. Multa até 2% do faturamento, teto R$ 50M por infração; ANPD com enforcement ativo desde 2024–2025.
- **WhatsApp:** consentimento de email **NÃO** cobre WhatsApp — canais separados. Meta exige opt-in ativo; sem consentimento, spam report e suspensão de linha. Opt-out em toda mensagem, supressão imediata, canal `privacy@` respondendo em 15 dias. **Use a API oficial da Meta** — APIs não oficiais causam queda de conexão e banimento crônico de números.
- **Privacy by design:** mascarar telefone e email na interface do CRM em gravações de tela e demos públicas.
- **CAN-SPAM / deliverability:** identificação do remetente (nome legal, CNPJ), opt-out funcional, assunto de 60–75 chars sem palavras-gatilho, dados verificados (~98% de acurácia de email evita queimar o domínio).

---

## Roadmap de MVP (12 semanas)

**Fase 1 — Fundação (semanas 1–4): CRM-first, não wrapper de LLM**
Modelo de dados sólido (multi-tenant, dedupe, timeline unificada, `audit_log`), inbox unificada com estados, widget web (SSE, pré-chat form, sessão anônima→identificada, `localStorage`).
*Por quê primeiro:* falhas de integração (47%) e dados sujos (62%) matam projetos. Base limpa antes de IA.

**Fase 2 — Agente RAG + handoff (semanas 5–8)**
Single-agent + tools, RAG ancorado com citação, confiança calibrada, guardrails pré/pós-LLM, handoff no mesmo painel com resumo + Copilot. Buffer de coesão + typing proporcional + split de bolhas.
*Meta:* resolução ~65% no ano 1; CSAT de IA dentro de 0,2 do humano; **zero re-explicações** no escalonamento.

**Fase 3 — SDR/follow-up + writes seguros (semanas 9–12)**
Cadências, qualificação BANT/CHAMP, lead scoring, SLA <5 min, opt-in/opt-out LGPD, deliverability. Writes com propose-then-commit, idempotência, dry-run e rollback por before-image. Migrar a orquestração para LangGraph quando a complexidade crescer.
*Sinal de parada:* reply rate <2% (1:many) ou duplicatas no CRM ⇒ **pare e corrija dados/targeting antes de escalar volume**.

**Thresholds que mudam decisões:** confiança <0,6 escala · intent de risco exige 0,8 · custo de erro alto ⇒ ~0,998/sempre escalar · falso positivo de outreach >20% ⇒ subir 5 p.p. · CSAT de IA caindo >0,2 vs humano ⇒ reduzir escopo autônomo.

---

## Stack e ecossistema citados

| Camada | Opções |
|---|---|
| **Inbox omnichannel / CRM base** | Chatwoot (~33k ⭐, AgentBot + Captain + Copilot), Papercups, Erxes, Tiledesk, FreeScout, Zammad · comerciais: Intercom/Fin, Zendesk, Front, Crisp |
| **Orquestração visual** | Dify, n8n, Sim |
| **Framework code-first** | **LangGraph** (state, `PostgresSaver` checkpoints, HITL, spans OpenTelemetry) · CrewAI (protótipo rápido, ~3× tokens em fluxos simples) · Rasa · AutoGen |
| **CRM open-source** | Twenty (MCP nativo, API GraphQL/REST em runtime), EspoCRM |
| **Infra** | Supabase/PostgreSQL, Redis (buffer + locks), VPS self-hosted (BYOD) |
| **Protocolo de tools** | MCP (Model Context Protocol) |
| **Canal** | WhatsApp Cloud API oficial (Meta) |

Padrão racional relatado pela comunidade: **prototipar em CrewAI, migrar o caminho crítico para LangGraph** — crews podem virar componentes chamáveis dentro do grafo.

**Mercado (mai/2026):** Sierra AI >US$ 150M ARR, US$ 15,8B pós-money · Decagon US$ 4,5B (Série D, jan/2026) · Salesforce assinou compra da Fin/Intercom por ~US$ 3,6B (não fechada) · Agentforce a US$ 1,2B ARR. Mercado global de agentes: US$ 7,84B (2025) → US$ 52,62B (2030), CAGR 46,3%.

---

## Caveats sobre as fontes

Reproduzidos do documento, porque são o que separa este material de um post de LinkedIn:

- **Números de vendor são otimistas.** Decagon ">80%", Ada 70–84%, Sierra 70–90% são self-reported em intents de alta estrutura. O agregado independente (Zendesk) é 41,2%. O gap de 30–40 p.p. é estrutural. Use **ranges**, e confirme se a métrica é *deflection*, *containment* ou *resolution* antes de comparar.
- **Klarna é benchmark direcional, não literal.** Workload fintech autenticado é dos mais fáceis; B2B/saúde/seguros têm piso de HITL maior. "700 agentes" é equivalência modelada, não corte de headcount.
- **ARR e funding** são majoritariamente self-reported ou estimados por terceiros (Sacra).
- **Parâmetros de buffer/typing** vêm de templates de comunidade e blogs de UX, não de estudos controlados — calibre com os seus dados.
- **Atribuições:** BANT (IBM) e MEDDIC (PTC) são bem documentados; CHAMP é mais fraco. "80% das vendas exigem 5+ follow-ups" (NSEA/Marketing Donut) não tem metodologia publicada — use como direcional. Os multiplicadores 100×/21× são do **MIT/InsideSales, não do HBR**.

**Fontes principais:** Zendesk CX Trends 2026 · Salesforce State of Service · McKinsey AI in Customer Service 2026 · Gartner · MIT Sloan/InsideSales (Oldroyd, 2007) · HBR 2011 · OpenAI/Klarna + Bloomberg/Fortune · documentação Chatwoot/Intercom/Twenty/EspoCRM · OWASP AI Agent Security Cheat Sheet · comunidade n8n · Apollo/Cognism/GrowthSpree · TechCrunch/Bloomberg/CNBC · Sacra · SAP Community · arXiv.

---

## Como usar

1. **Antes de escrever código:** leia os blocos I e II para escolher a arquitetura e definir as métricas que você vai defender depois.
2. **Durante a implementação:** o bloco III é a lista de armadilhas que já custaram caro a outra pessoa — poluição de memória, loop de tool calls, prompt desalinhado do banco, API não-oficial do WhatsApp.
3. **Como doutrina de agente:** as seções de regras universais, prompts de sistema e tool definitions são copiáveis direto para o seu `CLAUDE.md`, playbook ou base de conhecimento.

📄 **[Ler o documento completo →](./archirtect-completed-full.md)**

---

*Compilado ao longo de ~1 ano de estudo e implementação. Conteúdo em português (PT-BR).*
