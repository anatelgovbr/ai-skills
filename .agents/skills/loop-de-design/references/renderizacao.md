# Renderização — evidência adequada ao julgamento

Consulte ao preparar as evidências. Críticos avaliam resultado observável,
não código ou a descrição do que o construtor tentou fazer.

## Sites e aplicações

Use as ferramentas de navegador permitidas na sessão. Capture referência e
resultado em viewports e estados equivalentes, nas larguras relevantes ao pedido.

Percorra o site e observe as interações relevantes à referência. Para animações,
use a sequência de frames descrita abaixo.

Páginas com elementos fixos, sticky, canvas ou vídeo podem sair incorretas em
capturas de página inteira. Nesses casos, use capturas por viewport e confira se
representam o que aparece no navegador. Uma falha de captura não é um defeito do
produto: confira a captura antes da comparação.

## Vídeos e animações

Use uma tira de frames para observar a animação. Por exemplo, para extrair uma
visão geral com uma ferramenta disponível:

```bash
ffmpeg -i saida.mp4 -vf "fps=4,scale=480:-1,tile=6x4" -frames:v 1 frames.png
```

Isso cobre os primeiros seis segundos. Escolha os trechos relevantes à comparação. Para a aceitação temporal, inspecione o vídeo e o áudio reais. Use a skill [motion-graphics](../../motion-graphics/SKILL.md) quando ela estiver instalada.

## Documentos e apresentações

Renderize páginas ou slides, preservando margens, figuras e sequência. Extração
de texto não comprova o layout. Uma opção para PDFs, quando disponível:

```bash
pdftoppm -png -r 110 documento.pdf pagina
```

## Comparação cega

Use resultado e referência lado a lado quando forem comparáveis, com rótulos neutros e estados ou trechos equivalentes. O crítico verifica os critérios e aponta a maior lacuna no arquivo observado.

Se não conseguir renderizar, informe qual crítico fica sem condições de julgar.
