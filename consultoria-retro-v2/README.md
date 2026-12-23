# ConsultorIA Retrô V2

Workspace independente da V1 para a nova experiência do hub pessoal de agentes.

> Estado: especificação e fundação documental. A aplicação ainda não foi gerada pelo Replit; a criação foi bloqueada pela integração por exigir assinatura ativa.

## Produto
Hub privado de operação pessoal para até quatro empresas com isolamento rigoroso de dados e contexto. O proprietário é o único usuário do app. Não é SaaS e não possui portal de clientes.

## Princípios
- Escritório 3D isométrico low-poly, interativo e navegável, com alternativa 2D plenamente funcional.
- Empresas e memórias isoladas.
- Ações de agentes transparentes, com origem, status, histórico e motivo de bloqueio.
- Aprovação explícita do proprietário para mudanças e ativos 3D.
- Integrações não conectadas devem aparecer como pendentes/stub, nunca como se estivessem funcionando.
- Ativos 3D aprovados entram por manifesto com origem, versão e status.

## Rotas previstas
Hoje, Escritório, Empresas, Tarefas, Arquivos, Histórico e Configurações.

## Salas
01 Atendimento, 02 Direção, 03 Financeiro, 04 Marketing, 05 Programação, 06 Descanso, 07 Fumódromo.

Cada sala terá Conversa, Tarefas, Arquivos e Memória.

## Estado de ativos conhecido no Drive
- GLBs de salas 01, 02, 03, 04, 05 e 07: existentes.
- Sala 06 Descanso: prévia aprovada; GLB ainda não entregue.
- Hub composto: aprovado conceitualmente, mas o GLB atual antecede os modelos mais recentes das salas e precisa ser recomposto.
- Mascote Jolly: referência visual recebida; nenhum modelo gerado anteriormente deve ser considerado aprovado.

Não copiar nem substituir os arquivos de origem do Drive. Criar cópias de trabalho versionadas e manter o vínculo com a origem.

## Execução
A implementação deverá ser iniciada no Replit quando a conta permitir criar Apps. Stack sugerida: React + TypeScript + Vite + React Three Fiber/Three.js. Consulte `docs/PRODUCT_BRIEF.md`, `docs/ARCHITECTURE.md`, `docs/ASSET_MANIFEST.md` e `docs/INTEGRATIONS.md`.

## Proteção da V1
Esta V2 está isolada na branch `consultoria-retro-v2` e na pasta `consultoria-retro-v2/`. Não alterar a branch `main` nem os arquivos existentes da V1.
