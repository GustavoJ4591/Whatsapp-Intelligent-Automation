# Fluxo de Atendimento (Máquina de Estados)

O atendimento é controlado por uma máquina de estados persistida no PostgreSQL, garantindo continuidade mesmo em caso de reinicialização do servidor.

## 1. Triagem Inicial
1. **Recepção:** cliente envia mensagem -> Webhook recebe e identifica o número no banco.
2. **Apresentação (`NOVO_CONTATO`):** o bot envia mensagem humanizada (via Spintax) apresentando a empresa e solicita a região de atendimento via botões interativos.
3. **Definição de Região (`ESCOLHA_REGIAO`):** valida a região escolhida (com tratamento pedagógico caso o usuário digite uma opção fora do escopo).
4. **Menu Principal (`MENU_PRINCIPAL`):** exibe lista interativa com os setores (Manutenção/Peças, Locação, Compra de Máquina Nova, Tratamento de Ar, Contratos e Falar com Vendedor).

## 2. Abertura de Chamado e Roteamento
5. **Geração de Protocolo:** ao concluir a triagem (ou acionar urgência), o sistema gera um protocolo único (`JA + Timestamp`), registra o chamado em `atendimentos` e coloca o cliente em `ATENDIMENTO_HUMANO`.
6. **Notificação ao Consultor:** o bot envia ao consultor da vez (conforme região e disponibilidade) um resumo do chamado com os botões:
   - **[Conversar por aqui]**
   - **[Agora não posso]**

## 3. Modo Proxy Bilateral e Transferência
7. **Espelhamento Ativo:** ao clicar em *Conversar por aqui*, o status do consultor muda para `ocupado` e o `proxy_ativo` é ativado.
   - Mensagens do consultor chegam ao cliente identificadas com o nome do profissional.
   - Mensagens do cliente chegam ao consultor acompanhadas dos botões **[Encerrar Atendimento]** e **[Transferir Chamado]**.
8. **Transferência com Histórico:** ao transferir, o consultor escolhe outro profissional ativo na lista; o cliente é avisado automaticamente e o novo consultor recebe o histórico cronológico completo da conversa.
9. **Encerramento:** ao finalizar, o chamado é encerrado no banco, o consultor volta a ficar `disponivel` e o sistema verifica automaticamente se há clientes aguardando na fila.
