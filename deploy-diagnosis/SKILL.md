---
name: deploy-diagnosis
description: |
  Skill de diagnóstico de deploy. Cobre localhost, ngrok, link público, mobile,
  Docker, Coolify, Dokploy, Vercel, Railway, Render, variáveis de produção e
  callbacks de webhook.
metadata:
  version: '1.0.0'
---
# Diagnóstico de Deploy

Skill para levar uma aplicação de local para acesso público estável.

## Uso

Quando o usuário precisar publicar, compartilhar link, corrigir ngrok/localhost/servidor/Vercel/Railway/Coolify ou acessar pelo celular, injete este fluxo.

Cobre localhost, ngrok, link externo, mobile, Vercel, Railway, Render, Coolify, Docker, produção, env e callbacks.

## Gatilhos

`deploy` · `publicar` · `servidor` · `localhost` · `ngrok` · `acesso externo` · `link externo` · `Vercel` · `Railway` · `Render` · `Coolify` · `Dokploy` · `Docker` · `produção` · `hospedagem`

## Como usar

1. Identifique o tipo de projeto.
2. Confirme install, build, start, porta e healthcheck.
3. Escolha caminho público: tunnel, PaaS, VPS ou PaaS self-hosted.
4. Confira variáveis de ambiente.
5. Atualize callbacks de WhatsApp, PIX, OAuth, Supabase etc.
6. Valide desktop, mobile, anônimo e usuário logado.
7. Entregue comandos, plataforma, riscos e rollback.

## Arquivos de conhecimento

| Arquivo | Conteúdo |
|---------|----------|
| `knowledge/project-detection.md` | Tipos de projeto e comandos |
| `knowledge/public-url.md` | localhost, ngrok, links públicos e mobile |
| `knowledge/docker-coolify.md` | Docker, Coolify, Dokploy e VPS |
| `knowledge/paas-targets.md` | Vercel, Railway, Render e Fly.io |

## Saída esperada

Tipo de projeto, comandos, status de build/start, envs, alvo recomendado, URL validada, callbacks e rota de diagnóstico.

## Proibições

Não tratar ngrok como produção, não expor secrets, não dar orientação vaga, não ignorar mobile e não alterar callbacks sem explicar impacto.
