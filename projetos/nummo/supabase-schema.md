# Nummo — Schema Supabase

> Projeto: **Nummo IA** | ID: `irojbyokmwchqflnbbnd` | Região: us-east-2
> Host: `db.irojbyokmwchqflnbbnd.supabase.co` | PostgreSQL 17.6

## Tabelas principais (com dados)

### profiles (43 rows) — Usuários
Colunas: id, username, nome, avatar_url, phone, whatsapp, email, ativo, stripe_customer_id, subscription_id, subscription_status, subscription_end_date, preferred_name, ui_tone, onboarding_step, onboarding_completed, privacy_accepted_at, ai_analysis_opt_in, ai_recos_opt_in, comms_opt_in, has_set_password, plano_id, grupo_id, chave_pix, phone_hash, plano, status, trial_ends_at, activated_at, deactivated_at, emotional_state, objetivo_principal, renda_estimada, onboarding_nudge_sent, onboarding_completed_at, telegram_id

### transacoes (251 rows) — Transações financeiras
Colunas: id, quando, estabelecimento, valor, detalhes, tipo, userid, category_id, parcelas, parcela_atual, parcelamento_id, conta_id, tag, cartao_id, split_id, recorrencia_id, criado_automaticamente, display_id, household_id, ledger_id, source, wamessage_id, visibility, split_mode, payment_method, split_ratio

### categorias (163 rows) — Categorias de gastos
Colunas: id, userid, nome, tags

### cartoes (72 rows) — Cartões de crédito/débito
Colunas: id, nome, tipo, bandeira, ultimos_digitos, cor, userid, conta_bancaria_id, dia_vencimento_fatura, dia_fechamento_fatura, conta_pagamento_id, ativo

### lembretes (58 rows) — Lembretes e contas
Colunas: id, userid, descricao, data, valor, tipo, recorrencia, dia_vencimento, dias_antecedencia, ativo, hora, status, notificado, whatsapp

### user_states (36 rows) — Estado da conversa WhatsApp
Colunas: id, userid, whatsapp, estado, contexto

### message_log (367 rows) — Log de mensagens
Colunas: id, userid, whatsapp, mensagem, intencao, agente, sucesso, latencia_ms, sentinel_flagged, replayed

### user_memories (129 rows) — Memórias do AI sobre o usuário
Colunas: id, userid, memory_type, key, value, confidence, source, expires_at

### inbound_dedupe (1030 rows) — Deduplicação de mensagens
Colunas: id, provider, provider_message_id, received_at, userid

## Tabelas de suporte

| Tabela | Rows | Descrição |
|--------|------|-----------|
| planos | 3 | Planos de assinatura (Stripe) |
| grupos_familia | 3 | Grupos familiares |
| membros_grupo | 1 | Membros dos grupos |
| contas_bancarias | 3 | Contas bancárias |
| investimentos | 6 | Investimentos registrados |
| parcelamentos | 2 | Parcelamentos ativos |
| metas | 1 | Metas financeiras |
| nummo_stats | 7 | Stats internas |
| public_stats | 1 | Stats públicas |
| ops_events | 28 | Eventos operacionais |
| failed_parses | 5 | Parsing falhou |
| user_gamification | 2 | Gamificação (XP/level) |
| xp_events | 6 | Eventos de XP |
| analise_contratos | 1 | Análise de contratos |
| advisor_commitments | 1 | Compromissos do advisor |

## Tabelas vazias (criadas mas sem uso)
metas_gastos, support_tickets, splits, splits_participantes, onboarding_progress, recorrencias, lembretes_fila, missed_messages_debug, competitor_insights, comment_insights, parse_log, engagement_log, webhook_log, insights_log, grupos, grupo_convites, advisor_suggestions_pending, orcamentos, subscriptions, whatsapp_leads, ledgers, meta_alertas_enviados

## Tabelas de backup
- transacoes_userid_null_backup_20260223 (136 rows)
- transacoes_orphan_backup_20260224 (1 row)

---
*Última atualização: 2026-03-24*
