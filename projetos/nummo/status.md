# Nummo — Status Geral

> Assistente financeiro pessoal via WhatsApp. Sem economês. Sem app pra instalar. É só mandar mensagem.

## O que é
Bot WhatsApp que entende linguagem natural e organiza finanças automaticamente. O usuário manda "gastei 150 gasolina" e o Nummo registra, categoriza e organiza tudo.

- **Mascote:** Num 🐧 (pinguim)
- **Gênero:** "O Nummo" (masculino, sempre)
- **Tom de voz:** Calmo, direto, útil, conversacional, sem culpa
- **Tagline:** "É só mandar mensagem. Nós cuidamos do resto."
- **Domínio:** nummo-ai.com.br

## Stack técnica

| Camada | Tecnologia |
|--------|------------|
| Interface | WhatsApp (via Evolution API) — instância `zanini` |
| Orquestração | n8n — `https://n8n.nummo-ai.com.br/` |
| Banco de dados | Supabase (PostgreSQL 17.6) — projeto `irojbyokmwchqflnbbnd` |
| Cache / locks | Redis |
| Frontend web | Lovable |
| Pagamentos | Stripe |
| E-mail | Gmail (via n8n) |
| Edge Functions | 9 ativas no Supabase |

## Fase atual
- **Estágio:** Lançamento e growth
- **Trial:** 7 dias
- **Foco:** Conversão trial → pago + retenção

## Métricas-chave (24/03/2026)

| Métrica | Valor |
|---------|-------|
| Usuários total | 43 |
| Em trial | 41 (95%) |
| Pagantes (sub ativa) | 2 (4.6%) |
| Onboarding completo | 29 (67%) |
| Usuários ativos 7d | 2 |
| Total transações | 251 |
| Total mensagens | 369 |
| Ticket médio despesa | R$ 205,40 |
| Total despesas | R$ 48.473,65 |
| Total receitas | R$ 45.523,48 |

### Planos Stripe
| Plano | Preço | Max usuários |
|-------|-------|-------------|
| Individual | R$ 9,90/mês | 1 |
| Casal | R$ 15,90/mês | 2 |
| Família | R$ 49,90/mês | 5 |

## Funcionalidades completas

### Registro de transações (linguagem natural)
- "gastei 150 gasolina" → despesa categorizada
- "5k de receita hoje" → receita (k/K = multiplicador)
- "150 gasolina" (sem verbo) → despesa
- "comprei TV 1200 em 6x" → parcelamento
- Deduplicação em camadas: Redis + Postgres (provider_message_id) + AutoFix
- AutoFix: parser determinístico tenta novamente se o AI falhar

### Consultas financeiras
- "quanto gastei esse mês?" / "resumo da semana" / "extrato de março"
- Consulta Agent executa SQL real no Supabase (nunca inventa valores)
- Inclui insights automáticos e consulta de metas

### Lembretes
- "me lembra de pagar a conta na sexta"
- Lembrete Agent normaliza datas relativas → ISO
- CRON periódico envia notificações via WA com dedup

### Parcelamentos
- "comprei notebook 3600 em 12x"
- Cria múltiplas transações linkadas (split_id, split_mode='mensal')

### Plano Casal/Família
- Grupos com grupo_id, splits 50/50 (household_id)
- Casal Agent gerencia convites, status, configurações

### Gamificação
- XP, levels, streaks, badges, missões
- Evento atual: VISITOU_DASHBOARD (+2 XP)

### Outros
- Suporte via chat (com anti-loop)
- Feedback beta: "FB <texto>" → salva em user_memories
- Análise de contratos
- Análise de relatórios/exames (edge function)
- Suporte Telegram (em desenvolvimento)

## Roteamento inteligente (Intent Router)

| Porta | Rota | Agente |
|-------|------|--------|
| 0 | fast_command | Resposta rápida (ajuda, status) |
| 1 | fast_sql | Consulta SQL direta |
| 2 | financial | Financial Agent |
| 3 | lembrete | Lembrete Agent |
| 4 | consulta | Consulta Agent |
| 5 | parcelamento | Criar Parcelamento |
| 6 | suporte | Suporte Agent |
| 7 | onboarding | Onboarding Agent |
| 8 | fallback | AutoFix Fallback |

