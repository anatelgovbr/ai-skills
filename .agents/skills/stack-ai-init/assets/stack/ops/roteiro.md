# Roteiro de ambientes e testes

Selecione as capacidades que se aplicam ao projeto. Para cada uma, registre onde executar, o procedimento adotado e o resultado esperado. Indique as decisões que ainda dependem da equipe.

## Capacidades

- [ ] **Desenvolvimento local.** Descreva como preparar, iniciar e encerrar a aplicação. Indique como confirmar que ela está disponível e como restaurar o estado local, quando necessário.
- [ ] **Verificações locais de qualidade (QA).** Registre as verificações aplicáveis, como análise estática ou *lint*, e como interpretar seus resultados.
- [ ] **Homologação.** Se houver ambiente próprio, indique como identificar a versão em validação, quais dados podem ser usados e como confirmar que o ambiente está pronto para a equipe de teste.
- [ ] **Testes unitários.** Registre como executar os testes das unidades do código e como identificar o resultado da execução.
- [ ] **Testes de integração.** Identifique as dependências necessárias, como preparar e descartar os dados de teste e como verificar a interação entre os componentes.
- [ ] **Testes de ponta a ponta.** Indique quais fluxos validar, como preparar o ambiente de teste e qual resultado observável confirma cada fluxo.

## Isolamento e configuração

- [ ] Registre onde fica o código da aplicação, onde ficam os arquivos de operação e quais dados e dependências pertencem a cada ambiente. Use dados e recursos de teste separados dos ambientes que atendem pessoas usuárias.
- [ ] Registre os nomes e as finalidades das configurações necessárias e como obtê-las. Mantenha valores sensíveis fora do Git e confira a regra `.env*` antes de versionar arquivos de operação.
