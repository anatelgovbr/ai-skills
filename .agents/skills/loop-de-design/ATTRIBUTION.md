# Origem e créditos

## Gauntlet Loop — Matt Shumer

O Loop de Design parte do Gauntlet Loop. A ideia central é dele: abrir
subagentes, colocar um crítico duro e separado para julgar o resultado
visualmente, comparar o nosso resultado com a referência lado a lado e às cegas,
e repetir até o nosso ganhar. Ele deu o nome, definiu o método e construiu o
original, um FPS em Three.js feito a partir de um único prompt.

- Post de origem: https://x.com/mattshumer_/status/2081830214384886228
- Como rodar, e por que serve para mais do que jogos: https://x.com/mattshumer_/status/2081857631254372509
- O prompt original, na íntegra (repositório MIT): https://github.com/mshumer/Claude-of-Duty/blob/main/prompt.md
- O texto do método: https://somethingbig.ai/gauntlet-loop

## Adaptação e revisão

A versão em português é de Felipe Borges, sob a licença MIT indicada na skill.
Os créditos históricos acima foram preservados.

A revisão 3.1 aproxima o núcleo da skill `loop2` fornecida localmente pelo usuário:
três perguntas essenciais, pré-verificação, cinco a sete mecanismos e um ciclo
de construção delegada com três críticos independentes, sem cota padrão de rodadas.
As orientações de movimento e as regras de avaliação seguem a redação da `loop2`.

Mantém o nome `loop-de-design`, a interface em português, a compatibilidade com
os arquivos de projetos existentes e os guias opcionais de Codex, Claude Code,
mecanismos e renderização. Modelos continuam configuráveis quando solicitados;
limites explícitos do usuário continuam sendo respeitados.
