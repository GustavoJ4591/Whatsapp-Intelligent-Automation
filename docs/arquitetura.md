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
