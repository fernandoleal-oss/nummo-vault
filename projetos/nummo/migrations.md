# Nummo — Migrations

> 30 migrations aplicadas no Supabase

## Histórico de migrations

| Data | Nome | Observação |
|------|------|------------|
| 07/01/2026 | (sem nome) | Setup inicial |
| 08/01/2026 | (sem nome) | |
| 09/01/2026 | (3 migrations sem nome) | |
| 16/01/2026 | (2 migrations sem nome) | |
| 18/01/2026 | (2 migrations sem nome) | |
| 08/03/2026 | (2 migrations sem nome) | |
| 09/03/2026 | fix_auth_user_creation_500_drop_broken_trigger | Fix crítico: trigger quebrado causava 500 na criação de usuário |
| 10/03/2026 | (sem nome) | |
| 15/03/2026 | (6 migrations sem nome) | Batch de mudanças |
| 21/03/2026 | create_orcamentos | Tabela de orçamentos |
| 22/03/2026 | add_telegram_id_to_profiles | Suporte a Telegram |
| 22/03/2026 | security_rls_missing_tables | Security fix: RLS faltando |
| 22/03/2026 | security_revoke_anon_dangerous_permissions | Security fix: permissões anon |
| 22/03/2026 | security_lock_backup_tables | Security fix: backup tables |
| 22/03/2026 | security_fix_anon_remaining_20260321 | Security fix: anon restante |
| 22/03/2026 | enable_rls_missing_tables | RLS habilitado em todas tabelas |
| 22/03/2026 | update_prices_and_trial_7_days | Atualização de preços + trial 7 dias |
| 22/03/2026 | add_stripe_price_id_to_planos | Integração Stripe |
| 22/03/2026 | create_subscriptions_table | Tabela de subscriptions |

## Observações
- Batch de segurança em 22/03/2026 — RLS, permissões anon, backup tables
- Trial definido para 7 dias (migration update_prices_and_trial_7_days)
- Suporte a Telegram adicionado (add_telegram_id_to_profiles)
- Integração Stripe completa (checkout + subscriptions)

---
*Última atualização: 2026-03-24*
