# Lógica Contextual, Parser NLP e Humanização

## 1. Motor de Variação Semântica (Spintax)
Para evitar respostas mecânicas e repetitivas, o bot seleciona variações dinâmicas de texto para apresentações, escopo de serviços, pedidos de região, pausas, duplicidades e retomada de conversas.

## 2. Parser NLP e Gatilhos Globais
Antes de avançar na máquina de estados, toda mensagem passa por análise léxica normalizada (sem acentos e com limites de palavra `\b` para evitar falsos positivos):
- **Urgência Expressa:** detecta termos como *urgente*, *fábrica parada*, *emergência*, *queimou* ou *socorro*, marcando `urgencia = true` e elevando o chamado para prioridade `URGENTE`.
- **Filtro de Escopo Industrial:** identifica demandas de linha leve/hobby (ex.: *odontológico*, *tufão*, *aerógrafo*, *caseira*) e orienta o cliente sobre o foco industrial (> 40 PCM / 10 HP).
- **Validação de Engenharia:** detecta parâmetros fora do padrão industrial (ex.: pressão acima de 15 bar, potência acima de 500 HP ou voltagem fora do padrão trifásico 220V/380V/440V) e alerta o cliente antes de encaminhar ao especialista.
- **Solicitação Direta de Consultor / Pausa / Encerramento:** reconhece pedidos diretos por atendimento humano, pausa ou encerramento do chamado.

## 3. Controle de Horário Comercial
Validação automática no fuso `America/Sao_Paulo` (Segunda a Quinta das 07:30 às 17:30; Sexta das 07:30 às 16:30), ajustando o aviso de retorno ao cliente quando o chamado é aberto fora do expediente.
