# Codex — construtor delegado e críticos com contexto novo

Consulte quando precisar organizar agentes ou executar a comparação no Codex. Siga o limite de rodadas e os papéis definidos no [fluxo da Skill](../SKILL.md).

## Agentes nativos

Quando houver delegação, encaminhe ao construtor o objetivo, os critérios, o profile e, em uma correção, a maior lacuna. Aguarde a renderização e o congelamento da candidata. Use um agente separado para cada papel crítico acionado, sem histórico da construção. Quando a ferramenta oferecer `fork_turns`, use `"none"`.

Na comparação A/B, o crítico visual recebe os pares e os critérios, sem a pasta de fontes, a identificação de procedência ou os resultados dos outros críticos. Rode os julgamentos independentes em paralelo quando possível e aguarde os pareceres antes de decidir a rodada.

O coordenador organiza a construção pela Skill do formato e os julgamentos. Preserve a escolha de modelo do usuário quando houver.

## Modelos

Preserve os modelos e o esforço já escolhidos pela pessoa. Sem escolha explícita,
use a configuração da sessão; não torne a seleção de modelos uma etapa obrigatória.
Se a pessoa pedir opções, confira os modelos realmente disponíveis. Para qualidade
máxima, priorize capacidade de julgamento visual; para economia, explique o custo
da redução de capacidade. Não fixe nomes ou versões neste guia.

## Alternativa por processo separado

Se não houver subagentes com isolamento de contexto, use um processo separado
somente quando a CLI instalada e as permissões da sessão permitirem. Confira
`codex exec --help` localmente antes de assumir os parâmetros disponíveis.

Em CLIs que ofereçam as opções abaixo:

```bash
codex exec -s read-only --skip-git-repo-check --ephemeral \
  -C /caminho/absoluto/avaliacao/visual \
  -i /caminho/absoluto/avaliacao/visual/a.png \
  -i /caminho/absoluto/avaliacao/visual/b.png \
  -o /caminho/absoluto/vereditos/visual.md \
  - < /caminho/absoluto/instrucoes/visual.md
```

Inclua `-m` somente com um modelo disponível que corresponda à escolha combinada.
O arquivo de instruções contém os critérios e o pedido de julgamento. Mantenha o mapa
A/B e as fontes fora da pasta de avaliação. Se o isolamento não puder ser
estabelecido, informe a limitação; não substitua os críticos por três autoavaliações.

Use as ferramentas de navegador e captura permitidas pela sessão. A preferência
por uma CLI ou ferramenta deste guia não se sobrepõe às regras do ambiente.
