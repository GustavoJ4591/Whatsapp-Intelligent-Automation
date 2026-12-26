# Roadmap do Projeto

## ✅ Concluído
- [x] Documentação inicial e especificação técnica (Spec-Driven Development)
- [x] Arquitetura backend em Node.js + Fastify conteinerizada com Docker
- [x] Modelagem e persistência em PostgreSQL 16 com auto-migração segura
- [x] Integração oficial com a Meta Cloud API (Webhook, botões e listas)
- [x] Máquina de estados, motor Spintax e Parser NLP (urgência, escopo e validações técnicas)
- [x] Roteamento regional, transbordo automático com timeout de 5 minutos e modo proxy bilateral
- [x] Transferência de chamados entre consultores com envio de histórico completo
- [x] Autenticação JWT e Painel Web Administrativo em React + Vite + TailwindCSS
- [x] Suíte de testes automatizados da API e deploy em produção com HTTPS/SSL

## 🔜 Próximos Passos / Evoluções Futuras
- [ ] Integração em produção com API do ERP (GestãoClick) para sincronização automática de dados comerciais
- [ ] Migração completa de senhas dos consultores para hash (`bcrypt`/`argon2`)
- [ ] Uso de *Template Messages* aprovados na Meta para notificações fora da janela de 24h
- [ ] Relatórios avançados de SLA e tempo médio de atendimento (TMA) no painel