Buffer de mensagens: Redis agrupa mensagens rápidas antes do roteamento.

## Automações recorrentes (CRONs)

| Workflow | Frequência | Função |
|----------|-----------|--------|
| Resumo Semanal | Dom 20h BRT | Score 0-10, top categoria, comparação |
| CRON Lembretes | Periódico | Dispara lembretes com dedup |
| Ops Hourly Digest | A cada hora | Digest operacional via Telegram |
| Trial Notifications | Periódico | Notifica usuários em trial |
| Silent Message Monitor | A cada 10min | Detecta msgs sem resposta (>30s, <10min) |
| Replay Missed Messages | Periódico | Reprocessa mensagens que falharam |
| Insights Engine | Seg 9h BRT | Insights financeiros (R1-R6) |
| Engagement Agent | 22h todo dia | Reengaja inativos >6h |
| FirstTx Nudge | A cada 30min | Encoraja primeira transação |

## Observabilidade e operações
- **Ops Alert Center:** Pipeline centralizado → ops_events → notifica via WA + Telegram
- **Watchdog SemResposta:** Aguarda 65s, se sem resposta → alerta + desculpa ao usuário
- **Error Handler:** Captura erros de workflows n8n → alerta crítico
- **message_log:** Toda mensagem logada com intent, agente, timestamps

## Jornada do usuário

### 1. Cadastro (Beta)
- Convite via webhook `/webhook/beta-convite`
- Sistema cria perfil, envia WA de boas-vindas, inicia onboarding
- Gera senha temporária + e-mail de acesso ao painel Lovable

### 2. Onboarding (9 etapas via WhatsApp)
| Step | O que coleta |
|------|-------------|
| -1 | Mensagens de chegada (Arr1, Arr2, Arr3) + pergunta nome |
| 0 | Nome preferido |
| 1 | Expectativa financeira |
| 2 | Maior dificuldade (escala 1-5) |
| 3 | App financeiro anterior |
| 4 | Faixa de renda |
| 5 | Objetivo financeiro (opção 2 = "quitar dívidas" → step 6) |
| 6 | Meta/prazo (condicional) |
| 7 | Gasto médio mensal |
| 8 | Dia de pagamento → onboarding_step=9, completo |

Estado armazenado no Redis (`onboarding:<jid>`) com TTL de 24h.

## Pagamentos (Stripe)
- Webhook `Stripe_Webhook_Handler` processa:
  - `checkout.session.completed` → ativa conta
  - `customer.subscription.deleted` → inativa
  - `invoice.payment_failed` → status overdue
- HMAC verification no webhook

## Invariantes críticos do sistema
1. **Único sender WA:** Toda mensagem sai via `WA_Reply_Send` (lFAnaQffXbIUpx3C) — nunca direto à Evolution API
2. **Deduplicação em camadas:** Redis (idempotência) + Postgres (provider_message_id) + AutoFix Redis (6h TTL)
3. **Dados reais:** Consultas sempre vão ao Supabase — nunca resposta inventada pelo LLM
4. **Auth por WhatsApp:** Toda requisição autenticada pelo remoteJid (número WA) via tabela profiles

## Prioridades atuais
1. 🔴 **Conversão trial → pago** — 95% em trial, só 2 pagantes
2. 🔴 **Retenção** — De 9 usuários ativos/semana para 2 em 3 semanas
3. 🟡 **Onboarding** — 33% não completam
4. 🟡 **Reativação** — 41 usuários trial para reengajar
5. 🟢 **Growth** — Campanha 02/03 trouxe 17 users, entender o que funcionou

## Documentação técnica
- [[analytics]] — Funil, cohorts, tendências, diagnóstico
- [[supabase-schema]] — 46 tabelas com colunas detalhadas
- [[edge-functions]] — 9 funções ativas
- [[n8n-workflows]] — Workflows de automação
- [[migrations]] — 30 migrations aplicadas
- [[usuarios-top]] — Top 10 usuários mais ativos
- [[pesquisa-beta]] — Dados da pesquisa de onboarding (memórias)

---
*Última atualização: 2026-03-25*
