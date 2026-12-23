# 3D Asset Manifest

Este arquivo registra as cópias versionadas da V2. O Google Drive continua sendo a fonte de verdade; nenhum original foi sobrescrito.

## Status
- **approved**: versão aceita pelo proprietário para uso.
- **owner-review-pending**: arquivo oficial presente e integrado, mas a inspeção visual final ainda depende do proprietário.
- **candidate**: referência/conceito ainda em avaliação.
- **preliminary**: prévia ou rascunho não utilizável como asset final.

## Salas 3D

| Sala | Arquivo V2 | Tamanho | Git blob SHA | Estado |
|---|---|---:|---|---|
| 01 Atendimento | `public/models/rooms/sala01_atendimento.glb` | 485.380 B | `d9fb938c130671c7324733af63485eaa48dc167b` | approved |
| 02 Direção | `public/models/rooms/sala02_direcao.glb` | 383.052 B | `f011b9ffccad5060ee70ffd67a828a67224fd27b` | approved |
| 03 Financeiro | `public/models/rooms/sala03_financeiro.glb` | 432.052 B | `4b59f778676f538d0be83fd1bffbc7c564f7b4ec` | approved |
| 04 Marketing | `public/models/rooms/sala04_marketing.glb` | 357.068 B | `1df655eef8447c97b6d8b740b9bdc9da0472f3cb` | approved |
| 05 Programação | `public/models/rooms/sala05_programacao.glb` | 450.724 B | `388fac0cf459c5236d01eb1691025db3399d0c16` | approved |
| 06 Descanso | `public/models/rooms/sala06_descanso.glb` | 393.900 B | `92688242b75308b1f91a0c889eb5cda7ebd1374d` | owner-review-pending |
| 07 Fumódromo | `public/models/rooms/sala07_fumodromo.glb` | 231.772 B | `f1731a6033e43e63e30eb39aacb8a57556c6bee1` | approved |

### Sala 06: origem e integridade
- Origem oficial Drive: `1q9cW-zM0Jts3TM9ZVG7g-c74QZpEQswu`.
- A cópia publicada no GitHub tem 393.900 bytes.
- SHA-256 da cópia obtida do Drive e da cópia servida pelo CDN foi comparado: idêntico.
- O GLB foi incluído sem reexportação ou alteração de geometria/material/textura.

## Visão geral 3D em U
- Entrada V2: `index.html`.
- Composição aprovada pelo proprietário: sete GLBs individuais posicionados em U ao redor do átrio.
- O hub é montado em runtime; não foi criado um GLB composto.
- Os modelos são carregados sem sobrescrita de cor/material/textura no JavaScript.
- Visão geral, foco individual, arraste para orbitar, pinça/roda para zoom e navegação por botões de sala.
- O deploy estático atual busca os GLBs numa revisão imutável do GitHub via jsDelivr. O build local/V2 também mantém os arquivos em `public/models/rooms/`.

## Outros assets
- Mascote Jolly: referência visual recebida; permanece candidate reference only.
- Nenhum modelo genérico foi criado para substituir assets ausentes.

## Regras
- Nunca sobrescrever os originais do Drive.
- Nunca aprovar asset a partir de preview PNG sozinho.
- Manter origem, versão, status e checksum rastreáveis.
- Ausência de asset deve ser registrada como pendente, nunca preenchida com geometria inventada.
