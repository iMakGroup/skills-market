---
name: whatsapp-brazil-knowledge
description: |
  Conhecimento do ecossistema brasileiro de WhatsApp: conformidade, Business API,
  pagamentos PIX e fluxo de pequenos comerciantes. Ajuda o flow a gerar código
  com melhores práticas locais.
metadata:
  version: '1.0.0'
---
# Conhecimento WhatsApp Brasil

Skill de conhecimento do ecossistema brasileiro de WhatsApp para fornecer contexto de melhores práticas ao flow Agent.

## Uso

Quando o flow gerar código relacionado a WhatsApp Bot no Brasil, injete automaticamente o seguinte conhecimento de domínio:

- **Conformidade** — Regras da Meta, proteção de dados pela LGPD, conformidade de PIX/NF-e e riscos concorrenciais do CADE
- **Business API** — Escolha de BSP, registro de número, aprovação de templates, limites por tier e integração de webhooks
- **Pagamentos PIX** — Tipos de chave, geração de link de pagamento, Pix Automático para recorrência e fluxo ponta a ponta
- **Fluxo de pequenos comerciantes** — 7 etapas padrão de operação no Brasil e onde o flow entra em cada etapa

## Gatilhos

Ative automaticamente quando a mensagem do usuário contiver:

`whatsapp` · `brazil` · `brasil` · `pix` · `lanchonete` · `bot whatsapp` · `LGPD`

## Arquivos de conhecimento

| Arquivo | Conteúdo |
|---------|----------|
| `knowledge/compliance.md` | 4 camadas de conformidade: Meta → LGPD → PIX/NF-e → CADE |
| `knowledge/business-api.md` | 5 módulos da WhatsApp Business API: visão geral, BSP, templates, tier e desenvolvimento |
| `knowledge/pix-payment.md` | 6 módulos de PIX: fundamentos, chaves, links, recorrência, fluxo e armadilhas |
| `knowledge/merchant-workflow.md` | 7 etapas do comerciante: abertura, aquisição, atendimento, pedido, pagamento, entrega e pós-venda |

## Fonte dos dados

Baseado na pesquisa `brazil-portal-kb`, gerado em 2026-05-16.
