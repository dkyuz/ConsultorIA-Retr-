# ConsultorIA Retrô V2

Workspace independente da V1 para a nova experiência do hub pessoal de agentes.

> Estado: aplicação estática funcional em `index.html` (HTML/CSS/JS vanilla + Three.js via CDN), com os seis GLBs em `public/models/rooms/` (Sala 06 Descanso ainda sem GLB entregue). Revisão mobile-first de 2026-12-23: HUD escuro roxo, lista de salas equivalente ao 3D, navegação inferior no celular e correção de bounds/câmera dos GLBs (base assentada no piso y=0, frustum ortográfico por tamanho real + aspect). Nenhum asset 3D foi aprovado por esta revisão — validação visual é do proprietário.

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
Build estático (gera `dist/index.html` + `dist/models/rooms/`):

```bash
npm run build
python3 -m http.server 8791 --directory dist
# abrir http://127.0.0.1:8791/
```

O loader tenta `models/rooms/<arquivo>` (build publicado) e cai para `public/models/rooms/<arquivo>` ao servir a pasta do repo. Consulte `docs/PRODUCT_BRIEF.md`, `docs/ARCHITECTURE.md`, `docs/ASSET_MANIFEST.md` e `docs/INTEGRATIONS.md`.

## Proteção da V1
Esta V2 está isolada na branch `consultoria-retro-v2` e na pasta `consultoria-retro-v2/`. Não alterar a branch `main` nem os arquivos existentes da V1.
