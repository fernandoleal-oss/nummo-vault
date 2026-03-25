# Stack Técnico — Fernando Leal

## Ferramentas de desenvolvimento
| Ferramenta | Uso |
|------------|-----|
| **n8n** | Automação de workflows, orquestração do Nummo |
| **Supabase** | Banco de dados (PostgreSQL), auth, edge functions, storage |
| **Evolution API** | WhatsApp Business API (instância `zanini`) |
| **Lovable** | Frontend web (React + Tailwind) — app do Nummo |
| **Stripe** | Pagamentos e assinaturas |
| **Redis** | Cache, locks, deduplicação, estado de onboarding |

## AI / LLM
| Ferramenta | Uso |
|------------|-----|
| **Claude (Anthropic)** | Assistente principal, desenvolvimento, automação |
| **Claude Desktop + Cowork** | Integração via MCP com Obsidian, Supabase, n8n, Gmail, GCal, Figma, Chrome |
| **OpenAI** | (uso pontual) |

## Design & Marketing
| Ferramenta | Uso |
|------------|-----|
| **Canva** | Templates de posts Instagram/Stories do Nummo |
| **Figma** | Design de interfaces (conectado via MCP) |

## Comunicação & Produtividade
| Ferramenta | Uso |
|------------|-----|
| **Gmail** | Email pessoal + comercial (Clapset) |
| **Google Calendar** | Agenda |
| **Google Drive** | Documentos |
| **Obsidian** | Segundo cérebro (este vault) |

## Integrações ativas (MCPs no Cowork)
- Obsidian ↔ Claude (Local REST API)
- Supabase ↔ Claude (execute_sql, migrations, edge functions)
- n8n ↔ Claude (search_workflows, get_details, execute)
- Gmail ↔ Claude (search, read, draft)
- Google Calendar ↔ Claude
- Google Drive ↔ Claude
- Figma ↔ Claude
- Chrome ↔ Claude (navegação, automação browser)

## Infraestrutura
| Componente | Detalhe |
|-----------|---------|
| Mac | macOS, username: `fsleal` |
| n8n host | `https://n8n.nummo-ai.com.br/` |
| Supabase | Projeto `irojbyokmwchqflnbbnd`, us-east-2, PostgreSQL 17.6 |
| Domínio | nummo-ai.com.br, nummo.ai |

---
*Última atualização: 2026-03-24*
