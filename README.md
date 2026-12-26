# Sistema de Automação de Atendimento via WhatsApp (B2B)

Solução corporativa ponta a ponta para triagem inteligente, qualificação técnica, roteamento regional e gestão de atendimento B2B via WhatsApp, desenvolvida para uma operação de locação, venda e manutenção de compressores industriais.

## 🎯 Objetivo
Centralizar e agilizar o atendimento comercial e técnico via WhatsApp, eliminando duplicidades, qualificando demandas automaticamente e permitindo que consultores atendam clientes pelo próprio WhatsApp (Modo Proxy) ou via painel web com histórico unificado.

## ✅ Funcionalidades Entregues
- **Atendimento automatizado via WhatsApp (Meta Cloud API):** menus interativos com botões e listas, máquina de estados persistida em banco e motor de variação semântica (Spintax) para respostas naturalizadas.
- **Qualificação técnica e Parser NLP:** detecção de urgência (*"fábrica parada"*), filtro de escopo industrial (> 40 PCM / 10 HP), validação de incoerências de engenharia (pressão, potência e voltagem) e reconhecimento de horário comercial.
- **Roteamento regional e Transbordo automático:** fila de distribuição por região e disponibilidade, com repasse automático após 5 minutos sem resposta ou recusa do consultor.
- **Modo Proxy Bilateral:** espelhamento de conversa em tempo real entre cliente e consultor pelo número oficial da empresa, com botões para encerrar ou transferir chamado levando o histórico completo.
- **Painel Web Administrativo:** interface em React com autenticação JWT, dashboard em tempo real (polling), abas de triagem (*Em Atendimento*, *Finalizados*, *Cancelados*), filtros por cidade/busca e preparação para integração com ERP.
- **Persistência e Tolerância a Falhas:** banco PostgreSQL em volume persistente com auto-migração não destrutiva e tratamento global de erros no servidor.

## 🛠️ Tecnologias Utilizadas
- **Back-end:** Node.js 20, Fastify, JavaScript, Axios, JWT (`jsonwebtoken`)
- **Front-end:** React 19, Vite, TailwindCSS
- **Banco de Dados:** PostgreSQL 16
- **Infraestrutura:** Docker, Docker Compose, Nginx (HTTPS/SSL), Shell Scripts (`.sh`)
- **Integrações:** Meta Cloud API (WhatsApp Business) e Webhooks REST

## 📌 Status do Projeto
**Concluído e validado em produção** (arquitetura backend, banco de dados, integração oficial com a Meta e painel web administrativo).

## 📁 Estrutura da Documentação (`/docs`)
- [`arquitetura.md`](docs/arquitetura.md) — Visão geral da infraestrutura e comunicação entre serviços
- [`banco-de-dados.md`](docs/banco-de-dados.md) — Modelagem relacional e estratégia de persistência
- [`fluxo-de-atendimento.md`](docs/fluxo-de-atendimento.md) — Máquina de estados, modo proxy e transferências
- [`integracoes-api.md`](docs/integracoes-api.md) — Meta Cloud API, Webhooks, Painel JWT e ERP
- [`logica-contextual.md`](docs/logica-contextual.md) — Parser NLP, validações técnicas e motor Spintax
- [`regras-de-negocio.md`](docs/regras-de-negocio.md) — Regras de roteamento, transbordo, SLA e duplicidade
- [`roadmap.md`](docs/roadmap.md) — Entregas concluídas e evoluções futuras
