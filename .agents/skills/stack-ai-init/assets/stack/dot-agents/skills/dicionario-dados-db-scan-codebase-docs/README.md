# dicionario-dados-db-scan-codebase-docs

A skill `dicionario-dados-db-scan-codebase-docs` investiga a codebase, os scripts de banco e qualquer documentação ou material complementar disponível para gerar e manter dicionários de dados. Ela nasceu de [documento conceitual](references/conceitos-e-instrucoes-tecnicas_descricao_tabelas_colunas.md) apoiado na família de normas ISO/IEC de qualidade de dados e metadados (ISO 8000-1, ISO/IEC 25012/25024 e ISO/IEC 11179). O alvo pode ser o sistema, um módulo, uma base de dados corporativa ou um data warehouse. Todo alvo reconhecido precisa de um adaptador registrado.

Adaptador é o arquivo que ensina a skill a localizar, investigar e versionar esse alvo: onde fica a fonte estrutural, qual fonte tem precedência quando houver mais de uma, como a versão é identificada e onde buscar no código. Fica em `adapters/<família>/<caminho-do-adaptador>.md`, listado em `registro-adaptadores.md`, ambos na raiz da skill. Use o exemplo de criação de adaptador indicado abaixo para criar e registrar o adaptador.

A skill gera três artefatos de saída: `dicionario_tabelas.md` e `dicionario_colunas.md`, com as descrições semânticas, e `CHANGELOG.md`, com o changelog estrutural. Nenhuma célula de descrição fica vazia e nada é publicado por suposição: o que a evidência sustenta é escrito, e cada termo da fórmula que a busca não resolveu recebe um marcador `TODO:` nomeando o termo aberto e o que já foi procurado. Assim o trabalho parcial não se perde entre execuções e a pendência fica localizável por busca de texto e contável pelo subcomando `lacunas` do verificador.

Em alcance amplo, a skill particiona o trabalho em rodadas agrupadas pela coesão do escritor, o objeto que insere ou atualiza a tabela, e publica ao fim de cada rodada. Ler o escritor antes de buscar por nome é a leitura de maior rendimento: uma procedure de gravação costuma resolver a maioria das colunas da tabela de uma vez e fixar unidade, domínio e momento para o módulo inteiro. Quem escreve o valor define o significado; quem apenas o exibe sugere.

Crie o adaptador antes do primeiro dicionário, em um pedido só dele. Uma descrição só é tão assertiva quanto a evidência que a sustenta, e é o adaptador que diz onde essa evidência está. Sem ele, o que o agente descobre sobre o alvo existe só dentro da sessão: na vez seguinte, ou ele refaz a varredura dos padrões do zero, ou você repete as convenções na mão.

## Prompts de exemplo

Consulte os [prompts de exemplo da stack](../../../docs/stack-ai/prompts-exemplo.md#dicionario-dados-db-scan-codebase-docs) para criar o adaptador, criar ou atualizar o dicionário, revisar a qualidade dos dados documentados e preparar capturas de tela como insumo complementar.
