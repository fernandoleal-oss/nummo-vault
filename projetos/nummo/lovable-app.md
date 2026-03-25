# Nummo — App Lovable (Frontend Web)

> App web do Nummo construído no Lovable (React + Tailwind)
> URL preview: `preview--nummov2.lovable.app`

## Páginas auditadas (22/03/2026)

### ✅ Funcionando bem
| Página | Status |
|--------|--------|
| Dashboard | OK (vazio pra novos users — precisa de empty state) |
| Transações | OK |
| Contas | OK |
| Cartões | OK |
| Parcelamentos | OK |
| Metas | OK |
| Perfil | OK (tabs: Perfil, Plano, Pagamento, Segurança) |
| Relatórios | OK (gráficos, insights, export PDF/CSV) |
| Privacidade | OK (LGPD, toggles, zona de perigo) |

### 🔴 Bugs críticos
| Página | Bug |
|--------|-----|
| /conquistas | Página totalmente vazia (sem title, sem empty state) |
| /ajuda | 404 — rota não existe |
| /categorias | Conteúdo quase invisível (opacity ~0.1) |
| /lembretes | Mesmo bug de opacity |

### 🟡 Bugs visuais
| Página | Issue |
|--------|-------|
| /contratos | Opacity baixa + design claro no dark theme |
| /saude | Subtítulo apagado |
| Dashboard | Vazio pra novos users (sem onboarding visual) |
| Relatórios | Cards com fundo claro no dark theme |

### 🟡 Inconsistências de copy
- Títulos lowercase em: assinaturas, privacidade, contratos

## Autenticação (25/03/2026)

### Fluxo de recuperação de senha ✅
- `ForgotPassword.tsx` — layout split dark com branding NUMMO
- `ResetPassword.tsx` — form com indicador de força de senha + validação de token
- Evento `PASSWORD_RECOVERY` via `onAuthStateChange` (padrão Supabase)
- Token expirado → mensagem de erro + redirect pra ForgotPassword
- Domínios `lovableproject.com` removidos — usa domínio de produção
- 69 arquivos duplicados com sufixo " 2" removidos do codebase
- CNPJ real inserido em `Privacidade.tsx`

### Rotas de auth (públicas)
| Rota | Descrição |
|------|-----------|
| `/auth` | Login / cadastro |
| `/forgot-password` | Solicitar reset de senha |
| `/reset-password` | Form de nova senha (token via hash URL) |

### Pendências de auth
- [ ] Testar fluxo end-to-end em produção
- [ ] Verificar wildcard vs redirect URL explícita no Supabase Dashboard
- [ ] Customizar email template de reset com branding NUMMO

## Páginas especiais (admin)
- `/admin/posts-fixados` — Gerador de posts Instagram com export PNG 1080×1350
  - 3 posts com carrosséis, legendas, botão "Copiar"
  - Modal com botão "⬇ Baixar PNG" via `html-to-image`
  - Badge "Uso interno", rota oculta do menu público

## Rotas do app
- `/dashboard` — Dashboard principal
- `/transacoes` — Lista de transações
- `/contas` — Contas bancárias
- `/cartoes` — Cartões de crédito
- `/parcelamentos` — Parcelamentos
- `/metas` — Metas financeiras
- `/relatorios` — Relatórios com gráficos
- `/perfil` — Perfil do usuário
- `/privacidade` — Configurações LGPD
- `/conquistas` — Gamificação (BROKEN)
- `/ajuda` — Help (404)
- `/categorias` — Categorias (BROKEN)
- `/lembretes` — Lembretes (BROKEN)
- `/contratos` — Análise de contratos
- `/saude` — Saúde financeira
- `/admin/posts-fixados` — Admin: posts Instagram
- `/mediakit-print` — Media kit para export PDF

---
*Última atualização: 2026-03-25*
