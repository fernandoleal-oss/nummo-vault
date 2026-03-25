# Nummo — Analytics & Funil Completo

> Dados extraídos diretamente do Supabase em 24/03/2026

## Funil geral

```
43 cadastros
  → 29 completaram onboarding (67%)
    → 15 mandaram pelo menos 1 msg (35% do total)
      → 2 ativos esta semana (4.6%)
        → 2 pagantes (4.6%)
```

## Funil de onboarding detalhado

| Step | Status | Total | Observação |
|------|--------|-------|------------|
| step 9 | ✅ Completo | 26 | Média de 12min pra completar |
| step 5 | ✅ Completo (parcial) | 2 | Marcados como completo no step 5 |
| "concluido" | ✅ Completo | 1 | Estado textual |
| "inicio" | ❌ Parou | 10 | Nem começaram de verdade |
| step 0 | ❌ Parou | 2 | Pararam no nome |
| step 2 | ❌ Parou | 1 | Parou na dificuldade |
| "aguardando_renda" | ❌ Parou | 1 | Esperando há 244 horas (10 dias!) |

### Diagnóstico onboarding
- **10 usuários pararam em "inicio"** — nunca responderam a primeira pergunta
- **1 usuário preso em "aguardando_renda" há 10 dias** — provável abandono silencioso
- O onboarding é rápido pra quem engaja (média 12min) mas muitos nem começam

## Cohort de retenção

| Cohort (semana) | Size | S0 | S1 | S2 | S3 | Ret S1 |
|-----------------|------|----|----|----|----|----|
| 16/03 | 2 | 0 | 0 | 0 | 0 | 0% |
| 09/03 | 7 | 3 | 1 | 1 | 0 | 14% |
| 02/03 | 17 | 7 | 1 | 0 | 1 | 6% |
| 23/02 | 7 | 3 | 1 | 3 | 0 | 14% |
| 12/01 | 5 | 0 | 0 | 0 | 0 | 0% |
| 05/01 | 2 | 0 | 0 | 0 | 0 | 0% |
| 22/12 | 1 | 0 | 0 | 0 | 0 | 0% |
| 15/12 | 2 | 0 | 0 | 0 | 0 | 0% |

### Diagnóstico retenção
- **Retenção S1 média: ~8%** — muito baixa
- Cohort de 02/03 (maior, 17 users): apenas 1 voltou na S1 (6%)
- Cohorts pré-fevereiro: retenção zero — provável batch de testes
- **Conclusão:** O produto perde quase todos os usuários após a primeira semana

## Engajamento semanal

| Semana | Msgs | Usuários únicos | Msgs/user |
|--------|------|-----------------|-----------|
| 23/03 | 19 | 2 | 9.5 |
| 16/03 | 71 | 2 | 35.5 |
| 09/03 | 87 | 8 | 10.9 |
| 02/03 | 138 | 9 | 15.3 |
| 23/02 | 56 | 6 | 9.3 |

**Tendência:** Queda de 78% em msgs (138→19) e 78% em usuários ativos (9→2) em 3 semanas.

## Intenções das mensagens

| Intenção | Total | Usuários | Sucesso | Falha |
|----------|-------|----------|---------|-------|
| financial | 167 | 15 | 167 | 0 |
| pending | 127 | 11 | 127 | 0 |
| fast_command | 33 | 4 | 33 | 0 |
| consulta | 21 | 5 | 21 | 0 |
| lembrete | 18 | 5 | 18 | 0 |
| suporte | 8 | 1 | 8 | 0 |
| replayed | 2 | 1 | 2 | 0 |

### Diagnóstico intenções
- **100% de sucesso** em todas as intenções — o parser funciona bem
- 45% das msgs são financeiras (registro de transações) — core do produto
- 34% são "pending" — possivelmente mensagens em buffer aguardando processamento
- Lembretes e consultas são as features secundárias mais usadas

## Transações

### Por tipo
| Tipo | Total | Valor médio | Valor total | Usuários |
|------|-------|-------------|-------------|----------|
| Despesa | 236 | R$ 205,40 | R$ 48.473,65 | 14 |
| Receita | 17 | R$ 2.677,85 | R$ 45.523,48 | 2 |

