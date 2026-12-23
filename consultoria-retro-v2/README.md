# ConsultorIA Retrô V2

Workspace independente da V1 para a nova experiência do hub pessoal de agentes.

> **Estado publicado (2026-12-23):** entrada principal em `index.html` com visão geral 3D em U, sete salas originais, botões para focar cada sala, órbita e zoom. O painel de gestão anterior foi preservado em `painel.html`. Os sete GLBs estão versionados em `public/models/rooms/`, incluindo o GLB oficial da Sala 06 Descanso. Não há reexportação nem override de materiais/texturas na visão geral.

## Acesso publicado
- Site: https://consultoria-retro-v2.vercel.app/
- Painel de gestão: https://consultoria-retro-v2.vercel.app/painel.html
- Deploy de produção: `dpl_HuryvQDyZhaMNEpYpLApWQSvDV1d`
- Deploy publicado a partir de arquivos estáticos. A integração GitHub automática do projeto Vercel ainda não está vinculada; os arquivos-fonte permanecem versionados na branch abaixo.

## Produto
Hub privado de operação pessoal para até quatro empresas, com isolamento rigoroso de tarefas, conversas, arquivos e contexto. O proprietário é o único usuário do app. Não é SaaS e não possui portal de clientes.

## Princípios
- Escritório 3D isométrico low-poly, interativo e navegável, com alternativa por lista de salas.
- Empresas e memórias isoladas.
- Ações de agentes transparentes, com origem, status, histórico e motivo de bloqueio.
- Aprovação explícita do proprietário para mudanças e ativos 3D.
- Integrações não conectadas aparecem como pendentes/stub; o estado não é simulado como conectado.
- Ativos 3D são rastreados por manifesto, origem, versão e status.

## Navegação e salas
- Áreas previstas: Hoje, Escritório, Empresas, Tarefas, Arquivos, Histórico e Configurações.
- Salas: 01 Atendimento, 02 Direção, 03 Financeiro, 04 Marketing, 05 Programação, 06 Descanso e 07 Fumódromo.
- O painel preservado mantém Conversa, Tarefas, Arquivos e Memória para cada sala.

## Integrações
Pachat, Google Drive e agentes em tempo real continuam como pontos preparados/stubs no painel. A conexão de agente no próprio site ainda não está implementada; não apresentar os agentes como online.

## Execução
Dentro de `consultoria-retro-v2/`:

```bash
npm run build
python3 -m http.server 8791 --directory dist
# abrir http://127.0.0.1:8791/
```

O build gera `dist/index.html`, `dist/painel.html` e `dist/models/rooms/`. A visão geral e o painel usam a revisão imutável de GLBs indicada no código para o deploy estático atual; os modelos locais da pasta `public/models/rooms/` continuam sendo a cópia versionada de trabalho.

Consulte `docs/PRODUCT_BRIEF.md`, `docs/ARCHITECTURE.md`, `docs/ASSET_MANIFEST.md` e `docs/INTEGRATIONS.md`.

## Proteção da V1
Esta V2 está isolada na branch `consultoria-retro-v2` e na pasta `consultoria-retro-v2/`. Não alterar a branch `main` nem os arquivos existentes da V1.
