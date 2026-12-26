# Regras de Negócio

1. **Bloqueio de Duplicidade:** um cliente com chamado aberto (`atendimento_aberto = true`) não abre um segundo ticket; novas mensagens são encaminhadas ao consultor responsável pelo caso em andamento.
2. **Ocultação de Cargos:** nenhuma mensagem enviada ao cliente ou à equipe exibe cargos internos — apenas o nome próprio do consultor.
3. **Prioridade e Transbordo Regional:**
   - Cada região possui ordem de prioridade de consultores configurada.
   - Se nenhum consultor local estiver disponível, recusar o chamado (*Agora não posso*) ou não responder em **5 minutos**, o chamado é repassado automaticamente para o próximo da fila ou sofre transbordo para outra unidade, com aviso explícito da região de origem.
4. **Exclusividade de Atendimento:** ao assumir um chamado, o consultor fica com status `ocupado` e não recebe novos alertas até encerrar ou transferir o atendimento atual.
5. **Segurança e Isolamento:** credenciais e tokens ficam restritos ao `.env` (ignorado pelo Git) e números de consultores são impedidos de entrar na tabela de clientes.
