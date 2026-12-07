---
name: loop-de-design
description: >-
  Prepare critérios, previews do arquivo real e crítica independente para entregas
  visualmente relevantes, inclusive revisão pontual de direção, hierarquia ou
  acabamento. Reutilize o briefing e o perfil visual quando existirem. Use também
  quando o pedido envolver um ciclo de design com feedback e revisão independente.
license: MIT
metadata:
  author: Felipe Borges
  version: "3.1"
---

# Loop de Design

Prepare a revisão a partir do briefing e do roteiro quando existirem. Em uma entrega nova, prepare os critérios nas etapas 1 a 3 e encaminhe a produção para a skill do formato. Na revisão de uma entrega existente, use o próprio arquivo para gerar as evidências da versão avaliada.

## 1. Fechar o escopo

Reutilize as respostas, o objetivo, o público, a referência, o profile e os arquivos-base já decididos. Pergunte apenas lacunas que mudem formato, público, proporção, duração, conteúdo obrigatório, direção visual ou aceite. Para ajuste pontual e polimento, preserve brief e roteiro e delimite o que deve ser conferido.

Escolha a referência aplicável nesta ordem:

1. Referência fornecida pelo usuário.
2. Style Tile do profile para linguagem visual, quando aplicável.
3. Application Specimen do ratio alvo para composição e reflow, quando aplicável.
4. Direção proposta pelo agente e confirmada pelo usuário.

Use cada referência para seu propósito. Preview da base demonstra a capacidade de autoria. A comparação cega requer artefatos comparáveis. Na revisão pontual, use as decisões e os arquivos existentes quando forem suficientes.

## 2. Pré-verificação

Examine os arquivos, a referência aplicável e o sistema visual declarado no profile. Confirme que o formato dispõe dos recursos para abrir, renderizar e inspecionar a entrega real. Quando a capacidade faltar, indique qual evidência ou parecer fica indisponível.

Em PPTX com base obrigatória, confira a base autorizada e seu hash. Derivação estrutural e conteúdo autorado, abertura e editabilidade, render nativo e crítica visual independente são verificações distintas. Para peças animadas, combine a crítica visual dos quadros com a revisão do vídeo e do áudio ao longo do tempo. Use [`motion-graphics`](../motion-graphics/SKILL.md) quando estiver disponível e confira os critérios de aceite do projeto para o formato.

## 3. Definir critérios observáveis

Antes da candidata, registre escopo, fatos obrigatórios, exclusões e **cinco a sete critérios observáveis**. Use `projects/<request-id>/quality/criteria.md` quando a demanda exigir workspace. Extraia critérios da referência e das decisões aplicáveis, como ordem de leitura, escala, contraste, ritmo e continuidade. Em PPTX com base obrigatória, inclua a base e o hash conferido, a derivação estrutural e o conteúdo autorado.

Mostre os critérios antes de construir. Siga com o escopo autorizado e aguarde apenas se houver decisão material em aberto.

## 4. Construir, renderizar e criticar

O agente coordena a produção pela Skill do formato, respeitando a cascata, os assets aprovados e os limites do brief. Entregue ao construtor os critérios e, na rodada seguinte, a lacuna principal. Abra ou renderize o arquivo efetivo e congele a candidata antes de solicitar pareceres. Use divisões julgáveis conforme a complexidade do trabalho.

Separe construtor e críticos independentes quando o ambiente permitir. Use até três papéis conforme a complexidade. Em trabalho simples, só reduza a quantidade de críticos se uma entrega visual importante continuar com revisão independente.

- **Briefing:** verifica objetivo, público, conteúdo e cobertura. Quando houver `ROTEIRO.md`, confira títulos de ação, ordem, mensagem por slide, conteúdo obrigatório e cada imagem no slide previsto.
- **Sistema:** verifica profile, tipografia, cor, layout e proporção. Confira coerência das imagens com paleta e tratamento do profile e legibilidade do texto sobre elas.
- **Visual:** verifica ordem de leitura, acabamento e clareza. Quando houver referência comparável, use lado a lado com rótulos neutros e sem identificar a procedência.

Críticos podem trabalhar em paralelo depois do congelamento. Entregue a cada um somente o escopo, os critérios e os previews pertinentes, sem narrativa de construção, código-fonte ou metadados de implementação. Cada parecer indica `APPROVED` ou `REJECTED` por caso, uma lacuna principal e a evidência por critério. Um caso aprovado mantém seu veredito quando outro do lote reprova. Agregue somente depois dos pareceres individuais.

Quando medição e preview divergirem, confira e registre instrumento, escala, dimensões e arquivo capturado antes de julgar. O parecer visual acompanha as verificações funcionais do formato.

## Rodadas e evidência

Use duas rodadas por padrão, máximo três salvo instrução explícita do usuário. Cada rodada reúne uma candidata congelada, seus previews e seus pareceres. Corrija a lacuna principal de cada caso reprovado e congele a nova candidata sem sobrescrever a anterior. No limite com reprovação, registre `CHANGES_REQUIRED` ou `REJECTED` e interrompa a entrega.

No workspace, mantenha `quality/criteria.md`, previews por rodada e `quality/review.md` com os arquivos avaliados, critérios, críticos, pareceres, limitações e decisão final. Use hashes quando necessários para vincular a candidata ao parecer. Em entregas múltiplas, registre no `BRIEF.md` o artefato primário e a origem das derivações. Compare texto, números, ordem e identidade entre arquivos autorados separadamente.

Registre `BLOCKED` quando faltar evidência obrigatória, quando o construtor for o único aprovador de uma entrega visual importante ou quando houver reprovação que impeça publicar. Registre `NOT_EXECUTED` quando a avaliação não tiver sido executada. Verifique no arquivo real a legibilidade, o corte de conteúdo, a área segura, os recursos locais essenciais e os demais critérios aplicáveis. A publicação exige todos os gates do projeto e correspondência com a candidata revisada.

## Apoio, somente quando necessário

- Agentes e modelos: [Codex](references/codex.md) ou [Claude Code](references/claude-code.md), conforme ferramentas e autorizações do ambiente.
- Critérios: [Mecanismos](references/mecanismos.md).
- Captura e comparação: [Renderização](references/renderizacao.md).
- Origem: [Créditos](ATTRIBUTION.md) e [revisão incorporada](UPSTREAM.md).