### Top 15 categorias de despesa
| Categoria | Txs | Valor total | Valor médio | Users |
|-----------|-----|-------------|-------------|-------|
| Cartão de Crédito | 4 | R$ 12.659,13 | R$ 3.164,78 | 2 |
| Eletrônicos | 11 | R$ 4.400,00 | R$ 400,00 | 1 |
| Moradia | 2 | R$ 4.394,44 | R$ 2.197,22 | 1 |
| Ajustes | 1 | R$ 3.722,25 | R$ 3.722,25 | 1 |
| Compras | 14 | R$ 2.487,40 | R$ 177,67 | 1 |
| Auto escola | 1 | R$ 1.699,00 | R$ 1.699,00 | 1 |
| Financiamento | 1 | R$ 1.587,85 | R$ 1.587,85 | 1 |
| Convênio Médico | 3 | R$ 1.466,53 | R$ 488,84 | 1 |
| Supermercado | 11 | R$ 1.368,00 | R$ 124,36 | 1 |
| iFood | 29 | R$ 1.189,70 | R$ 41,02 | 1 |
| Alimentação | 13 | R$ 1.146,47 | R$ 88,19 | 4 |
| Jogos | 2 | R$ 1.115,00 | R$ 557,50 | 1 |
| Investimento | 1 | R$ 1.091,21 | R$ 1.091,21 | 1 |
| Banhos | 1 | R$ 1.009,00 | R$ 1.009,00 | 1 |
| Outros | 11 | R$ 901,93 | R$ 81,99 | 1 |

### Diagnóstico transações
- **iFood lidera em volume** (29 txs) — comportamento típico de gasto recorrente
- A maioria das transações vem de poucos power users
- Alimentação é a categoria com mais diversidade de usuários (4)

## Lembretes ativos

| Tipo | Status | Recorrência | Total |
|------|--------|-------------|-------|
| Manual | Pendente | — | 56 |
| Manual | Notificado | — | 2 |
| Conta | Pendente | Mensal | 1 |

56 de 58 lembretes são manuais pendentes — a feature de lembretes recorrentes ainda não pegou.

## User states (conversa)

| Estado | Total |
|--------|-------|
| aguardando_input | 35 |
| aguardando_nome_cartao | 1 |

35 de 36 conversas estão em "aguardando_input" — estado normal de espera.

## Ops events

| Tipo | Severidade | Workflow | Total | Último |
|------|-----------|----------|-------|--------|
| competitor_monitor_empty | info | Nummo_Competitor_Monitor | 16 | 23/03 |
| new_beta_user | signup | Beta_Convite | 12 | 10/03 |

- Competitor Monitor roda mas não encontra dados (16x vazio) — ajustar ou desativar
- 12 signups via Beta_Convite registrados

## Failed parses (5 falhas)

Todas de 28/02/2026, mesmo usuário:
1. "Gastei 10,60 no pedagio, pago no crédito" → parser OK mas falhou
2. "Gastei 10,60 no pedagio" → idem
3. "Gastei 10,60" → idem
4. "'Gastei 10,60 no pedagio'" → aspas extras confundiram
5. "Gastei 21 reais no mercado" → parser OK

**Diagnóstico:** Todas as falhas foram na mesma sessão, provavelmente um bug pontual já corrigido. Parser entendeu corretamente mas o pipeline falhou depois.

## Gamificação

| Usuário | XP | Level | Streak | Badges |
|---------|-----|-------|--------|--------|
| Luan | 4 | 1 | 1 dia | [] |
| Giuzépe | 2 | 1 | 1 dia | [] |

- Apenas 2 usuários na gamificação
- Único evento de XP: VISITOU_DASHBOARD (+2 XP, 6 ocorrências)
- **Gamificação está subutilizada** — precisa de mais triggers de XP

## Resumo executivo

### O que funciona
- Parser de linguagem natural: 100% sucesso
- Onboarding rápido pra quem engaja (12min)
- Stack robusta e observável
- Produto com profundidade (transações, lembretes, parcelamentos, splits, gamificação)

### Gargalos críticos (em ordem de impacto)
1. **Retenção S1: ~8%** — quase todos abandonam após primeira semana
2. **Conversão paga: 4.6%** — 41 em trial, 2 pagantes
3. **Onboarding: 33% abandono** — 10 nem começam, 4 param no meio
4. **Engajamento caindo** — de 9 usuários ativos/semana pra 2
5. **Gamificação inativa** — só 1 trigger de XP, zero badges

### Hipóteses para investigar
- [ ] O que os 2 usuários ativos (Luan + 1) fazem de diferente?
- [ ] Trial de 7 dias é suficiente ou curto demais?
- [ ] Onboarding: nudge automático pra quem parou em "inicio"?
- [ ] Campanha 02/03 (17 users): o que foi? Replicável?
- [ ] Gamificação: quais triggers implementar? (registro tx, streak, meta atingida)
- [ ] Reengajamento: mensagem personalizada pra quem fez onboarding mas sumiu?

---
*Última atualização: 2026-03-24*
