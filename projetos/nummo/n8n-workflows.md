# Nummo — Workflows n8n

> Instância: https://n8n.nummo-ai.com.br/

## Workflows ativos

### 1. NUMMO_ENVIAR_MENSAGEM
- **ID:** QwSs8tQCI_VDhuK3q1dqC
- **Status:** ✅ Ativo
- **Criado:** 23/01/2026
- **Error workflow:** rjjAgti6xjOQynSqWcWy8

**Fluxo:**
```
Webhook POST → Prepara Dados → Envia WhatsApp → Responde OK
```

**Trigger:**
- Tipo: Webhook POST
- URL produção: `https://n8n.nummo-ai.com.br/webhook/enviar-mensagem`
- URL teste: `https://n8n.nummo-ai.com.br/webhook-test/enviar-mensagem`
- Auth: Header `x-webhook-secret`

**Nó "Prepara Dados" (Code):**
- Recebe: `phone`, `message`, `instanceName` (default: "zanini")
- Limpa telefone (remove não-numéricos)
- Adiciona prefixo 55 se necessário
- Formata para WhatsApp: `{telefone}@s.whatsapp.net`

**Nó "Envia WhatsApp":**
- Usa Evolution API
- Instância dinâmica via `instanceName`
- Link preview habilitado

**Resposta:**
```json
{ "success": true, "sent": true }
```

---

> ⚠️ **Nota:** Apenas 1 workflow visível no MCP do n8n. Pode haver mais workflows que não estão com `availableInMCP: true`. Verificar diretamente no painel do n8n.

---
*Última atualização: 2026-03-24*
