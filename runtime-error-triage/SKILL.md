---
name: runtime-error-triage
description: |
  Skill de diagnóstico de erros em runtime. Cobre console, API, banco, migration,
  Prisma, Supabase, CORS, upload, PDF, QR, WhatsApp e callbacks de pagamento com
  classificação, correção e reteste.
metadata:
  version: '1.0.0'
---
# Triagem de Erros em Runtime

Skill para classificar logs, localizar causa raiz, aplicar correção mínima e retestar.

## Uso

Quando o usuário enviar erro, log, screenshot, console output, migration error ou disser “não funciona / corrige”, injete o fluxo de diagnóstico.

Cobre front-end, API, banco, autenticação, deploy, Supabase, Prisma, MySQL, Firebase, PDF, upload, QR, WhatsApp e webhooks de pagamento.

## Gatilhos

`erro` · `error` · `stack trace` · `traceback` · `não funciona` · `não abre` · `não salva` · `corrija` · `bug` · `falha` · `500` · `404` · `CORS` · `foreign key` · `migration failed` · `Invalid prisma`

## Como usar

1. Extraia fatos: tipo, arquivo, linha, URL, status, ambiente.
2. Classifique o erro.
3. Reproduza de forma mínima.
4. Localize a camada responsável.
5. Faça a menor correção segura.
6. Reteste o mesmo erro.
7. Verifique riscos semelhantes.

## Arquivos de conhecimento

| Arquivo | Conteúdo |
|---------|----------|
| `knowledge/error-taxonomy.md` | Categorias e entrada de diagnóstico |
| `knowledge/fix-workflow.md` | Correção mínima e reteste |
| `knowledge/common-runtime-errors.md` | Erros frequentes dos usuários brasileiros |

## Saída esperada

Resumo do erro, categoria, raiz provável, módulos afetados, correção, validação e bloqueios.

## Proibições

Não declarar “zero erros” sem prova, não ignorar o erro específico, não confundir banco/permissão com UI, não usar comandos destrutivos por padrão.
