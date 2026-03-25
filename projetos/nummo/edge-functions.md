# Nummo — Edge Functions (Supabase)

> 9 edge functions ativas no projeto `irojbyokmwchqflnbbnd`

## Funções ativas

### 1. nummo-chat
- **Slug:** `nummo-chat`
- **Versão:** 23
- **JWT:** Desabilitado
- **Descrição:** Core do chatbot — processa mensagens WhatsApp e gera respostas
- **Criada:** 10/01/2026

### 2. send-reminder-notifications
- **Slug:** `send-reminder-notifications`
- **Versão:** 25
- **JWT:** Desabilitado
- **Descrição:** Envia notificações de lembretes (contas, vencimentos) via WhatsApp
- **Criada:** 08/01/2026

### 3. send-whatsapp-message
- **Slug:** `send-whatsapp-message`
- **Versão:** 15
- **JWT:** Desabilitado
- **Descrição:** Função genérica para envio de mensagens WhatsApp
- **Criada:** 23/01/2026

### 4. send-welcome
- **Slug:** `send-welcome`
- **Versão:** 9
- **JWT:** Desabilitado
- **Descrição:** Envia mensagem de boas-vindas para novos usuários
- **Criada:** 24/01/2026

### 5. admin-user-management
- **Slug:** `admin-user-management`
- **Versão:** 21
- **JWT:** Desabilitado
- **Descrição:** Gestão de usuários pelo admin
- **Criada:** 11/01/2026

### 6. create-checkout-session
- **Slug:** `create-checkout-session`
- **Versão:** 6
- **JWT:** Desabilitado
- **Descrição:** Cria sessão de checkout no Stripe para assinatura
- **Criada:** 16/03/2026

### 7. save-invite
- **Slug:** `save-invite`
- **Versão:** 14
- **JWT:** Desabilitado
- **Descrição:** Salva convites para grupos familiares
- **Criada:** 23/01/2026

### 8. debug-criar-usuario
- **Slug:** `debug-criar-usuario`
- **Versão:** 7
- **JWT:** Desabilitado
- **Descrição:** Função de debug para criar usuários manualmente
- **Criada:** 10/03/2026

### 9. analyze-report
- **Slug:** `analyze-report`
- **Versão:** 2
- **JWT:** Desabilitado
- **Descrição:** Análise de relatórios / exames
- **Criada:** 20/03/2026

## Observações
- Todas as funções estão com `verify_jwt: false` — atenção à segurança em produção
- A URL base é: `https://irojbyokmwchqflnbbnd.supabase.co/functions/v1/{slug}`

---
*Última atualização: 2026-03-24*
