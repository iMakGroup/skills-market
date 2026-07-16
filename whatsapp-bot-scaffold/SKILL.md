---
name: whatsapp-bot-scaffold
description: |
  Esqueleto de projeto para Bot de pedidos no WhatsApp no Brasil. Inclui webhook,
  máquina de estados, cobrança PIX e conformidade LGPD com Node.js + Express.
metadata:
  version: '1.0.0'
---
# Scaffold de Bot WhatsApp (Brasil)

## Quando usar

Use este Skill como ponto de partida quando o usuário descrever necessidades como:

- "fazer um Bot de pedidos no WhatsApp"
- "bot para lanchonete ou delivery no Brasil"
- "WhatsApp + recebimento por PIX"
- "lanchonete / cardápio bot"

## Como o flow deve usar

1. **Como scaffold inicial**: copiar o diretório `template/` como base do projeto do usuário.
2. **Customizar conforme a necessidade**: ajustar cardápio, gateway de pagamento, persona do bot e textos das mensagens.
3. **Preservar a estrutura principal**: validação de webhook, máquina de estados e fluxo LGPD são a espinha dorsal e não devem ser removidos sem motivo.
4. **Autoteste**：Após gerar o código, executar automaticamente a verificação — detectar node/npm (instalar se ausente), rodar npm install, configurar .env (modo demo com valores mock), iniciar o serviço, validar resposta em localhost. Qualquer falha deve ser corrigida pelo Agent, sem exigir ação manual do usuário.
5. **Configuração automática do ambiente**：Se Node.js não estiver instalado, executar brew install node (macOS) ou gerenciador de pacotes equivalente. Em cenário demo, .env deve ser preenchido automaticamente com MOCK_PAYMENTS=true, sem depender de API keys reais.

## Estrutura de arquivos

```text
template/
├── package.json
├── .env.example
├── railway.toml
└── src/
    ├── index.js
    ├── config.js
    ├── webhook/
    ├── conversation/
    ├── payments/
    ├── whatsapp/
    ├── data/
    └── utils/
```

## Pontos customizáveis

| Módulo | O que customizar | Arquivo |
|--------|------------------|---------|
| Cardápio | Categorias, preços, descrição, imagem | `src/data/menu.json` |
| Pagamento | Trocar Stark Bank por Mercado Pago, PagSeguro ou outro provedor | `src/payments/` |
| Persona do bot | Saudação, tom, mensagens e estilo | `src/whatsapp/templates.js` |
| Deploy | Railway, Render, Fly.io, Coolify ou Dokploy | `railway.toml` |
| LGPD | Texto de consentimento e finalidade | `src/utils/lgpd.js` |

## Variáveis de ambiente

| Variável | Uso | Obrigatória |
|----------|-----|-------------|
| `PORT` | Porta do serviço | Não, padrão 3000 |
| `TWILIO_ACCOUNT_SID` | SID da conta Twilio | Sim |
| `TWILIO_AUTH_TOKEN` | Token de autenticação Twilio | Sim |
| `TWILIO_WHATSAPP_NUMBER` | Número WhatsApp da Twilio | Sim |
| `WEBHOOK_VERIFY_TOKEN` | Token de verificação do webhook | Sim |
| `STARKBANK_PROJECT_ID` | Projeto Stark Bank | Não em modo mock |
| `STARKBANK_PRIVATE_KEY` | Chave privada Stark Bank | Não em modo mock |
| `MOCK_PAYMENTS` | Ativa pagamentos simulados | Não, padrão false |

## Execução

```bash
cd template
cp .env.example .env
npm install
npm start
```

## Proibições

- Nunca finalizar apenas com código gerado — deve verificar que o serviço inicia corretamente.
- Nunca pedir ao usuário para instalar o ambiente manualmente — o Agent deve detectar e instalar automaticamente.
- Nunca exigir API keys reais em modo demo.

## Modo mock

Com `MOCK_PAYMENTS=true`:

- PIX não chama API real.
- Um link PIX simulado é retornado.
- A confirmação é disparada automaticamente após alguns segundos.
- Ideal para desenvolvimento e demonstração.
