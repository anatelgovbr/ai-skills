# Operação do projeto

Use esta referência para diagnosticar execução, testes e localização da aplicação na Fase 2. Retome-a para definir, revisar, aprovar, aplicar e verificar o complemento operacional nas Fases 5 a 9.

## Diagnostique em leitura

Parta do censo e confira as fontes versionadas em `ops/` e fora dele. Procure na documentação, nos pontos de entrada, nos manifestos, nos scripts, nas configurações, nas suítes e nos arquivos de integração contínua. Acompanhe cada chamada até o script, a configuração ou a suíte que ela usa. Use o censo como índice inicial e confirme ausências por busca no escopo pertinente.

| Área | O que comprovar |
|---|---|
| Ambiente local | Como preparar e iniciar o projeto, de onde e com quais dependências. Qual resultado indica que está pronto |
| QA | Onde e como o projeto faz a validação em QA, com o alvo e o modo de acesso comprovados. Um job de integração contínua pode declarar verificações sem definir um ambiente de QA |
| Testes unitários | Qual comando seleciona e executa a suíte e como reconhecer que rodou ao menos um teste |
| Testes de integração | Qual suíte cobre a interação entre componentes e quais serviços, dados ou substitutos ela exige |
| Testes de ponta a ponta (e2e) | Qual suíte percorre o sistema de ponta a ponta, qual aplicação ela testa e quais pré-requisitos usa |

Para cada área, registre a fonte versionada com caminho e linha, o comando literal quando existir, onde roda, o alvo, os pré-requisitos e a verificação esperada. Um nome de pasta, job ou dependência é pista. A confirmação vem da configuração ou do código que o usa. Se faltar evidência, registre o que buscou e quem pode resolver. Quando houver mais de um modo de execução comprovado, registre o alcance de cada um e consulte o desenvolvedor se a escolha afetar o complemento.

Quando houver isolamento de ambientes, rastreie o contexto de build, as montagens e os serviços, o alvo, a rede e as portas compartilhadas, a persistência e os dados de teste. Distinga as ações de preparar, aguardar disponibilidade e parar preservando o estado das que reinicializam ou apagam dados descartáveis, confira a propagação do status da suíte e das falhas de preparo ou reinicialização e considere a concorrência quando declarada. Quando um efeito relevante não puder ser comprovado, registre a pendência e o responsável.

Quando disponível, consulte a `configuracao-de-testes-unitarios` com o censo e use apenas a parte do diagnóstico que lê arquivos versionados. Inclua no plano da rodada os itens apoiados pela tecnologia comprovada no destino. Ferramenta, infraestrutura ou comando sem base no projeto ficam como lacuna a decidir. Preserve a forma de execução identificada, seja na máquina, em contêiner ou em outro ambiente.

Registre referências a segredos por nome ou mecanismo de configuração, a partir das definições versionadas que os consomem. Exclua `.env*` das leituras e buscas do diagnóstico. Mantenha valores de credenciais fora dos registros e entregáveis.

## Localize a aplicação

Identifique onde estão os fontes da aplicação pelo ponto de entrada e pelos caminhos que a configuração de build, execução e testes efetivamente usa. Separe do diagnóstico as dependências, o código gerado e os arquivos da stack. Um manifesto na raiz pode apontar para uma aplicação isolada em uma subpasta.

Considere confirmado o isolamento em uma pasta própria na raiz quando as evidências apontarem para `src/` (nome preferido) ou `fontes/` (nome aceito). Se a pasta estiver ausente, tiver outro nome, misturar a aplicação com conteúdos alheios, houver múltiplas raízes ou a evidência for ambígua, registre os caminhos e pergunte ao desenvolvedor qual origem é a oficial ou deve ser adotada. Se não houver pasta própria, indique `src/` como preferência na pergunta. Preserve o layout atual. A rodada não cria pasta de fontes, renomeia diretórios nem move código.

## Escolha o complemento em `ops/`

Complete apenas o que falta para alguém preparar, executar ou verificar uma operação comprovada. Aproveite o documento operacional canônico existente em `ops/`. Se faltar esse documento e houver lacuna que justifique escrevê-lo, use `ops/ambientes.md`. Trate materiais introdutórios da instalação como orientação geral. Aponte por link para instruções canônicas fora de `ops/` quando forem necessárias ao complemento. Quando as instruções existentes já resolverem a necessidade, registre a cobertura sem criar cópia.

Em documento existente, acrescente ou ajuste apenas o trecho aprovado. Preserve o conteúdo alheio ao item, as convenções de escrita e o formato do arquivo. Se as fontes divergirem, mostre as evidências e peça decisão antes de substituir instrução existente.

Confira os caminhos no plano e novamente antes de escrever. O destino precisa ficar sob a pasta real `ops/` da raiz, sem atravessar links ou junções, mesmo quando apontam para outro local no repositório. Se houver colisão, redirecionamento, limite de escrita ou exclusão pelo Git que impeça a entrega, registre a pendência com motivo e responsável.

### Script ou configuração executável

Proponha um arquivo novo em `ops/` quando a lacuna exigir execução ou configuração que a documentação e os arquivos existentes não resolvam. Reaproveite as ferramentas, os comandos e as configurações que o projeto comprova. Se a solução exigir decisão sobre tecnologia ou infraestrutura, mantenha a proposta pendente até a decisão do desenvolvedor. Preserve scripts, configurações e pipelines existentes.

Na Fase 7, detalhe um item por arquivo com caminho, finalidade, lacuna, evidência, efeito esperado e verificação. Faça a triagem de impacto arquitetural conforme as regras do destino. Se ela indicar ADR, resolva a decisão antes de aplicar o item. Só crie o executável na Fase 8 com autorização específica para o item, inclusive quando a rodada tiver autorização genérica para aplicar em modo autônomo.

## Verifique e registre o resultado

Reexecute literalmente os comandos de evidência que sustentam o diagnóstico. Na Fase 6 e na conferência do diff na Fase 8, verifique por leitura se links, caminhos, diretório de trabalho, comandos, opções, alvos e pré-requisitos correspondem às fontes ou aos itens da mesma rodada que os criam. Para script ou configuração novos, use também a checagem de sintaxe ou configuração prevista no plano quando puder rodar sem efeitos operacionais. Compare o diff com os itens aprovados e com o conteúdo anterior.

Um comando operacional documentado não vira comando de evidência. O `auditar-comando` executa comandos e variantes e só se aplica à investigação. Subir ambientes, instalar ferramentas, executar testes, disparar pipelines ou acessar serviços externos exige autorização para a execução e condições seguras para o alvo. Quando a validação real estiver autorizada e for segura, registre comando e resultado observado. Se ficar pendente, indique o que foi conferido por leitura, o motivo e o responsável. A conferência estática sustenta a instrução, enquanto o êxito operacional exige execução observada.
