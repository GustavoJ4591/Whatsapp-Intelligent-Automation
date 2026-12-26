# Arquitetura do Sistema

## Visão Geral
O sistema opera em arquitetura conteinerizada (Docker), separando a API de processamento, o banco de dados relacional e o painel web administrativo.

```text
[ Cliente (WhatsApp) ]
          │
          ▼ (HTTPS POST /webhook)
[ Nginx / SSL ] ──► [ API Node.js + Fastify (Docker) ] ◄──► [ PostgreSQL 16 (Volume Persistente) ]
                            │              │
                            │              ├──► [ Painel Web React + Vite (JWT) ]
                            │              └──► [ Integração ERP (GestãoClick) ]
                            ▼
              [ Modo Proxy (WhatsApp do Consultor) ]
```

## Camadas da Aplicação

### 1. Back-end (`Node.js` + `Fastify`)
- **Rotas de Webhook (`/webhook`):** validação de handshake (`GET`) e recepção assíncrona de mensagens/eventos da Meta (`POST`) com resposta imediata `200 OK`.
- **Rotas do Painel (`/painel/*`):** endpoints REST protegidos por autenticação JWT (`Authorization: Bearer <token>`) para login, resumo de indicadores, listagem de atendimentos, clientes e consultores.
- **Serviços:**
  - `atendimentoService.js`: máquina de estados, motor Spintax, modo proxy, transbordo e transferência.
  - `validacaoService.js`: validação de parâmetros técnicos de engenharia.
  - `authService.js`: verificação de tokens JWT e segurança do webhook.
- **Resiliência:** tratamento global de erros (`uncaughtException` e `unhandledRejection`) e CORS configurado.

### 2. Front-end (`React` + `Vite` + `TailwindCSS`)
- Interface responsiva para consultores e gestores.
- Atualização de chamados em tempo real via polling.
- Gestão de status de atendimento, histórico e dados comerciais.

### 3. Banco de Dados (`PostgreSQL 16`)
- Armazenamento persistente em volume Docker dedicado (`postgres_data`), garantindo preservação total de históricos em reinicializações ou deploys.
- Auto-migração não destrutiva na inicialização (`CREATE TABLE IF NOT EXISTS` e `ADD COLUMN IF NOT EXISTS`).
