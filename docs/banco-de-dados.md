---

### 3. `docs/banco-de-dados.md`
```markdown
# Estrutura do Banco de Dados

O sistema utiliza **PostgreSQL 16** com modelagem relacional focada em rastreabilidade de atendimentos, controle de estado da conversa e distribuição entre consultores.

## Principais Tabelas

### `clientes`
Armazena o cadastro do lead/cliente e o estado atual na máquina de estados.
- `id`, `nome`, `telefone` (único), `regiao`
- `estado`, `status`, `urgencia` (boolean), `atendimento_aberto` (boolean)
- `data_criacao`, `data_atualizacao`

### `vendedores`
Cadastro dos consultores comerciais e técnicos.
- `id`, `nome`, `email` (único), `senha`
- `telefone`, `whatsapp_pessoal`
- `status_disponibilidade` (`disponivel` / `ocupado`), `ativo` (boolean)

### `vendedores_regioes`
Relacionamento N:N definindo as regiões de atendimento de cada consultor (com restrição `UNIQUE (vendedor_id, regiao)`).
- `id`, `vendedor_id` (FK), `regiao`

### `atendimentos`
Registro de cada chamado aberto com protocolo único (`JA` + Timestamp Unix).
- `id`, `protocolo` (único), `cliente_id` (FK), `vendedor_id` (FK)
- `tipo`, `status`, `status_fluxo`, `prioridade` (`NORMAL` / `URGENTE`)
- `regiao`, `dados_tecnicos`, `proxy_ativo` (boolean)
- `respondido`, `assumido_em`, `created_at`

### `conversas` e `mensagens`
Persistência completa do histórico de interações trocadas entre cliente, bot e consultor.
- `id`, `cliente_id` (FK), `tipo`, `conteudo`, `created_at`

### `distribuicao_logs`
Auditoria das tentativas de roteamento, recusas e transbordos entre consultores.
- `id`, `atendimento_id` (FK), `vendedor_id` (FK), `regiao`, `tipo_envio`, `status`, `created_at`

## Segurança na Persistência
- Nenhuma rotina de inicialização utiliza `DROP TABLE`.
- Uma regra de higienização impede que números cadastrados como consultores sejam duplicados na tabela de clientes.
