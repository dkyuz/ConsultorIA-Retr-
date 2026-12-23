# Product brief — ConsultorIA Retrô V2

## Objetivo
Um hub pessoal para o proprietário organizar e acompanhar agentes de IA que apoiam até quatro empresas. O aplicativo é privado e não será utilizado por clientes.

## Experiência principal
A tela Hoje responde rapidamente:
- O que precisa da atenção do proprietário.
- Quais agentes estão trabalhando, aguardando, bloqueados ou disponíveis.
- O que foi entregue desde a última visita.
- Quais aprovações estão pendentes.

## Escritório
O escritório é uma interface operacional 3D de verdade, não uma imagem estática. Deve permitir orbit/zoom, seleção de salas e seleção de agentes. A interação deve abrir painéis 2D legíveis com detalhes e ações. Em celulares e dispositivos sem WebGL, oferecer mapa/lista 2D equivalente.

### Salas aprovadas no planejamento
1. Atendimento
2. Direção
3. Financeiro
4. Marketing
5. Programação
6. Descanso
7. Fumódromo

Cada sala organiza Conversa, Tarefas, Arquivos e Memória.

## Referência visual
- Cena isométrica low-poly com escritório legível, mesas, divisórias, plantas, janelas, computadores e personagens em posições independentes.
- Interface de gestão escura, com acentos roxos e cartões translúcidos.
- Sidebar de navegação e painel lateral de agentes/conversas.
- Indicadores claros de status, nunca estados inventados como reais.
- Personagens chibi estilizados; não improvisar mascotes geométricos para substituir os modelos aprovados.

## Empresas e isolamento
- Suportar até quatro empresas.
- Cada empresa tem dados, conversas, tarefas, arquivos, memória e contexto separados.
- Trocar de empresa deve trocar o contexto de todas as áreas.
- Não compartilhar dados entre empresas por conveniência.

## Agentes e tarefas
- Status explícitos: disponível, trabalhando, aguardando, bloqueado, concluído, sem sinal.
- Tarefas registram responsável, origem, empresa, sala, estado, data e histórico.
- Handoff registra o que foi delegado e o que foi recebido.
- Bloqueios exigem motivo e próximo passo.
- Se um agente puder apenas ler, ele deve solicitar edição pelo fluxo Pachat; Muse ou GPT executa a edição quando autorizado e relata o resultado no grupo.

## Aprovações e auditoria
- Alterações sensíveis mostram o payload exato e exigem aprovação explícita do proprietário.
- Mudanças e pedidos de ajuste exigem motivo.
- Ativos 3D só entram no ambiente aprovado após aprovação do proprietário.
- Histórico cronológico inspirado no LOG_V2, com ator, ação, entidade, empresa, antes/depois, motivo, origem e timestamp.

## Arquivos e memória
- Classificar arquivos como approved, candidate ou preliminary.
- Manter manifesto de origem, cópia de trabalho, versão, checksum quando disponível e estado de aprovação.
- Memórias devem ser inspecionáveis e apontar suas fontes.
- Não sobrescrever os originais do Drive.

## Fora de escopo
- Portal ou área de clientes.
- Entrega, aprovação ou onboarding de clientes.
- SaaS, planos, cobrança ou multiusuário amplo.
- Exibição de custos de agentes ao usuário final.
- Fingir que conectores ou integrações estão ativos quando ainda são stubs.
