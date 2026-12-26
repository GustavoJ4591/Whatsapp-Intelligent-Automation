# Integrações e APIs

## 1. Meta Cloud API (WhatsApp Business)
- **Webhook (`GET /webhook`):** validação de assinatura via `VERIFY_TOKEN`.
- **Recepção (`POST /webhook`):** processamento de mensagens de texto, cliques em botões (`button_reply`) e seleções em listas (`list_reply`).
- **Envio (`Graph API`):** disparo de textos, botões interativos e listas de opções usando *System User Token* permanente.

## 2. API REST do Painel Administrativo (`/painel/*`)
Todas as rotas administrativas exigem autenticação via **JWT** (`Authorization: Bearer <token>`):
- `POST /painel/login` — Autenticação do consultor e emissão do token JWT.
- `GET /painel/resumo` — Indicadores gerais (total, abertos, urgentes).
- `GET /painel/atendimentos` — Listagem de chamados e status de fluxo.
- `GET /painel/vendedores` e `/painel/vendedores-completo` — Gestão da equipe e disponibilidade.
- `GET /painel/clientes` — Base de clientes e histórico.
- `GET /version` — Health check da aplicação.

## 3. Integração ERP (GestãoClick) — Em Evolução
- Estrutura preparada no painel web para consulta de dados comerciais (última venda, maior venda, total de vendas e débitos) e registro de observações de crédito/Serasa com carimbo de data.
