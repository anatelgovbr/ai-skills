# Claude Code — construtor delegado e críticos com contexto novo

Consulte quando precisar organizar os agentes no Claude Code. Use as ferramentas
e os parâmetros realmente disponíveis na sessão; não presuma nomes ou versões.

Quando houver delegação, passe ao construtor o objetivo, os critérios, o profile e a maior lacuna da rodada anterior. Após renderizar e congelar a candidata, abra um agente por papel crítico acionado, sem herdar a conversa de construção. Passe somente o escopo, os critérios e as evidências pertinentes.

Na comparação A/B, o crítico visual recebe os critérios e os pares, sem fontes, mapa de procedência ou vereditos dos demais. O de briefing recebe o pedido e o roteiro quando houver. O de sistema recebe o profile ou sistema visual aplicável. Críticos independentes podem julgar em paralelo. Aguarde os pareceres para fechar a rodada.

Preserve modelos e esforço escolhidos pelo usuário. Sem escolha explícita, use a
configuração disponível. Só apresente alternativas quando isso for solicitado ou
uma escolha essencial estiver bloqueada; consulte a descrição atual da ferramenta
antes de indicar um valor de `model`.

Use as ferramentas de prévia, navegador e captura autorizadas no ambiente. Se
não houver isolamento ou renderização adequada, informe qual crítico fica sem
condições de julgar. Este guia não adiciona perguntas, aprovações ou cotas ao fluxo.
