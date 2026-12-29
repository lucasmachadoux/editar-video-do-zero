---
name: editar-video-do-zero
description: "Guia para quem NUNCA editou vídeo com o Claude: instala Whisper, Remotion e ffmpeg, monta a identidade visual, aprende o estilo de animação pelas referências da pessoa e edita o vídeo com cortes, legendas, zooms e animações, com ajuste de luz e efeitos sonoros opcionais. Também cria vídeo sem a pessoa aparecer, com a voz dela clonada no Voice Studio. Use sempre que alguém pedir para editar, cortar, legendar ou animar um vídeo gravado, ou criar um vídeo sem aparecer, principalmente na primeira vez."
---

# Editar vídeo do zero (com o Claude)

Esta skill leva uma pessoa que nunca editou um vídeo do "tenho um vídeo gravado" até o "MP4 pronto para postar", na **qualidade original** do vídeo, com cortes de silêncio e de erros, legenda palavra por palavra, áudio limpo, zooms que prendem a atenção e animações na marca e no estilo dela. As regras foram tiradas de dezenas de vídeos editados na prática: as da seção "Regras de ouro" são erros que já aconteceram.

O caminho tem quatro passos, mais um opcional. Os três primeiros só acontecem uma vez por pessoa:

| Passo | O que acontece | Fica salvo em |
|---|---|---|
| 1. Preparação | Instalar as ferramentas e trazer o modelo do Whisper | `_KIT/` |
| 2. Marca | Cores, fontes e logo (manual da marca) | `_MARCA/marca.json`, `manual-da-marca.md` |
| 3. Referências | Vídeos que ela gosta viram um estilo de animação documentado | `_MARCA/estilo-animacao.json` |
| 4. Vídeo | Transcrever, planejar, cortar, animar, conferir, prévia, final (luz e efeitos sonoros opcionais) | `<data> <Nome>/final/` |
| 5. Sem aparecer (opcional) | Voz clonada no Voice Studio, roteiro e animação na tela toda | `_VOZ/` (só no computador dela) |

Todo o código está no **Anexo**. Ele roda no ambiente na nuvem do Claude; no computador da pessoa ficam só a pasta de vídeos, o modelo do Whisper, a marca e as referências.

---

## Como conduzir (a pessoa é iniciante)

- **Linguagem simples.** Na primeira vez que uma ferramenta aparecer, explique em uma frase (tabela abaixo). "Renderizar" vira "gerar o vídeo final"; "transcrição" vira "o texto do que você falou, com o tempo de cada palavra".
- **Uma pergunta por vez**, com opções clicáveis (AskUserQuestion) e uma opção recomendada.
- **Antes de instalar qualquer coisa**, diga em 1 linha o quê, onde (nuvem ou computador dela) e para quê. Nada é instalado no computador da pessoa, exceto o Voice Studio quando ela quer vídeo sem aparecer (passo 5), e só com o OK dela.
- **Mostre antes de gastar tempo:** folha da marca, amostra do estilo, plano de cortes e **sempre a prévia de 20 s** antes do vídeo final.
- **O estilo é o da pessoa.** As animações seguem a marca e as referências que ELA mandou. Nunca reaproveite o estilo de outra pessoa nem de outras skills instaladas (lousa, pixel art, paletas de outros criadores): o contexto é outro.
- **Legível sempre.** Toda cor e fonte passa pela checagem de contraste; se a marca pede algo ilegível, ajuste e explique em 1 linha.
- **Erro identificado:** corrija e entregue a versão nova com 1 linha de explicação.
- **Tempo sempre à vista.** No começo do vídeo, mostre a previsão do início ao fim (`00_tempo.py`). Em cada pergunta sobre uma etapa opcional, diga quanto ela soma. Antes de cada etapa longa, diga quanto leva. Durante o corte e a geração do vídeo final (a parte mais demorada), atualize pelo log e avise se a previsão mudar.
- **Etapas opcionais são perguntadas, nunca impostas:** animações, luz e efeitos sonoros (4.1b).

### O que é cada peça (para explicar à pessoa)

| Peça | Em uma frase | Quem cuida |
|---|---|---|
| Claude | O editor: lê o que você falou, decide os cortes com você, monta as animações e confere tudo | já está aqui |
| Método video-use | O "jeito de editar": transcrição palavra por palavra, cortes só entre palavras, legenda por último, conferência de cada corte e prévia antes do final | já vem dentro desta skill |
| Whisper | O "ouvido": transforma sua fala em texto com o tempo exato de cada palavra. Diz onde cortar e quando cada animação e cada palavra da legenda aparecem | você baixa um arquivo (passo 1.4) |
| Remotion | O "estúdio de animação": desenha títulos, cartões, números, zooms e legendas quadro a quadro | instalado automaticamente na nuvem |
| ffmpeg | A "tesoura e cola": corta, junta, converte e limpa o áudio | instalado automaticamente na nuvem |
| DeepFilterNet | O "tira-ruído": remove ventilador, rua e eco da voz | instalado automaticamente na nuvem |
| sfx-kit | A "caixa de sons": 320 efeitos sonoros livres (pop, whoosh, cliques), sempre mais baixos que a voz | baixado automaticamente na nuvem (opcional) |
| Voice Studio | O "estúdio de voz": clona a sua voz e lê o roteiro com ela, no seu computador. Só para vídeo sem você aparecer | você instala uma vez (passo 5) |

---

## Passo 0. Pergunta 1: já editou com o Claude?

1. Se a conversa está ligada ao computador da pessoa (ferramentas `mcp__remote-devices__*`), procure a pasta `Videos com Claude` (`get_device_info`, `device_list_dir`) e os arquivos `_KIT/kit.json`, `_MARCA/marca.json` e `_MARCA/estilo-animacao.json`.
2. Pergunte (mesmo que ache os arquivos: serve para calibrar o quanto explicar):

> **Você já editou um vídeo com o Claude antes?**
> - Nunca editei (quero o passo a passo) *(recomendado se não houver kit.json)*
> - Já editei e tenho a pasta de vídeos pronta
> - Já editei, mas em outro computador ou não lembro onde ficou

3. Caminhos:
   - **"Nunca"** -> passo 1 inteiro, explicando cada peça -> passo 2.
   - **"Já editei"** -> monte o kit na nuvem em silêncio (passo 1.3; o ambiente na nuvem é novo a cada conversa, leva ~2 min) -> passo 2. Se `_MARCA/marca.json` e `estilo-animacao.json` já existem, mostre a folha da marca e a amostra do estilo, pergunte se continuam valendo e vá direto ao passo 4.
   - **"Outro computador"** -> passo 1 sem a explicação longa -> passo 2.
4. **Pediu um vídeo sem mandar vídeo nem pasta** ("cria um vídeo sobre...", "transforma este texto em vídeo"): é vídeo sem ela aparecer. Faça as perguntas 1 e 2 e o passo 3 normalmente e depois vá ao **passo 5** (voz clonada).

---

## Passo 1. Preparação guiada (só para quem nunca editou)

**1.1 Contar o plano.** Em até 6 linhas: o que vai acontecer, o que a pessoa faz (conectar uma pasta, baixar 1 arquivo, mandar referências e o vídeo, aprovar) e o que o Claude faz (todo o resto).

**1.2 Pasta de vídeos.** Peça para ela abrir esta conversa no app Claude para computador e, no botão **+**, escolher **"Add folder"** (Adicionar pasta), com uma pasta nova `Videos com Claude` (pode ser em Documentos). Crie lá dentro (device_bash, se houver; senão peça para ela criar):
```
Videos com Claude/
  _KIT/            modelo do Whisper (ggml-small-q5_1.bin) e kit.json
  _MARCA/          marca.json, manual-da-marca.md, folha-da-marca.jpg, logo, estilo-animacao.json, amostra-do-estilo.mp4
  _REFERENCIAS/    vídeos e imagens que ela gosta (passo 3)
  2026-11-26 Nome do vídeo/   bruto/ (o original)   final/ (o pronto, legenda .srt)
```
Sem o app de computador dá para anexar os arquivos na conversa (com limite de tamanho), mas a pasta deixa tudo mais simples.

**1.3 Montar as ferramentas na nuvem.** Diga: *"Vou instalar as ferramentas de edição no ambiente na nuvem (não no seu computador). Leva uns 2 minutos."*
1. Recrie os arquivos do Anexo em `~/kit/` com a ferramenta Write (`.py`, `.sh`, `.js` em `~/kit/scripts/`; projeto Remotion em `~/kit/remotion/`).
2. Rode:
```bash
bash ~/kit/scripts/00_checar.sh ~/kit
cd ~/kit/remotion && npm install --no-audit --no-fund && python3 ../scripts/patch_remotion_local.py
```
O `patch_remotion_local.py` é o que permite gerar vídeo em 4K sem encher o disco; ele precisa rodar de novo depois de **todo** `npm install` (o `04_marca.py` já faz isso sozinho quando instala fonte).
3. Mostre a tabela do `00_checar.sh` em linguagem simples. Tudo OK ou INSTALADO, menos o Whisper (próximo passo).

**1.4 Baixar o Whisper (o único download da pessoa).** *"O Whisper precisa de um arquivo com o 'cérebro' dele (190 MB). O ambiente na nuvem não consegue acessar o site onde ele fica, então esse arquivo vem pelo seu computador. É grátis e você só baixa uma vez."*
- Link: https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small-q5_1.bin (repositório oficial do whisper.cpp).
- Duas formas: (a) ela clica e salva em `Videos com Claude/_KIT/`; (b) o Claude baixa pelo navegador do app, depois de pedir permissão dizendo nome, origem e tamanho. Se cair em Downloads, mova para `_KIT/`.
- Traga para a nuvem (`device_stage_files`), copie para `~/kit/` e confira o SHA256 `ae85e4a935d7a567bd102fe55afc16bb595bdb618e11b2fc7591bc08120411bb`. Rode o `00_checar.sh` de novo: tudo OK.
- O modelo medium (`ggml-medium-q5_0.bin`, 540 MB) acerta um pouco mais, mas passa do limite de 400 MB por transferência. Só se o small errar muito.

**1.5 Registrar.** Grave `_KIT/kit.json` (`{"preparado_em": "<data>", "whisper": "ggml-small-q5_1.bin"}`).

**Claude Code no próprio computador** (em vez do app): ela instala uma vez ffmpeg (`winget install Gyan.FFmpeg` no Windows, `brew install ffmpeg` no Mac), Node.js 22+ e Python 3.10+, depois `pip install pywhispercpp==1.5.1 numpy pillow opencv-python-headless`. O resto do kit roda igual.

---

## Passo 2. Pergunta 2: já tem manual da marca?

> **Você já tem uma identidade visual (as cores e fontes da sua marca)?**
> - Tenho um manual ou arquivo da marca (PDF, imagem, Canva, Figma exportado)
> - Tenho um site ou landing page com a minha cara
> - Não tenho, quero criar uma agora (5 minutos) *(recomendado)*
> - Não tenho e não quero pensar nisso: escolhe um visual neutro

Com manual pronto, extraia e siga ao passo 3. Sem manual, construa com ela (2B, 2C ou 2D) e depois siga ao passo 3. O mínimo: **3 cores** (fundo, texto, destaque), **2 fontes** (título e texto) e o **logo**, se houver.

**2A. Manual ou arquivo.** Leia (PDF com a skill de leitura de PDF, imagens direto). Extraia cores em hex com o uso de cada uma, fontes, logo, tom de voz e o que a marca evita. Mapeie para os papéis do `marca.json`. Muitas cores: use as que o manual chama de principais.

**2B. Site ou landing page.**
1. Abra no navegador (o do app, de preferência) e rode o `scripts/extrair_marca.js` do Anexo com a ferramenta de JavaScript. Ele devolve cores de fundo mais usadas (pesadas pela área), cores de texto, variáveis de cor do CSS, cores dos botões, fontes e candidatos a logo.
2. Tire um print e olhe junto: o script mede, o olho decide qual é "a cor da marca".
3. Mapeie: **destaque** = botão principal ou `theme_color`; **fundo** = fundo dominante ou a cor de marca mais escura; **texto** = a que contrasta com o fundo; **apoio** = segunda cor.
4. Fontes do Google Fonts: mesmo nome. Pagas ou do sistema: a gratuita mais parecida (Circular/Avenir -> DM Sans; Helvetica/SF Pro -> Inter; Gotham -> Montserrat; Futura -> Jost; Garamond -> EB Garamond), avisando.
5. Logo: peça o arquivo original (PNG transparente ou SVG) em `_MARCA/`; se ela não tiver, pergunte se pode pegar o do site.
6. Sem navegador: WebFetch pedindo cores em hex e fontes do CSS (menos preciso; confirme com ela).

**2C. Criar agora.** Um cartão com até 4 perguntas: nome da marca; sobre o que são os vídeos e para quem; personalidade (Séria e confiável / Leve e divertida / Moderna e tech / Elegante e premium); uma cor que ama ou quer evitar. Monte **3 opções** (a tabela é ponto de partida), gere a folha de cada uma (2.5) e mostre lado a lado.

| Personalidade | fundo | texto | destaque | Título / texto (Google Fonts) |
|---|---|---|---|---|
| Séria e confiável | #0F1B2D | #F4F6FA | #3B8BFF | Montserrat 800 / Inter 500 |
| Leve e divertida | #FFF4E6 | #2B2B2B | #D93A5A | Baloo 2 800 / Nunito 600 |
| Moderna e tech | #0B0B12 | #EDEDF5 | #8B6CFF | Space Grotesk 700 / Inter 500 |
| Elegante e premium | #14110F | #F3EDE4 | #C8A36A | Playfair Display 800 / Lato 400 |

**2D. Neutro.** "Séria e confiável" com o nome dela; avise que dá para trocar depois.

**Legibilidade (vale para todos os caminhos).** Texto e legenda sempre em fonte sem serifa bem legível (Inter, Montserrat, DM Sans, Poppins e parecidas). Fonte manuscrita, decorativa ou muito fina só em títulos grandes (84 px ou mais); se a marca usa uma assim para tudo, ela fica nos títulos e a legenda vai para uma sem serifa, explicando em 1 linha.

### 2.5 Salvar e aprovar a marca
```bash
python3 ~/kit/scripts/04_marca.py marca.json ~/kit/remotion
cd ~/kit/remotion && node stills.mjs out/marca --marca     # out/marca/marca.jpg
```
O `04_marca.py` confere o contraste (texto x fundo no mínimo 4,5; destaque x fundo no mínimo 3; destaque sobre a sombra da legenda), instala as fontes e copia o logo. **Contraste BAIXO não segue adiante:** ajuste a cor (mais clara ou mais escura, mesmo tom) e explique em 1 linha. Se só o destaque da legenda ficar fraco, a lib troca sozinha a palavra falada para uma caixa colorida. Mostre a folha, peça o OK e grave em `_MARCA/`: `marca.json`, `folha-da-marca.jpg` e `manual-da-marca.md`.

**`marca.json`**
```json
{
  "nome": "Nome da marca",
  "formato": "vertical",
  "cores": {"fundo": "#0F1B2D", "texto": "#F4F6FA", "destaque": "#3B8BFF", "apoio": "#22C3A6"},
  "fontes": {"titulo": {"familia": "Montserrat", "peso": 800}, "texto": {"familia": "Inter", "peso": 500}, "legenda": {"familia": "Inter", "peso": 800}},
  "logo": "logo.png",
  "estilo": {"cantos": 24, "sombra": true},
  "cta": ["Curte o vídeo", "Segue para mais"],
  "tom": "didático e direto, de igual para igual",
  "evitar": ["promessas de resultado", "jargão sem explicação"]
}
```
Papéis: **fundo** (painéis e cartões), **texto**, **destaque** (títulos, palavra falada, botões, bordas), **apoio** (opcional), **alerta** e **positivo** (vermelho e verde para "errado x certo"; se faltarem, entram tons padrão). `cta` = frases da chamada final (a última fica em destaque).

**`manual-da-marca.md`**
```markdown
# Manual da marca: <nome>
## Cores
| Papel | Cor | Onde usar |
|---|---|---|
| Fundo | #...... | fundos de painéis e cartões |
| Texto | #...... | textos comuns |
| Destaque | #...... | títulos, botões, palavra em foco |
| Apoio | #...... | detalhes e ícones |
## Fontes
- Títulos: <fonte> <peso> (Google Fonts, gratuita)
- Textos e legenda: <fonte> <peso>
## Logo
- logo.png (fundo transparente). Não distorcer, não mudar as cores.
## Tom de voz
- <como a marca fala> | Evitar: <...>
## Estilo de animação
- <resumo do estilo-animacao.json, preenchido no passo 3>
## Origem
- <criada do zero | extraída de <site> | do manual <arquivo>> em <data>
```

---

## Passo 3. Referências visuais (o estilo de animação dela)

As animações seguem o que a pessoa gosta, não um padrão nosso. Por isso, antes do primeiro vídeo:

**3.1 Pedir.** *"Coloque na pasta `Videos com Claude/_REFERENCIAS/` de 2 a 5 vídeos (ou prints) com o estilo de edição que você gosta: o jeito da legenda, dos textos aparecendo, dos zooms, das transições. Pode ser de outros criadores. Quando terminar, me diga o caminho da pasta (ou mande o link)."*
- Link do Instagram, TikTok ou YouTube: o ambiente na nuvem não consegue baixar desses sites. Peça para ela salvar o vídeo na pasta (baixar ou gravar a tela).
- Link de uma pasta no Google Drive ou similar: use o conector, se estiver ligado; se não, peça para baixar para `_REFERENCIAS/`.
- Ela não tem referências: ofereça 2 ou 3 estilos descritos em palavras (ex.: "rápido e chamativo", "limpo e calmo", "didático com muitos textos"), ela escolhe, e você monta o `estilo-animacao.json` a partir da escolha.

**3.2 Analisar.** Traga os arquivos para a nuvem e rode:
```bash
python3 ~/kit/scripts/05_referencias.py <pasta das referências> trabalho/refs
```
Para cada vídeo saem `folha.jpg` (1 quadro por segundo: layout, cores, quantidade de texto, legenda), `movimento.jpg` (10 quadros por segundo em volta das maiores mudanças: **como** as coisas entram e saem) e `ritmo.txt` (de quanto em quanto tempo a imagem muda). Olhe tudo e anote, por referência:
- **Legenda:** posição, caixa alta ou não, quantas palavras por vez, como marca a palavra falada (cor, caixa, nada), sombra ou caixa atrás, tamanho.
- **Entradas:** pop (cresce), desliza do lado, sobe, aparece; rápido ou suave.
- **Zooms:** nos cortes, em palavras-chave (suave ou seco), aproximação lenta contínua; intensidade.
- **Transições:** corte seco, flash, faixa de cor.
- **Ritmo:** troca visual a cada quantos segundos.
- **Elementos recorrentes:** setas, emojis, ícones, cartões com borda, sublinhados, prints, números grandes, molduras.
- **O que evitar:** o que não aparece nunca (ex.: transições chamativas).

**3.3 Documentar.** Escreva `_MARCA/estilo-animacao.json`. A `lib.tsx` aplica os campos de estilo sozinha; `elementos`, `notas` e `evitar` são lidos por você toda vez que escrever as cenas de um vídeo.
```json
{
  "resumo": "Edição rápida: legenda em caixa alta, 2 palavras por vez, palavra falada em caixa colorida; textos entram deslizando; zoom seco em palavras fortes",
  "referencias": [{"arquivo": "ref1.mp4", "o_que_pegar": "legenda e ritmo"}, {"arquivo": "ref2.mp4", "o_que_pegar": "zooms e cartões"}],
  "ritmo": {"trocaVisualACada": 2.0},
  "entrada": "deslizar",
  "velocidade": "rapida",
  "transicao": "flash",
  "zoom": {"cortes": 0.1, "enfase": 0.2, "enfaseTipo": "seco", "lento": 0.03},
  "legenda": {"caixaAlta": true, "palavrasPorVez": 2, "destaque": "caixa", "tamanho": 70, "fundo": "sombra"},
  "cartoes": {"cantos": 8, "sombra": false, "borda": true},
  "layoutPreferido": "dividida",
  "elementos": ["seta desenhada apontando para o print", "número gigante no meio da tela"],
  "evitar": ["texto pequeno", "transição de giro"],
  "notas": "ref2 usa emoji grande ao lado do título; ref1 deixa o rosto em tela cheia quase o tempo todo"
}
```
Valores aceitos: `entrada` pop | deslizar | subir | aparecer; `velocidade` rapida | normal | suave; `transicao` faixa | flash | corte; `zoom.cortes` 0 a 0,15, `zoom.enfase` 0 a 0,25, `zoom.enfaseTipo` suave | seco, `zoom.lento` 0 a 0,08; `legenda.destaque` cor | caixa | nenhum; `legenda.fundo` sombra | caixa. Um elemento das referências que a lib não tem (seta animada, emoji, sticker, glitch): construa como componente novo dentro do `cenas.tsx`, seguindo a referência e as cores da marca, e marque com `data-box` para o verificador.

**3.4 Amostra para aprovar.**
```bash
python3 ~/kit/scripts/04_marca.py _MARCA/marca.json ~/kit/remotion     # lê o estilo-animacao.json ao lado
cd ~/kit/remotion && node render.mjs out/amostra.mp4 --amostra             # 6 s: título, cartão, lista, número, transição e legenda
```
Mande a amostra, ajuste até ela aprovar e grave `estilo-animacao.json` e `amostra-do-estilo.mp4` em `_MARCA/`. Atualize a seção "Estilo de animação" do `manual-da-marca.md`.

---

## Passo 4. O vídeo (toda vez)

### 4.0 Receber o vídeo
Sem vídeo gravado (ela quer criar do zero): passo 5.
- Pergunte: *"Em qual pasta você deixou o vídeo?"* (sugira `Videos com Claude/<AAAA-MM-DD> <Nome>/bruto/`). Confira com `device_list_dir` e traga (`device_stage_files`).
- Peça o arquivo **original da câmera ou do celular**, não o do WhatsApp (chega com 1/4 da resolução). Se só houver o do WhatsApp, siga e avise.
- **Acima de 400 MB** (limite por transferência): com device_bash, divida no computador dela sem perder qualidade (`ffmpeg -i bruto.mp4 -c copy -f segment -segment_time 60 -reset_timestamps 1 parte_%02d.mp4`), traga as partes e junte na nuvem (`ffmpeg -f concat -safe 0 -i lista.txt -c copy bruto.mp4`). Confira a duração. Avise em qual pasta ficaram as partes para ela apagar.
- Com o vídeo na nuvem, crie já a pasta do projeto e um `projeto.json` mínimo (as perguntas 3 e 4 gravam nele; o 4.2 completa):
```bash
P=~/projetos/<nome-curto>; mkdir -p $P && cd $P && cp <bruto> bruto.mp4
echo '{"source": "bruto.mp4", "work": "trabalho"}' > projeto.json
```

### 4.1 Pergunta 3: é vídeo curto? (ANTES de planejar)
A duração muda o alcance: **TikTok e Instagram entregam bem menos os vídeos com mais de 3 minutos**. Por isso, antes de qualquer plano de corte, pergunte:

> **Esse vídeo vai para o TikTok ou o Instagram (vídeo curto)?**
> - Sim, TikTok, Reels ou Shorts: precisa ficar até 2:59 *(recomendado)*
> - Não, é vídeo longo (YouTube, curso, aula): a duração não importa
> - Não sei ou tanto faz *(explique em 1 linha que acima de 3 min o alcance cai e sugira manter até 2:59)*

Grave a resposta no `projeto.json`: `"duracaoMax": 179` para vídeo curto, `"duracaoMax": 0` para sem limite. Se o bruto já passa de 3 min e o vídeo é curto, avise logo que vai ser preciso cortar trechos além dos erros de fala e que isso aparece no plano (4.4).

### 4.1b Pergunta 4: etapas opcionais (com o tempo de cada uma)
Antes de perguntar, meça a luz (~20 s) e calcule o tempo:
```bash
python3 ~/kit/scripts/02a_luz.py projeto.json          # diagnóstico da luz + trabalho/luz/opcoes.jpg
python3 ~/kit/scripts/00_tempo.py projeto.json --animacoes --luz --sons    # tempo de cada etapa e do total
```
Pergunte numa só vez (AskUserQuestion com várias escolhas), **com o tempo que cada opção soma** (o `00_tempo.py` mostra) e o diagnóstico da luz em 1 linha:
> **Quais etapas extras você quer neste vídeo?** (cada uma aumenta o tempo da edição)
> - Animações e textos na tela, no estilo das suas referências (+~20 min) *(recomendado)*
> - Ajuste de luz e cor (+~5 min; no 4K, +~10 min) *(recomendado quando o diagnóstico aponta problema)*
> - Efeitos sonoros nas animações, sempre mais baixos que a sua voz (+~6 min)

Sem nenhuma: o vídeo sai com cortes, áudio limpo, legenda, zooms e chamada final. Grave as escolhas em `projeto.md` e mostre a previsão nova do início ao fim (4.1d).

### 4.1c Luz e cor (se ela escolheu)
O diagnóstico do 4.1b já gerou `trabalho/luz/opcoes.jpg`: o original e os 3 estilos lado a lado, com um recorte do rosto. Mande a imagem (SendUserFile) com o diagnóstico em 1 linha e pergunte:

> **Qual estilo de luz e cor você prefere?** (compare na imagem)
> - Natural: corrige só o que está errado, sem cara de filtro *(recomendado)*
> - Profissional: o natural + contraste suave, pretos firmes e cores mais vivas, com a pele protegida
> - Quente: o natural + um tom dourado e aconchegante
> - Deixar como está *(recomendado quando o diagnóstico diz "a luz já está boa")*

Grave a escolha: `python3 ~/kit/scripts/02a_luz.py projeto.json --usar <natural|profissional|quente|nenhum>` (sem a etapa de luz: `--usar nenhum`). Se ela pedir "mais suave" ou "mais forte": `--forca 0.6` ou `--forca 1.3`. O `02_cortar.py` aplica tudo sozinho, inclusive nivelar a luz que muda durante a gravação e suavizar o granulado quando o vídeo foi muito clareado.

Como o script decide (para explicar, se ela perguntar):
- **Cor da luz:** procura o que deveria ser neutro (paredes, roupas cinza) e confere na pele. No vetorscópio, a pele de qualquer pessoa fica na mesma "linha de pele"; a correção nunca afasta a pele dessa linha.
- **Brilho:** pela cena (o ponto mais claro deve chegar perto do branco), não por um brilho fixo de rosto, então pele escura não é clareada à força. O rosto só tem um piso (contraluz) e um teto (estourado).
- **O que não volta:** parte estourada (branco sem detalhe) continua branca, e vídeo muito escuro clareado ganha granulado. Nesses casos, dê 1 dica para a próxima gravação: luz ou janela de frente para o rosto, nunca atrás.
- **Sem rosto no vídeo** (tela gravada): a cor é corrigida só de leve, porque não dá para conferir na pele.

### 4.1d Qualidade de saída e previsão de tempo
`ffprobe` no bruto (duração, resolução, fps, rotação). **A saída tem a mesma resolução do bruto**: 4K sai em 4K (2160x3840), 1080p sai em 1080p. Nunca reduza em silêncio.
- `out_w`/`out_h` = resolução do bruto em pé. Celular grava 4K "deitado" com rotação nos metadados: o ffmpeg já entrega em pé; confira com um quadro.
- Bruto menor que 1080x1920 (WhatsApp): saída 1080x1920 com `"upscaled": true`, avise que o rosto fica mais suave e peça o original.
- Formato diferente do destino (gravou deitado e vai postar em pé): o `02_cortar.py` recorta o centro; avise antes.
- `fps` = o do bruto arredondado (24, 25, 30). **Bruto em 50/60 fps: pergunte se pode sair em 30** (recomendado: em vídeo de fala a diferença não aparece e o tempo cai pela metade).
- **Previsão do início ao fim:** `python3 ~/kit/scripts/00_tempo.py projeto.json` com as opções escolhidas (`--animacoes`, `--luz`, `--ruido` se o diagnóstico disse "muito escuro", `--sons`). Mostre a tabela antes de seguir. Referência em 2 núcleos: 1080p leva ~1 s de corte e ~3,5 s de geração por segundo de vídeo; **4K leva ~25 min de corte e ~1h30 de geração para 3 min de vídeo**.

No mesmo cartão: formato (vertical para TikTok/Reels/Shorts, horizontal para YouTube), nomes difíceis que ela fala (ajudam o Whisper) e se já tratou o áudio em outro programa.

### 4.2 Montar o projeto na nuvem
A pasta `$P` e o `bruto.mp4` já existem (4.0). Dentro dela:
```bash
mkdir -p remotion && (cd ~/kit/remotion && tar cf - --exclude=node_modules --exclude=out .) | (cd remotion && tar xf -)
ln -s ~/kit/remotion/node_modules remotion/node_modules      # reaproveita a instalação (e o patch de 4K) do kit
python3 ~/kit/scripts/04_marca.py <pasta _MARCA>/marca.json remotion      # marca + estilo de animação da pessoa
```
Complete o `projeto.json` (modelo no Anexo) com `fps`, `out_w`/`out_h` do 4.1d, `"deepfilter": "<HOME>/kit/deep-filter"` e `"audio_tratado"` conforme a resposta, sem apagar o que as perguntas 3 e 4 gravaram (`duracaoMax`, `hald`, `luz`, `luz_variacao`). Rode todos os scripts de dentro de `$P`.

### 4.3 Transcrever e achar erros de fala
```bash
python3 ~/kit/scripts/01_transcrever.py bruto.mp4 ~/kit/ggml-small-q5_1.bin trabalho "nomes, marcas e termos do vídeo"
python3 ~/kit/scripts/01c_retomadas.py trabalho      # frases recomeçadas e palavras duplicadas
python3 ~/kit/scripts/01b_repeticoes.py trabalho     # repetições que o Whisper "engoliu"
```
- **Retomadas (regra principal dos cortes):** quando duas frases começam iguais, a pessoa está se corrigindo. **A primeira é a errada e a segunda, mais adiante no tempo, é a certa.** Ex.: "a corda está azul... a corda está verde" -> fica só "a corda está verde". O mesmo para palavras duplicadas ("então então", "de de"): fica a segunda. O `01c_retomadas.py` acha esses casos na transcrição e grava os cortes em `trabalho/retomadas.json`, sempre do respiro antes da 1ª tentativa até logo antes da 2ª. Confira cada um: repetição de propósito ("muito, muito bom") não se corta.
- **Repetições escondidas:** o Whisper às vezes junta a tentativa e a correção numa coisa só, e a retomada não aparece no texto. O `01b_repeticoes.py` acha pelo áudio (voz onde não há palavra). Para cada SUSPEITO, transcreva só o trecho (1 a 3 s, com folga de 0,3 s): retomada (corta a 1ª versão), hesitação ("éééé", corta inteira) ou fala normal alongada (não corta). O corte vai do início da fala ruim ao início da boa, num vale de energia (valores baixos no perfil).
- **Silêncios** acima de 0,25 s saem sozinhos no corte. Nenhum corte cai no meio de palavra.

### 4.4 Plano de edição (CHECKPOINT: esperar o OK)
Mostre, em linguagem simples:
1. **Correções da legenda:** "o Whisper ouviu" -> "o certo" (`corrections`, com a sequência exata do transcript). Nunca reaproveite correções de outro vídeo.
2. **Cortes:** cada retomada, repetição e hesitação, com o trecho que sai e o que fica (`remove`, em segundos do bruto).
3. **Duração:** antes -> depois, sempre comparada com o limite do 4.1. **Vídeo curto (`duracaoMax: 179`) que passa de 2:59 depois dos cortes de erro:** proponha, na mesma tabela, quais trechos redundantes saem (explicações repetidas, exemplos a mais, introdução longa), com a duração que cada um economiza, até ficar em 2:59 ou menos, sem tirar o gancho, a ideia principal nem a chamada final. Ela aprova ou escolhe outros trechos.
4. **Plano de cenas e retenção:** para cada momento, o layout, o que aparece e onde entram os zooms de ênfase (seção "Prender a atenção"), tudo no estilo do `estilo-animacao.json`.
5. **Fatos na tela:** só o que a fonte confirma; se a fala exagerar, proponha a versão fiel.

Uma pergunta de aprovação. Só depois do "ok" siga.

### 4.5 Luz
Já escolhida no 4.1c; o corte aplica. Se ela pedir para mudar depois da prévia: `python3 ~/kit/scripts/02a_luz.py projeto.json --usar <estilo> [--forca 0.6]` (o `trabalho/luz/antes_depois.jpg` mostra o resultado) e rode o corte de novo (4.6).

### 4.6 Cortar e limpar o áudio
```bash
(setsid nohup python3 ~/kit/scripts/02_cortar.py projeto.json > trabalho/corte.log 2>&1 < /dev/null &)
```
Gera `media/base.mp4` na resolução de saída (com um link em `remotion/public/base.mp4`; em 4K ele tem ~5 GB e não pode ser copiado), áudio sem ruído e nivelado em -14 LUFS, e `trabalho/edl.json`. Acompanhe pelo log e pela contagem de `trabalho/segs/`. Confira com `ffprobe`: vídeo e áudio com a mesma duração (< 1 quadro). Depois apague `trabalho/cut.mkv` e copie `trabalho/edl.json` para `trabalho/edl_v1.json` (base dos ajustes). **Guarde `trabalho/segs/` até a aprovação final:** num ajuste, só os pedaços que mudaram são refeitos. Áudio "estourado" (o DeepFilterNet avisa "Possible clipping"): avise para baixar o ganho do microfone nas próximas gravações.

### 4.7 Rosto
`python3 ~/kit/scripts/03b_enquadramento.py projeto.json` grava no projeto.json a caixa do rosto, o centro dos zooms (o rosto), a altura da legenda (abaixo do queixo mesmo no zoom máximo) e o recorte do layout dividido. **Olhe `trabalho/enquadramento.jpg`:** azul = rosto, azul-claro = rosto no zoom máximo, amarelo = legenda (nunca na boca), verde = janela do layout dividido (rosto inteiro, com folga). Se errar, ajuste `layout` à mão e rode de novo. Cada gravação enquadra diferente: rode em todo vídeo. Sem rosto (tela gravada): só layout "cheia".

### 4.8 Legenda e âncoras
Preencha `anchors` no projeto.json (`"chave": "frase exata falada"`) para cada animação e cada zoom de ênfase, incluindo `"cta"` se ela fala a chamada final. Rode `python3 ~/kit/scripts/03_legenda.py projeto.json` até não sobrar "NÃO ENCONTRADA". **Leia o texto final inteiro:** a palavra logo antes de um corte às vezes some da legenda. Confira no áudio cortado (2 a 3 s do `media/base.mp4`) e devolva com uma correção de sequência (ex.: `["milhão de E zerar", "milhão de tokens. E zerar"]`).

### 4.9 Animações (`remotion/src/cenas.tsx`, o único arquivo que muda por vídeo)
**Se ela não quis animações (4.1b):** deixe `CENAS = []` e `GFX = {}` e vá ao 4.9b. Ficam legenda, zooms dos cortes e chamada final.
**Antes de escrever, releia o `estilo-animacao.json`** (`elementos`, `notas`, `evitar`) e as folhas das referências. A `lib.tsx` já aplica marca e estilo (cores, fontes, entradas, velocidade, transições, zooms, legenda, CTA).
- **Componentes:** `Titulo`, `Texto`, `Card`, `Lista`, `Numero` (conta até o valor, formato 1.234,5), `Foto` (com crédito), `NomeCargo`, `Marcador`, `Logo`. Elementos das referências que não existem aqui: componente novo no próprio `cenas.tsx`, com `data-box`.
- **Layouts:** `cheia` (rosto em tela cheia), `dividida` (painel e rosto; no horizontal, painel à esquerda), `painel` (painel inteiro e rosto num quadrinho). Prefira o `layoutPreferido` das referências.
- **Zooms de ênfase:** `export const ZOOMS = [{em: A.chave}, {em: A.numero, dur: 0.8}]` no `cenas.tsx`. Funcionam com o rosto em tela cheia e somam com o zoom dos cortes e a aproximação lenta, sem passar de 130%.
- **Onde posicionar:** dentro de `AREA.dividida` e `AREA.painel`; em vídeo ou cena sem rosto (`semRosto`), em `AREA.livre`. Em tela cheia, nada entra na caixa do rosto: `posLivre(altura)` acha um lugar livre (o `NomeCargo` já usa).
- **Tempo:** cada elemento entra na âncora da palavra, 0,2 a 0,5 s antes (`A.chave - 0.3`). Painel nunca vazio mais de 0,7 s. Cenas de 3 a 14 s.
- **Respiro:** até 3 ou 4 elementos por cena; título 84 a 110 px; texto a partir de 54 px; até 3 linhas por bloco.
- **CTA:** entra sozinho na âncora `cta` (ou nos últimos 3,5 s), com o rosto em tela cheia; a última cena de painel termina antes.
- **Imagens:** prints e fotos da própria pessoa em `remotion/public/img/`. Pessoas e empresas citadas: foto livre da Wikipédia/Wikimedia Commons com crédito. Material oficial de terceiros (pôster, capa, logo): só se ela enviar.

### 4.9b Efeitos sonoros (se ela escolheu)
Os sons vêm do **sfx-kit** (github.com/wyzowl/sfx-kit): 320 sons com licença CC0 (livre, inclusive para uso comercial), já em `~/kit/sfx-kit`. Cada som tem o ponto exato de sincronia e o nível medido.
1. Leia `~/kit/sfx-kit/GUIDE.md` (tabela "On screen") e escolha pelo que acontece na tela. Por exemplo:
   - texto ou card aparecendo: `pop-small-in`;
   - lista item a item: `tone-step-1` a `tone-step-5`;
   - troca de cena: `whoosh-medium-soft`;
   - número contando: `data-countup-medium`, depois `data-number-land`;
   - acerto: `notification-success-soft`; erro: `notification-error-soft`;
   - zoom de ênfase: `move-zoom-in`.

   Em vídeo com fala, prefira as versões `soft` e `subtle`.
2. **Pouco é mais.** Som só onde importa: a conclusão de uma ideia, um número, a troca de cena. Numa sequência de itens iguais, só o primeiro ganha som. Nunca dois sons a menos de 1 s.
3. Escreva a lista no `projeto.json` e rode o script:
```json
"sons": [["numero", "data-number-land"], [12.4, "whoosh-medium-soft"]], "sonsIntensidade": "discreto"
```
```bash
python3 ~/kit/scripts/04c_sons.py projeto.json
```
O primeiro item é a chave de uma âncora (ou o segundo na linha do tempo já cortada).

**Regra obrigatória: todo som fica abaixo da voz.** São no mínimo 8 dB abaixo, e 12 dB quando o som toca junto com a fala. O script mede a voz em volta de cada som e baixa o que for preciso, nunca aumenta, e pula os sons que cobrem a fala. "marcante" deixa os sons um pouco mais presentes, ainda abaixo da voz. Confira na prévia: se algum som chamar mais atenção que a fala, baixe ou tire.

### 4.10 Conferir antes de gerar (obrigatório)
```bash
cd remotion
node verificar.mjs                 # precisa terminar com "OVL total 0"
node stills.mjs out/st --cenas     # início, meio e fim de cada cena
```
O verificador lista tudo que encosta em outra coisa, inclusive o rosto já com zoom e as animações de entrada, e o que sai da tela (`OVL 12.3s a 14.0s :: card X legenda`). Corrija até zerar. Monte uma folha de contato com as fotos e **olhe**: rosto cortado, legenda na boca, texto cortado ou ilegível, painel vazio, estilo diferente das referências.

### 4.11 Prévia de 20 s (SEMPRE, e esperar o OK)
```bash
node render.mjs out/previa.mp4 --previa      # primeiros 20 s, metade do tamanho, ~1 min
```
Mande a prévia com 1 linha do que observar (cortes, luz, legenda, animações, zooms, sons). **O vídeo final só começa depois do OK.** Ajustes de estilo pedidos aqui valem para o vídeo todo. Nunca gere a prévia junto com outro render.

### 4.12 Vídeo final e entrega
```bash
mkdir -p ../saida && (setsid nohup node render.mjs ../saida/<nome>.mp4 > ../render.log 2>&1 < /dev/null &)
```
Antes de começar, diga quanto vai demorar (o `00_tempo.py` dá a conta) e que ela pode fechar a conversa: o vídeo continua sendo gerado. Sai na resolução do bruto automaticamente (o `03_legenda.py` grava a escala). Acompanhe o log (porcentagem e horário) e atualize a previsão. Confira com `ffprobe` (resolução e fps iguais ao bruto, áudio e vídeo com a mesma duração, e **no máximo 2:59 se for vídeo curto**) e assista a 3 ou 4 pontos.
Entregue:
- O MP4 na conversa (SendUserFile) e na pasta `final/` dela (`device_commit_files`, até ~30 MB por arquivo; acima disso, divida com `split -b 31000000`, grave as partes, junte lá com `cat` e confira o md5).
- A legenda `trabalho/legenda.srt` e o `CREDITOS.txt` (se houver fotos de terceiros).
- Uma sugestão de descrição do post (gancho em 1 a 2 frases e até 5 hashtags do tema), em bloco de código.
- Anote em `<pasta do vídeo>/projeto.md` o que foi decidido. **Guarde o render entregue em `saida/`**: é a base dos ajustes.

### 4.13 Ajustes depois da entrega (sem gerar tudo de novo)
Só texto, cor ou posição de animação: edite o `cenas.tsx`, confira (4.10) e gere só o trecho, como abaixo, com `--extra`. Novo corte:
```bash
# 1) acrescente em "remove" (o minuto que ela cita é do vídeo cortado: converta para o bruto pelo trabalho/edl.json)
python3 ~/kit/scripts/02_cortar.py projeto.json
python3 ~/kit/scripts/06_ajuste_plano.py trabalho/edl_v1.json trabalho/edl.json remotion/src/cenas.tsx [--extra <ini>-<fim>]
python3 ~/kit/scripts/03_legenda.py projeto.json
cd remotion && node render.mjs ../saida/v2.mp4 --janelas ../trabalho/plan.json && cd ..
python3 ~/kit/scripts/07_emendar.py saida/<render anterior>.mp4 saida/janelas saida/<nome>_v2.mp4
```
A correção é feita só na parte que mudou:
1. **Corte:** o vídeo foi montado em pedaços (`trabalho/segs/`, um por trecho mantido do bruto). O `02_cortar.py` refaz só os pedaços que o corte novo mudou, reaproveita os outros e o áudio limpo, e junta tudo de novo.
2. **Animações:** o `06_ajuste_plano.py` muda só os horários do `cenas.tsx` para a linha do tempo nova (valores, como o número final de um `Numero`, ficam iguais) e calcula as janelas que mudaram, com 2 s de margem em cada emenda.
3. **Geração:** o `render.mjs --janelas` gera só essas janelas.
4. **Emenda:** o `07_emendar.py` junta as janelas ao vídeo anterior, quadro a quadro, com o áudio novo.

Antes de entregar, confira com `ffprobe` que vídeo e áudio têm a mesma duração e olhe 2 ou 3 quadros em volta de cada emenda. `--extra` (segundos da linha nova) cobre cenas cujo desenho mudou. Depois copie `edl.json` para `edl_v1.json` e o novo render passa a ser o "anterior". Frase que ela esqueceu de gravar: 5.8.

## Passo 5. Vídeo sem você aparecer (voz clonada no Voice Studio)

**Quando entra:** a pessoa pede um vídeo e **não manda vídeo nem pasta** ("cria um vídeo sobre X", "transforma este artigo em vídeo", "faz um vídeo com este roteiro"). É um vídeo sem ela aparecer: a voz dela é clonada no Voice Studio e a tela inteira vira animação na marca dela. Faça antes as perguntas 1 e 2 e o passo 3 (marca e referências valem igual) e venha para cá. Também entra quando ela **esqueceu de gravar uma frase** num vídeo gravado (5.8).

| Peça | Em uma frase | Quem cuida |
|---|---|---|
| Voice Studio | O "estúdio de voz": programa grátis que clona a sua voz a partir de 20 s de gravação e lê o roteiro com ela, tudo no seu computador | você instala uma vez (5.2) |
| PocketTTS | O motor de voz que o Voice Studio usa aqui: fala português, roda sem placa de vídeo e permite uso comercial (licença CC-BY-4.0) | instalado dentro do Voice Studio |

**Regras da voz (obrigatórias):**
- **Só a voz da própria pessoa,** ou de alguém que autorizou por escrito. Pergunte e confirme antes. Nunca clone a voz de terceiros, famosos ou políticos.
- **O áudio de referência da voz nunca sai do computador dela.** A clonagem acontece no Voice Studio; para a nuvem vêm só os áudios das frases.
- Os áudios gerados ficam na nuvem só enquanto o vídeo está em ajuste; **depois da aprovação final, apague tudo da nuvem** e confirme com `find`.
- O MP4 final leva a marcação de voz gerada por IA nos metadados (5.7). Lembre a pessoa de ativar o rótulo de "conteúdo gerado por IA" da plataforma, que TikTok e Instagram pedem para voz realista gerada por IA.
- **Motor com licença comercial:** PocketTTS (CC-BY-4.0) ou VoxCPM2 (Apache-2.0, melhor com placa NVIDIA). **Nunca o OmniVoice, motor padrão do Voice Studio, porque a licença dele não permite uso comercial.**

### 5.1 Pergunta: já tem o Voice Studio?
Mostre a previsão de tempo (`python3 ~/kit/scripts/00_tempo.py projeto.json --voz <segundos> --animacoes [--primeira-vez]`, com `{"duracao": <segundos>, "out_w": 1080, "out_h": 1920}` no projeto.json) e pergunte:
> **Para o vídeo sem você aparecer, eu uso a sua voz clonada. Você já tem o Voice Studio instalado com a sua voz?**
> - Ainda não: quero instalar (uns 35 min, só uma vez) *(recomendado)*
> - Já tenho, com a minha voz salva
> - Prefiro gravar a narração eu mesmo no celular (sem clonar; você grava só o áudio e eu sigo do 5.4)
> - Meu computador é um Mac com chip Intel *(o Voice Studio não roda nele: ofereça gravar a narração)*

### 5.2 Instalar o Voice Studio (guiado, uma vez)
Diga antes: *"O Voice Studio é um programa grátis e de código aberto (github.com/debpalash/VoiceStudio). Ele roda no seu computador e precisa de uns 10 GB livres. A instalação leva uns 20 a 35 minutos, quase tudo download."*
1. **Baixar:** página https://github.com/debpalash/VoiceStudio/releases/latest
   - **Windows 10/11:** o arquivo `VoiceStudio-<versão>-win-x64.exe`. Dois cliques e "Avançar"; instala só para o usuário, sem precisar de administrador.
   - **Mac com chip Apple (M1 a M4), macOS 13.3 ou mais novo:** o `.dmg`, ou no Terminal `brew tap debpalash/tap && brew trust --cask debpalash/tap/voicestudio && brew install --cask debpalash/tap/voicestudio`. Se o Mac bloquear a abertura, Ajustes do Sistema > Privacidade e Segurança > "Abrir assim mesmo".
   - Ofereça baixar pelo navegador do app, pedindo permissão antes e dizendo nome, origem e tamanho do arquivo.
2. **Primeira abertura:** o próprio app baixa o Python, o FFmpeg e o que precisa (10 a 20 min). Deixe terminar.
3. **Conta no Hugging Face (grátis):** o PocketTTS é liberado mediante aceite dos termos. Ela cria a conta em https://huggingface.co/join, abre https://huggingface.co/kyutai/pocket-tts e clica em aceitar. Depois cria um token de leitura (Settings > Access Tokens > "Read") e cola no Voice Studio, nas configurações do Hugging Face (ou no terminal: `voicestudio settings hf-token set --stdin`).
4. **Ativar o PocketTTS:** no app, Model Catalogue > PocketTTS > **Install** e aceitar a licença. Com placa NVIDIA, pode instalar também o VoxCPM2 (mais natural, mais lento sem placa de vídeo).
5. **Testar:** abrir um terminal novo e rodar `voicestudio --help`. Se o comando não for encontrado, feche e abra o terminal de novo (o instalador acabou de colocar o comando no PATH).

### 5.3 Clonar a voz (uma vez)
1. **Gravar a referência:** de 20 a 30 s falando naturalmente, como nos vídeos, num lugar silencioso, com o celular a um palmo da boca. Sem música e sem eco. Salvar em `Videos com Claude/_VOZ/minha-voz.wav` (ou .m4a). **Esse arquivo não vem para a nuvem.**
2. **Clonar:** no app, na área de clonagem de voz, escolher o arquivo, dar o nome **Minha voz**, idioma português, motor PocketTTS, e confirmar que a voz é dela. Pelo terminal: `voicestudio voices clone --name "Minha voz" --audio "<caminho do arquivo>" --language pt --engine pockettts`.
3. **Ouvir um teste:** `voicestudio speak --voice "Minha voz" --engine pockettts --language pt "Testando a minha voz clonada." -o teste.wav`. Se não soou como ela, regrave a referência (mais limpa e mais longa) e clone de novo.

### 5.4 Roteiro em atos (CHECKPOINT: esperar o OK)
Pergunte a pergunta 3 (vídeo curto?, 4.1) antes de escrever. Com o tema, o material ou o roteiro dela, monte `atos.json` (modelo no `08_voz.py`) em atos: **gancho (até 3 s)**, contexto, 2 a 4 ideias, fechamento e chamada final. Regras do texto falado:
- uma frase por item, curta (até ~15 palavras);
- números por extenso ("dois mil e vinte e seis"); siglas como se fala ("inteligência artificial", não "IA"). Na legenda, os números voltam para dígitos com `corrections` (4.8);
- nada que a fonte não confirme.
Calcule a duração (~2,5 palavras por segundo) e, se for vídeo curto, mantenha em até 2:59. Mostre o roteiro e espere o OK.
Se ela vai **gravar a narração no celular** (5.1): mande o roteiro, peça um áudio só (sem música, lugar silencioso), coloque-o como `narracao.wav` e pule para o 5.6.

### 5.5 Gerar a narração no computador dela
```bash
python3 ~/kit/scripts/08_voz.py frases atos.json voz      # voz/frases/001.txt... + gerar_voz.bat (Windows) e gerar_voz.command (Mac)
```
Grave a pasta `voz/` dentro da pasta do vídeo dela (`device_commit_files`) e explique:
- **Windows:** dois cliques em `gerar_voz.bat`. Uma janela mostra "Gerando frase 3 de 18..." e termina com "Pronto!".
- **Mac:** abrir o Terminal, arrastar o `gerar_voz.command` para a janela e apertar Enter (ou `bash gerar_voz.command`).
- Tempo: o PocketTTS gera mais rápido que a duração do áudio na maioria dos computadores; conte de 1 a 3 min por minuto de narração.

### 5.6 Conferir e montar o "bruto" sem rosto
Traga `voz/audios/` (`device_stage_files`) e rode:
```bash
python3 ~/kit/scripts/08_voz.py juntar atos.json voz ~/kit/ggml-small-q5_1.bin   # confere cada frase com o Whisper
```
Frase com "REFAZER" (palavra trocada, pulada ou repetida): peça para ela apagar só aquele `audios/NNN.wav` e rodar o `gerar_voz` de novo (ele gera só o que falta; cada vez sai um pouco diferente). Se a mesma frase errar duas vezes, reescreva de leve. Com tudo certo, monte o projeto (4.0) usando a narração no lugar do vídeo:
```bash
python3 ~/kit/scripts/08_voz.py video voz/narracao.wav bruto.mp4 1080 1920 30 "<cor de fundo da marca>"
echo '{"source": "bruto.mp4", "work": "trabalho", "semRosto": true, "audio_tratado": true}' > projeto.json
```
Depois siga o passo 4 a partir do 4.1b, com estas diferenças: **animações são obrigatórias** (são a imagem do vídeo), não há luz para ajustar, não há retomadas para cortar e **não rode o 4.7 (rosto)**. No `cenas.tsx` use sempre `layout: 'cheia'` e posicione tudo dentro de `AREA.livre` (a tela toda acima da legenda). Troque algo na tela a cada 2 a 3 s: é o que segura quem assiste quando não há rosto.

### 5.7 Entrega (além do 4.12)
Marque a voz sintética nos metadados:
```bash
ffmpeg -i saida/<nome>.mp4 -c copy -metadata comment="Narração com voz sintética (clonada da própria autora/autor, com consentimento)" -movflags +faststart saida/<nome>_final.mp4
```
Lembre do rótulo de IA da plataforma. **Depois da aprovação final:** apague da nuvem `voz/`, `narracao.wav`, `bruto.mp4` e os renders (`rm -rf`) e confirme com `find / -name "narracao*" -not -path "/proc/*" 2>/dev/null`. Avise em 1 linha que apagou.

### 5.8 Frase esquecida num vídeo gravado
Se no plano (4.4) ela disser que esqueceu de falar algo: escreva a frase, gere só ela no Voice Studio (5.5 com um `atos.json` de uma fala) e encaixe:
```bash
python3 ~/kit/scripts/09_inserir_trecho.py projeto.json voz/audios/001.wav <segundo do bruto onde entra>
```
O ponto vai para o silêncio mais próximo, o volume é igualado ao da voz gravada e o original fica em `bruto_original.mp4`. Como a imagem dela fica parada durante a frase, **cubra esse trecho com uma cena `semRosto: true`** (tela inteira de animação, âncora numa palavra da frase). Refaça a transcrição (4.3), porque os tempos depois do encaixe mudaram. Tempo extra: ~5 min, mais uma transcrição.

---

## Prender a atenção (boas práticas de retenção)

O que segura a pessoa no vídeo curto, para usar **no estilo das referências dela** (a intensidade vem do `estilo-animacao.json`):
- **Os primeiros 3 segundos decidem.** Abra com o elemento mais forte já no primeiro quadro (pergunta, número, promessa, resultado) e o rosto visível. Nada de "oi, gente" nem logo de abertura: corte a introdução.
- **Algo muda na tela a cada 1,5 a 3 s:** corte, zoom, texto novo, troca de layout. Não é corte frenético; é não deixar a imagem parada.
- **Zooms:** zoom alternado nos cortes esconde o "pulo" da emenda; zoom de ênfase (~10 a 25%) na palavra-chave, número ou punchline; aproximação lenta nos trechos longos de rosto. Use 2 ou 3 tipos de quebra de padrão com propósito, não todos ao mesmo tempo.
- **Legenda em tudo,** com a palavra-chave destacada: muita gente assiste sem som. Fora da faixa de baixo da tela (15 a 20% finais), que é coberta pelos botões do app.
- **Uma ideia por cena** e chamada final clara, com o rosto em tela cheia.

---

## Regras de ouro (erros que já aconteceram)

1. **Qualidade original:** a saída tem a resolução do bruto (4K sai em 4K). Nunca reduza em silêncio; só o fps pode cair de 60 para 30, com a aprovação da pessoa.
2. **Retomadas:** duas frases que começam iguais = a primeira está errada, fica a segunda. Palavra duplicada: fica a segunda. Cortes sempre nos silêncios, nunca no meio de palavra (folga de 50 a 80 ms).
3. **Prévia de 20 s sempre,** e o vídeo final só depois do OK.
4. **Rosto nunca cortado nem coberto,** em nenhum layout e em nenhum zoom. Rode o 4.7 em todo vídeo.
5. **Legenda nunca no rosto,** sempre por último, acima de tudo, fora da faixa de botões do app.
6. **Nada sobreposto, nem por 1 quadro.** Verificador (4.10) obrigatório antes de qualquer render.
7. **Legível sempre:** contraste checado em toda marca; texto e legenda em fonte sem serifa legível.
8. **Estilo da pessoa:** animações conforme as referências e a marca dela, nunca o estilo de outra pessoa ou de outras skills.
9. **Sincronia:** o `02_cortar.py` corta no quadro exato e o áudio por amostra, um único encode no fim (cortar com AAC por pedaço já atrasou 0,7 s em 52 cortes).
10. **Um render por vez** e processos longos destacados (`setsid nohup ... &`). Para parar, use o PID; nunca `pkill -f` com um nome que aparece no próprio comando.
11. **Ajuste pontual não gera o vídeo inteiro de novo** (4.13): refaz só os pedaços do corte e as janelas que mudaram, e emenda no vídeo anterior. Guarde o render entregue, o `edl_v1.json` e a pasta `trabalho/segs/` até a aprovação final (depois apague a pasta: em 4K ela tem vários GB).
12. **4K:** `media/base.mp4` fora de `public/` com link, patch aplicado (o `comum.mjs` avisa se faltar). Sem isso o disco enche e o render morre.
13. **O ambiente na nuvem pode reiniciar sem aviso.** Veja o que sobreviveu antes de refazer. Entregas, marca e referências ficam na pasta da pessoa; o kit se recria do Anexo.
14. **Direitos:** fotos livres com crédito; material oficial de terceiros só com arquivo enviado pela pessoa.
15. **Duração antes do plano:** pergunte se é vídeo curto (TikTok/Instagram) antes de planejar. Vídeo curto termina em até 2:59, porque acima de 3 min essas plataformas entregam menos.
16. **Luz:** pergunte junto das etapas opcionais, logo depois da duração, mostrando o original e os estilos lado a lado. A correção parte da cena e da linha de pele (vale para todos os tons de pele); nunca clareie pele escura até um brilho fixo. Luz boa: recomende não mexer.
17. **Sons sempre abaixo da voz:** efeito sonoro só se ela quiser, nivelado pelo `04c_sons.py` (pelo menos 8 dB abaixo da voz, 12 dB quando toca junto com a fala). Pouco é mais.
18. **Voz clonada só com consentimento:** só a voz da própria pessoa (ou autorizada por escrito). A referência nunca sai do computador dela, o motor tem licença comercial (nunca o OmniVoice) e os áudios são apagados da nuvem depois da aprovação.
19. **Tempo sempre à vista:** previsão do início ao fim no começo, quanto cada opção soma na pergunta, quanto leva antes de cada etapa longa e atualização pelo log durante o corte e a geração.

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| `Compositor quit with signal SIGKILL` | Falta de memória: confira se não há outro render (`pgrep -x node`) e rode de novo |
| "FALTA O PATCH DE 4K" | `cd ~/kit/remotion && python3 ../scripts/patch_remotion_local.py` |
| `Cannot find module './marca.json'` ou `data.json` | Rode o `04_marca.py` antes de qualquer `node` |
| Fonte "não existe no Google Fonts/npm" | Escolha uma gratuita parecida e conte para a pessoa |
| Contraste BAIXO | Ajuste a cor dentro do mesmo tom até passar; nunca siga com texto ilegível |
| "Nenhum rosto encontrado" | Sem rosto: só "cheia". Perfil ou óculos escuros: meça a caixa num quadro e grave `layout.rosto` |
| Retomada não detectada | Leia o transcript procurando frases que recomeçam; rode o `01b_repeticoes.py` |
| "ÂNCORA NÃO ENCONTRADA" | A frase precisa existir igual no texto final do `03_legenda.py`. Use 2 a 4 palavras únicas |
| Whisper errando muito | Nomes difíceis no 4º argumento; se não bastar, modelo medium (1.4) |
| Vídeo maior que 400 MB | Divida no computador da pessoa (4.0) |
| Pele alaranjada ou "cara de filtro" | Estilo natural ou `--forca 0.6` (4.1c) |
| Granulado depois de clarear | Normal em vídeo muito escuro (o corte já suaviza). Dica para a próxima: luz de frente |
| A luz muda no meio do vídeo (nuvem, lâmpada) | O `02a_luz.py` detecta e o corte nivela por trecho; confira na prévia |
| Som mais alto que a fala na prévia | Rode o `04c_sons.py` de novo (ele mede a voz); troque por uma versão `soft` ou tire o som |
| `voicestudio` não é reconhecido no terminal | Feche e abra o terminal (o instalador acabou de colocar o comando no PATH) |
| PocketTTS: "license not accepted" | No app: Model Catalogue > PocketTTS > aceitar; e aceitar os termos em huggingface.co/kyutai/pocket-tts com a conta do token |
| A voz clonada não parece a pessoa | Regravar a referência: 20 a 30 s, lugar silencioso, fala natural, sem música |
| "REFAZER" no `08_voz.py juntar` | Apagar só aquele `audios/NNN.wav` e rodar o `gerar_voz` de novo; errou 2 vezes, reescrever a frase |

---

## Anexo: arquivos do kit

Recrie cada arquivo exatamente como abaixo, com a ferramenta Write: `scripts/*` em `~/kit/scripts/`, `remotion/*` em `~/kit/remotion/` (mantendo `src/`). Depois `cd ~/kit/remotion && npm install && python3 ../scripts/patch_remotion_local.py`. O `cenas.tsx` é só um modelo: em cada vídeo ele é reescrito.

### `projeto.json` (modelo, um por vídeo)
```json
{
  "source": "bruto.mp4", "work": "trabalho", "remotion": "remotion",
  "fps": 30, "out_w": 2160, "out_h": 3840, "upscaled": false,
  "min_silence": 0.25, "pad_pre": 0.05, "pad_post": 0.08,
  "remove": [[12.4, 14.1]],
  "corrections": [["o Cloud vai", "o Claude vai"]],
  "anchors": {"ideia": "editar conversando", "cta": "me segue"},
  "deepfilter": "/root/kit/deep-filter", "audio_tratado": false,
  "duracaoMax": 179,
  "sons": [], "sonsIntensidade": "discreto", "semRosto": false,
  "order": [],
  "layout": {}
}
```
`out_w`/`out_h` = resolução do bruto (no exemplo, 4K em pé). `duracaoMax` = 179 (2:59) para TikTok/Instagram, 0 para sem limite (resposta do 4.1). `remove` = trechos a cortar, em segundos do bruto (inclua os de `trabalho/retomadas.json` aprovados). `order` (opcional) = blocos do bruto na ordem de saída, para encaixar um trecho gravado depois. `upscaled: true` quando o bruto for menor que 1080x1920. `layout` é preenchido pelo `03b_enquadramento.py`. `hald`, `luz` e `luz_variacao` são gravados pelo `02a_luz.py --usar` (4.1c). `sons` = efeitos sonoros (4.9b). `semRosto: true` = vídeo sem a pessoa (passo 5).

### `scripts/00_checar.sh`
````bash
#!/usr/bin/env bash
# Confere (e instala, quando falta) tudo o que a edição usa NO AMBIENTE NA NUVEM do Claude.
# Uso: bash scripts/00_checar.sh <pasta_do_kit>     (ex.: bash scripts/00_checar.sh ~/kit)
# Não instala nada no computador da pessoa. Imprime uma tabela OK / INSTALADO / FALTA.
KIT="${1:-$HOME/kit}"; mkdir -p "$KIT"
ok()   { printf "  %-14s OK         %s\n" "$1" "$2"; }
inst() { printf "  %-14s INSTALADO  %s\n" "$1" "$2"; }
falta(){ printf "  %-14s FALTA      %s\n" "$1" "$2"; }
echo "Ferramentas de edição:"

# ffmpeg: a "tesoura e cola" de vídeo e áudio
if command -v ffmpeg >/dev/null; then ok ffmpeg "$(ffmpeg -version | head -1 | cut -d' ' -f3)"
else (apt-get install -y -qq ffmpeg >/dev/null 2>&1 || sudo apt-get install -y -qq ffmpeg >/dev/null 2>&1) && inst ffmpeg "" || falta ffmpeg "instalar ffmpeg"; fi

# Node.js 22+: roda o Remotion (animações)
NV=$(node -v 2>/dev/null | sed 's/v//; s/\..*//')
if [ -n "$NV" ] && [ "$NV" -ge 22 ]; then ok node "$(node -v)"; else falta node "precisa de Node 22+ (https://nodejs.org)"; fi

# Python + bibliotecas: Whisper (transcrição), imagens e detecção de rosto
if command -v python3 >/dev/null; then ok python "$(python3 -V | cut -d' ' -f2)"; else falta python "precisa de Python 3.10+"; fi
if python3 -c "import pywhispercpp, numpy, PIL, cv2" 2>/dev/null; then ok "libs python" "pywhispercpp numpy pillow opencv"
else pip install -q --break-system-packages pywhispercpp==1.5.1 numpy pillow opencv-python-headless >/dev/null 2>&1 \
  || pip install -q pywhispercpp==1.5.1 numpy pillow opencv-python-headless >/dev/null 2>&1
  python3 -c "import pywhispercpp, numpy, PIL, cv2" 2>/dev/null && inst "libs python" "pywhispercpp numpy pillow opencv" || falta "libs python" "pip install pywhispercpp==1.5.1 numpy pillow opencv-python-headless"; fi

# Detector de rosto (para nenhuma animação cobrir o rosto). O OpenCV 5 não traz mais o arquivo: baixa do GitHub
HC="$KIT/haarcascade_frontalface_default.xml"
if [ -s "$HC" ] || python3 -c "import cv2,os,sys; sys.exit(0 if os.path.exists(cv2.data.haarcascades+'haarcascade_frontalface_default.xml') else 1)" 2>/dev/null; then ok "detector rosto" ""
else curl -sSL -o "$HC" https://raw.githubusercontent.com/opencv/opencv/4.x/data/haarcascades/haarcascade_frontalface_default.xml && [ -s "$HC" ] && inst "detector rosto" "$HC" || falta "detector rosto" "sem ele, medir o rosto à mão"; fi

# DeepFilterNet: tira ruído de fundo da voz (binário único, baixado do GitHub)
DF="$KIT/deep-filter"
if [ -x "$DF" ]; then ok deepfilternet "$DF"
else curl -sSL -o "$DF" https://github.com/Rikorose/DeepFilterNet/releases/download/v0.5.6/deep-filter-0.5.6-x86_64-unknown-linux-musl 2>/dev/null && chmod +x "$DF" \
  && "$DF" --version >/dev/null 2>&1 && inst deepfilternet "$DF" || { rm -f "$DF"; falta deepfilternet "opcional: sem ele o áudio usa um filtro mais simples"; }; fi

# Navegador para o Remotion desenhar os quadros
CH=$(find /opt/pw-browsers ~/.cache/ms-playwright -maxdepth 3 -type f \( -name headless_shell -o -name chrome-headless-shell \) 2>/dev/null | head -1)
if [ -n "$CH" ]; then ok navegador "$CH"; echo "$CH" > "$KIT/navegador.txt"
else echo "" > "$KIT/navegador.txt"; ok navegador "o Remotion baixa o dele no primeiro uso (npx remotion browser ensure)"; fi

# Efeitos sonoros (opcionais): sfx-kit, 320 sons CC0 com ponto de sincronia e nível medido (github.com/wyzowl/sfx-kit)
SK="$KIT/sfx-kit"
if [ -s "$SK/sounds.json" ]; then ok "efeitos sonoros" "$(ls "$SK"/sounds/*/*.wav | wc -l) sons"
else git clone -q --depth 1 https://github.com/wyzowl/sfx-kit.git "$SK" 2>/dev/null && [ -s "$SK/sounds.json" ] && inst "efeitos sonoros" "$SK" || falta "efeitos sonoros" "opcional: sem eles o vídeo sai sem sons"; fi

# Modelo do Whisper: o único item que a PESSOA baixa (o ambiente na nuvem não acessa o Hugging Face)
M=$(ls "$KIT"/ggml-*.bin 2>/dev/null | head -1)
if [ -n "$M" ]; then ok whisper "$(basename "$M") ($(du -m "$M" | cut -f1) MB)"
else falta whisper "baixar ggml-small-q5_1.bin (190 MB) e trazer para $KIT"; fi
echo "Núcleos: $(nproc) | Disco livre: $(df -h "$KIT" | awk 'NR==2{print $4}')"
````

### `scripts/00_tempo.py`
````python
#!/usr/bin/env python3
"""Previsão de tempo da edição, etapa por etapa e do início ao fim (para a pessoa decidir e saber quanto falta).
Uso: python3 00_tempo.py projeto.json [--animacoes] [--luz] [--ruido] [--sons] [--voz SEGUNDOS] [--primeira-vez] [--json]
  --voz SEGUNDOS: vídeo sem a pessoa (ou frase esquecida), com N segundos de narração gerada no Voice Studio
  --ruido: a luz vai clarear muito (o corte suaviza o granulado e fica mais lento)
Sem bruto ainda (vídeo só com voz): passe "duracao" e "out_w"/"out_h" no projeto.json.
Os números vêm de vídeos reais em 2 núcleos; com mais núcleos o corte e a geração ficam mais rápidos.
Durante o corte e a geração, refaça a conta pelo log (porcentagem x tempo passado) e avise se mudar."""
import json, os, subprocess, sys
args = sys.argv[1:]; cfg = json.load(open(args[0])); tem = lambda k: k in args
src = cfg.get('source', 'bruto.mp4')
if os.path.exists(src):
    D = float(subprocess.check_output(['ffprobe', '-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', src]))
else:
    D = float(cfg.get('duracao', 60))
d = D * 0.85                                     # o corte de silêncios e erros tira ~15%
if cfg.get('duracaoMax'): d = min(d, cfg['duracaoMax'])
if 'out_w' not in cfg and os.path.exists(src):   # antes do 4.1d: usa a resolução do próprio bruto
    wh = subprocess.check_output(['ffprobe', '-v', 'error', '-select_streams', 'v:0', '-show_entries', 'stream=width,height', '-of', 'csv=p=0', src]).decode().split(',')
    cfg['out_w'], cfg['out_h'] = sorted(int(v) for v in wh[:2])
px = cfg.get('out_w', 1080) * cfg.get('out_h', 1920) / (1080 * 1920)   # 4K = 4x os pixels de 1080p
nuc = max(1, os.cpu_count() or 2); acel = 2 / min(nuc, 4)               # medido em 2 núcleos
fps = cfg.get('fps', 30) / 30
# segundos de processamento por segundo de vídeo (2 núcleos)
CORTE = (1.0 + 2.43 * (px - 1)) * fps * acel     # 1080p ~1 s/s; 4K ~8 s/s (inclui limpar o áudio)
GERAR = (3.5 + 11 * (px - 1)) * fps * acel      # 1080p ~3,5 s/s; 4K ~37 s/s
voz = float(args[args.index('--voz') + 1]) if tem('--voz') else 0
E = []   # (etapa, minutos, quem)
if tem('--primeira-vez'):
    E += [('Preparar as ferramentas na nuvem', 5, 'Claude'), ('Baixar o Whisper (190 MB)', 3, 'você'),
          ('Identidade visual (cores, fontes, logo)', 10, 'juntos'), ('Referências e estilo de animação', 15, 'juntos')]
if voz:
    if tem('--primeira-vez'): E += [('Instalar o Voice Studio e preparar a sua voz (só 1 vez)', 35, 'você, com o Claude guiando')]
    E += [('Roteiro em atos (escrever e aprovar)', 10, 'juntos'),
          ('Gerar a narração no Voice Studio', max(2, voz / 60 * 2), 'seu computador'),
          ('Conferir a narração frase por frase', max(1, voz / 60 * 1.5), 'Claude')]
else:
    E += [('Trazer o vídeo para a nuvem', max(1, D / 60), 'Claude')]
E += [('Transcrever (o texto do que foi falado)', max(1, D * 0.6 / 60 * acel), 'Claude'),
      ('Plano de cortes (você aprova)', 4 if voz else 8, 'juntos')]
if tem('--luz'): E += [('Luz e cor: analisar e escolher o estilo', 3, 'juntos')]
corte = D * CORTE * (1.2 if tem('--luz') else 1) * (1.8 if tem('--ruido') else 1)
E += [('Cortar, limpar o áudio' + (' e corrigir a luz' if tem('--luz') else ''), corte / 60, 'Claude'),
      ('Legenda' if voz else 'Rosto e legenda', 2, 'Claude')]
if tem('--animacoes'): E += [('Animações: montar as cenas e conferir sobreposição', 15 + d / 60 * 3, 'Claude')]
if tem('--sons'): E += [('Efeitos sonoros: escolher e nivelar abaixo da voz', 6, 'Claude')]
E += [('Prévia de 20 s (você aprova)', 3, 'juntos'), ('Gerar o vídeo final', d * GERAR / 60, 'Claude'), ('Conferir e entregar', 4, 'Claude')]
tot = sum(m for _, m, _ in E)
fmt = lambda m: f'{m:.0f} min' if m < 60 else f'{int(m // 60)}h{int(m % 60):02d}'
if tem('--json'): print(json.dumps({'etapas': E, 'total_min': round(tot)})); sys.exit()
print(f'Vídeo de {D / 60:.1f} min ({cfg.get("out_w", 1080)}x{cfg.get("out_h", 1920)}), {nuc} núcleos:')
for e, m, q in E: print(f'  {e:58s} {fmt(m):>8s}   ({q})')
print(f'  {"TOTAL do início ao fim":58s} {fmt(tot):>8s}')
print('Extras, se escolhidos:', '; '.join(f'{n} +{fmt(m)}' for n, m in [
    ('animações', 15 + d / 60 * 3), ('luz', 3 + D * CORTE * 0.2 / 60), ('efeitos sonoros', 6)]))
````

### `scripts/01_transcrever.py`
````python
#!/usr/bin/env python3
"""O "ouvido" da edição: transcreve o vídeo com o tempo de cada palavra (Whisper / whisper.cpp + alinhamento DTW).
Uso: python3 01_transcrever.py <video> <modelo.bin> <pasta_trabalho> ["termos, nomes próprios, marcas do tema"]
Saídas: words.json (palavras com s/e em segundos do vídeo bruto), silences.json, transcript.md (frases)."""
import sys, os, json, re, subprocess
from pywhispercpp.model import Model
import _pywhispercpp as pw

video, model_path, work = sys.argv[1], sys.argv[2], sys.argv[3]
terms = sys.argv[4] if len(sys.argv) > 4 else ""
os.makedirs(work, exist_ok=True)
wav = os.path.join(work, "audio16k.wav")
subprocess.run(["ffmpeg", "-loglevel", "error", "-y", "-i", video, "-ac", "1", "-ar", "16000", wav], check=True)

# preset DTW precisa casar com o tamanho do modelo
name = os.path.basename(model_path).lower()
size = next((s for s in ["large-v3-turbo", "large-v3", "large-v2", "large-v1", "medium", "small", "base", "tiny"] if s in name), "small")
preset = {"tiny": "TINY", "base": "BASE", "small": "SMALL", "medium": "MEDIUM", "large-v1": "LARGE_V1",
          "large-v2": "LARGE_V2", "large-v3": "LARGE_V3", "large-v3-turbo": "LARGE_V3_TURBO"}[size]
aheads = getattr(pw.whisper_alignment_heads_preset, "WHISPER_AHEADS_" + preset)

m = Model(model_path, n_threads=max(2, os.cpu_count() or 2), redirect_whispercpp_logs_to=None,
          context_params={"dtw_token_timestamps": True, "dtw_aheads_preset": aheads, "flash_attn": False})
m.transcribe(wav, language=os.environ.get("IDIOMA", "pt"), token_timestamps=True,
             initial_prompt="Então, é... tipo, né. " + terms)   # os termos ajudam o Whisper a acertar nomes e marcas
ctx = m._ctx
toks = []
for s in range(pw.whisper_full_n_segments(ctx)):
    for k in range(pw.whisper_full_n_tokens(ctx, s)):
        d = pw.whisper_full_get_token_data(ctx, s, k)
        t = pw.whisper_full_get_token_text(ctx, s, k)
        if isinstance(t, bytes): t = t.decode("utf-8", "replace")
        if t.startswith("[_") or t.startswith("<|"): continue
        toks.append({"t": t, "dtw": d.t_dtw / 100, "p": d.p})

words = []
for t in toks:
    if t["t"].startswith(" ") or not words: words.append({"w": t["t"].strip(), "s": t["dtw"], "p": t["p"]})
    else: words[-1]["w"] += t["t"]; words[-1]["p"] = min(words[-1]["p"], t["p"])
words = [w for w in words if w["w"]]

# silêncios reais do áudio (fonte da verdade para cortes)
out = subprocess.run(["ffmpeg", "-hide_banner", "-i", wav, "-af", "silencedetect=n=-35dB:d=0.18", "-f", "null", "-"],
                     capture_output=True, text=True).stderr
st = [float(x) for x in re.findall(r"silence_start: ([\d.]+)", out)]
en = [float(x) for x in re.findall(r"silence_end: ([\d.]+)", out)]
dur = float(subprocess.check_output(["ffprobe", "-v", "error", "-show_entries", "format=duration", "-of", "csv=p=0", video]))
if len(en) < len(st): en.append(dur)
sil = list(zip(st, en))

for i, w in enumerate(words):
    nxt = words[i + 1]["s"] if i + 1 < len(words) else dur
    e = nxt
    for a, b in sil:
        if w["s"] < a < nxt: e = a; break
    w["e"] = round(max(e, w["s"] + 0.08), 3); w["s"] = round(w["s"], 3); w["p"] = round(w["p"], 2)

json.dump(words, open(os.path.join(work, "words.json"), "w"), ensure_ascii=False, indent=0)
json.dump(sil, open(os.path.join(work, "silences.json"), "w"))
lines, cur = [], []
for i, w in enumerate(words):
    cur.append(w)
    if i + 1 == len(words) or words[i + 1]["s"] - w["e"] >= 0.15: lines.append(cur); cur = []
with open(os.path.join(work, "transcript.md"), "w") as f:
    for L in lines:  # * = palavra com baixa confiança (revisar)
        f.write(f'[{L[0]["s"]:07.2f}-{L[-1]["e"]:07.2f}] ' + " ".join(x["w"] + ("*" if x["p"] < 0.4 else "") for x in L) + "\n")
print(open(os.path.join(work, "transcript.md")).read())
````

### `scripts/01b_repeticoes.py`
````python
#!/usr/bin/env python3
"""Acha falas que o Whisper "engoliu": trechos com voz entre duas palavras da transcrição, onde não deveria haver fala.
É assim que aparecem repetições juntadas pelo Whisper ("qual é o próximo... qual é a próxima" virou só "qual é a próxima"),
hesitações ("Eeee") e retomadas.
Uso: python3 01b_repeticoes.py <pasta_trabalho> [edl.json]
  <pasta_trabalho> precisa ter words.json e audio16k.wav (gerados pelo 01_transcrever.py).
  edl.json (opcional): só mostra trechos que ficaram no vídeo cortado.
Saída: uma linha por suspeito, com o tempo do bruto, os segundos de fala sem palavra e o perfil de energia (50 ms) para achar o corte."""
import json, sys, wave
import numpy as np
W = sys.argv[1]
words = json.load(open(f'{W}/words.json'))
ranges = json.load(open(sys.argv[2]))['ranges'] if len(sys.argv) > 2 else None
w = wave.open(f'{W}/audio16k.wav'); sr = w.getframerate()
x = np.frombuffer(w.readframes(w.getnframes()), np.int16).astype(float) / 32768
db = lambda t: 20 * np.log10(np.sqrt((x[int(t * sr):int((t + 0.05) * sr)] ** 2).mean()) + 1e-9)
fala = lambda a, b: sum(1 for t in np.arange(a, b, 0.05) if db(t) > -30) * 0.05
mantido = lambda t: ranges is None or any(a <= t <= b for a, b in ranges)
n = 0
for i in range(len(words) - 1):
    a, b = words[i]['s'], words[i + 1]['s']
    if b - a <= 0.9 or not mantido(a + 0.3): continue
    sp = fala(a + 0.35, b - 0.05)                      # voz depois do fim provável da palavra atual
    if sp > max(0.45, 0.07 * len(words[i]['w']) + 0.3):
        n += 1
        perfil = ' '.join(f"{t:.2f}:{max(0, int(db(t) + 60))}" for t in np.arange(a - 0.2, b + 0.3, 0.05))
        print(f"SUSPEITO {a:7.2f} -> {b:7.2f} | {sp:.2f}s de fala sem palavra entre '{words[i]['w']}' e '{words[i + 1]['w']}'\n  energia: {perfil}\n")
print('suspeitos:', n)
````

### `scripts/01c_retomadas.py`
````python
#!/usr/bin/env python3
"""Acha RETOMADAS na transcrição: quando a pessoa começa uma frase, para e começa de novo, a PRIMEIRA tentativa é a errada
e a SEGUNDA (mais adiante no tempo) é a certa. Ex.: "a corda está azul... a corda está verde" -> corta "a corda está azul".
Também acha palavras duplicadas em sequência ("então então", "o o").
Regra: se dois trechos começam com as mesmas palavras a poucos segundos de distância, corta do início do 1º até o início do 2º.
Uso: python3 01c_retomadas.py <pasta_trabalho> [janela_s=12]
Saída: lista legível + trabalho/retomadas.json ([[ini, fim], ...] em segundos do bruto) para conferir e copiar em "remove"."""
import json, re, sys
W = sys.argv[1]; JAN = float(sys.argv[2]) if len(sys.argv) > 2 else 12
words = json.load(open(f'{W}/words.json'))
norm = lambda x: re.sub(r'[^\wà-ú]', '', x.lower())
w = [norm(x['w']) for x in words]
# palavras "vazias": duas delas sozinhas ("e o", "de um") se repetem naturalmente e não indicam retomada
VAZIAS = set('a o e é de do da dos das um uma uns umas que se em no na nos nas pra pro para por com mas ou eu tu ele ela isso esse essa ai aí né tipo então'.split())
cortes, usado = [], -1
for i in range(len(w) - 1):
    if i <= usado or not w[i]: continue
    achou = None
    if w[i] == w[i + 1] and words[i + 1]['s'] - words[i]['s'] < 1.5:          # palavra repetida colada: "então então"
        achou = (i + 1, 1)
    else:
        for k in (5, 4, 3, 2):                                                 # trecho repetido mais longo primeiro
            if i + k > len(w): continue
            seq = w[i:i + k]
            if k == 2 and all(x in VAZIAS for x in seq): continue
            if k <= 2 and len(''.join(seq)) < 6: continue
            j = i + k
            while j + k <= len(w) and words[j]['s'] - words[i]['s'] <= JAN:
                if w[j:j + k] == seq: achou = (j, k); break
                j += 1
            if achou: break
    if not achou: continue
    j, k = achou
    a = max(words[i - 1]['e'] if i else 0, words[i]['s'] - 0.08)              # começa no respiro antes da 1ª tentativa
    b = max(words[j - 1]['e'], words[j]['s'] - 0.06)                           # termina logo antes da 2ª (a certa)
    if b - a < 0.15: continue
    cortes.append([round(a, 2), round(b, 2)]); usado = j - 1
    ruim = ' '.join(x['w'] for x in words[i:j]); boa = ' '.join(x['w'] for x in words[j:j + k + 6])
    print(f'RETOMADA {a:7.2f} -> {b:7.2f} | corta: "{ruim}" | fica: "{boa}..."')
json.dump(cortes, open(f'{W}/retomadas.json', 'w'))
print('retomadas:', len(cortes), '-> trabalho/retomadas.json (conferir cada uma no plano: repetição de propósito, como "muito, muito", não se corta)')
````

### `scripts/02a_luz.py`
````python
#!/usr/bin/env python3
"""Luz e cor do vídeo: mede o bruto e monta 3 estilos de correção para a pessoa escolher (ou não mexer).
O que mede (em 16 quadros espalhados pelo vídeo):
 - exposição: brilho da cena e do rosto (escuro, claro demais, contraluz)
 - pretos lavados (cinza no lugar do preto) e partes estouradas (branco sem detalhe; isso não volta)
 - cor da luz: amarelada (lâmpada), azulada (dia nublado, luz fria), esverdeada (fluorescente), rosada
 - tom da pele: no vetorscópio toda pele, de qualquer cor, fica na mesma "linha de pele"; o desvio mostra se a cor está errada
 - variação da luz durante o vídeo (janela com nuvem passando, lâmpada que muda)
Estilos: natural (corrige só o que está errado), profissional (natural + contraste suave, pretos firmes e cor mais viva,
protegendo a pele), quente (natural + tom dourado e aconchegante). Tudo vira um Hald CLUT (rápido até em 4K).
A exposição é relativa à cena, não a um brilho fixo de rosto: pele escura não é "clareada" à força.
Uso:
  python3 02a_luz.py projeto.json                         -> diagnóstico + trabalho/luz/opcoes.jpg (original e os 3 estilos)
  python3 02a_luz.py projeto.json --usar natural [--forca 0.7]   -> grava a correção no projeto.json (o 02_cortar.py aplica)
  python3 02a_luz.py projeto.json --usar nenhum            -> sem correção
--forca: 0 a 1.5 (1 = padrão; 0.6 = mais suave; 1.3 = mais forte)."""
import json, os, subprocess, sys
import numpy as np, cv2

args = sys.argv[1:]
opt = lambda k, d=None: args[args.index(k) + 1] if k in args else d
P = args[0]; cfg = json.load(open(P)); W = cfg['work']; src = cfg['source']
OUT = os.path.join(W, 'luz'); os.makedirs(OUT, exist_ok=True)
USAR = opt('--usar'); FORCA = float(opt('--forca', 1))

# ---------- espaço de cor ----------
L = np.array([0.2126, 0.7152, 0.0722])
lin = lambda x: np.where(x <= 0.04045, x / 12.92, ((np.clip(x, 0, None) + 0.055) / 1.055) ** 2.4)
enc = lambda x: np.where(x <= 0.0031308, x * 12.92, 1.055 * np.power(np.clip(x, 0.0031308, None), 1 / 2.4) - 0.055)
PELE0 = 6.0   # ângulo típico da pele (medido em fotos bem balanceadas de vários tons de pele)
def angulo_pele(rgb):
    """Ângulo da pele em relação à linha de pele (eixo I do YIQ), em graus. + = rosado/avermelhado, - = esverdeado/amarelado."""
    i = rgb @ np.array([0.596, -0.274, -0.322]); q = rgb @ np.array([0.211, -0.523, 0.312])
    return float(np.degrees(np.arctan2(np.median(q), np.median(i)))), float(np.median(np.hypot(i, q)))

# ---------- quadros ----------
dur = float(subprocess.check_output(['ffprobe', '-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', src]))
def quadro(t, w=480):
    raw = subprocess.run(['ffmpeg', '-loglevel', 'error', '-ss', f'{t:.2f}', '-i', src, '-frames:v', '1', '-vf', f'scale={w}:-2',
                          '-f', 'image2pipe', '-vcodec', 'png', '-'], capture_output=True).stdout
    return cv2.cvtColor(cv2.imdecode(np.frombuffer(raw, np.uint8), cv2.IMREAD_COLOR), cv2.COLOR_BGR2RGB).astype(np.float32) / 255
TS = [dur * (k + 0.5) / 16 for k in range(16)]
FR = [quadro(t) for t in TS]
XML = 'haarcascade_frontalface_default.xml'
XP = next((p for p in [os.path.join(getattr(cv2, 'data', None) and cv2.data.haarcascades or '', XML),
                       os.path.join(os.environ.get('KIT', os.path.expanduser('~/kit')), XML)] if os.path.exists(p)), None)
casc = cv2.CascadeClassifier(XP) if XP else None
ROSTOS = []
for f in FR:
    b = None
    if casc is not None:
        d = casc.detectMultiScale(cv2.cvtColor((f * 255).astype(np.uint8), cv2.COLOR_RGB2GRAY), 1.1, 6, minSize=(f.shape[1] // 10,) * 2)
        if len(d): b = max(d, key=lambda r: r[2] * r[3])
    ROSTOS.append(b)
def pele(f, b):   # miolo do rosto (bochechas e testa), sem cabelo, olhos fechados de fundo etc.
    x, y, w, h = b; r = f[y + int(h * .2):y + int(h * .85), x + int(w * .2):x + int(w * .8)].reshape(-1, 3)
    Y = r @ L; return r[(Y > 0.08) & (Y < 0.97)]

# ---------- análise ----------
def analisar():
    tudo = np.concatenate([f[::2, ::2].reshape(-1, 3) for f in FR])
    pele_px = [p for p in (pele(f, b) for f, b in zip(FR, ROSTOS) if b is not None)
               if len(p) > 50 and abs(angulo_pele(p)[0] - PELE0) < 60]     # descarta "rostos" falsos (pôster, estampa)
    pele_px = np.concatenate(pele_px) if pele_px else None
    # cor da luz: média dos pixels quase neutros (paredes, roupas cinza), refinada em 8 passadas
    mask = []
    for f, b in zip(FR, ROSTOS):
        m = np.ones(f.shape[:2], bool)
        if b is not None: x, y, w, h = b; m[max(0, y - h // 2):y + int(h * 1.4), max(0, x - w // 3):x + int(w * 1.33)] = False
        mask.append(m[::2, ::2].reshape(-1))
    c = lin(tudo[np.concatenate(mask)]); Yc = c @ L; c = c[(Yc > 0.02) & (c.max(1) < 0.96)]
    def refinar(g):
        for _ in range(8):
            k = c * g; s = (k.max(1) - k.min(1)) / (k.max(1) + 1e-6)
            for lim in (0.10, 0.18, 0.28, 0.4, 0.6):
                sel = s < lim
                if sel.mean() > 0.04: break
            m = c[sel].mean(0); g = (m @ L) / m
        return g / (g @ L)
    def neutros(g):   # quantos pixels ficam quase cinza com essa correção (a certa deixa mais paredes e roupas neutras)
        k = c * g; return float((((k.max(1) - k.min(1)) / (k.max(1) + 1e-6)) < 0.12).mean())
    sog = (np.mean(c ** 4, 0) ** 0.25); sog = (sog @ L) / sog      # "shades of gray": ponto de partida para casts fortes
    partidas = [np.ones(3), sog ** 0.7, np.array([0.75, 1, 1.6]), np.array([1.25, 1, 0.8]), np.array([1.1, 0.88, 1.1])]
    g = max((refinar(p) for p in partidas), key=neutros)
    g = np.clip(g / (g @ L), 0.45, 2.2)
    # pele: em vídeos bem balanceados ela fica a ~6° do eixo I (a "linha de pele"), seja qual for a cor da pele.
    # A força da correção de cor é a que deixa a pele mais perto dessa linha (protege paredes e roupas coloridas de propósito).
    ang0 = None
    if pele_px is not None:
        ang0 = angulo_pele(pele_px)[0]
        erros = {f_: abs(angulo_pele(enc(lin(pele_px) * g ** f_))[0] - PELE0) for f_ in (0, 0.25, 0.5, 0.75, 1.0)}
        # a pele mostra bem o desvio verde x rosa; o desvio azul x amarelo quase não muda o ângulo dela.
        # Por isso vale a correção mais forte que não piora a pele (a força 0 é a referência).
        melhor = min(erros.values())
        forca_wb = max(f_ for f_, e in erros.items() if e <= max(melhor + 3, erros[0] + 1))
    else:
        forca_wb = 0.35            # sem rosto não dá para conferir: corrige só um pouco
    if np.abs(np.log2(g ** forca_wb)).max() < 0.13: forca_wb = 0.0   # desvio pequeno não se vê: não mexe na cor
    gw = g ** forca_wb
    # exposição: (1) o ponto mais claro da cena deve chegar perto do branco; (2) o rosto tem piso (contraluz) e teto
    yy = enc(lin(tudo) * gw); Yy = yy @ L
    med = float(np.median(Yy)); wp = float(np.percentile(yy.max(1), 99.5))
    fm = float(np.median(enc(lin(pele_px) * gw) @ L)) if pele_px is not None else None
    ev = 0.0
    if wp < (0.8 if fm is not None else 0.6): ev = np.log2(lin(0.92 if fm is not None else 0.85) / lin(wp))   # nada chega no branco: escuro
    if med > 0.62 and wp > 0.97: ev = np.log2(lin(0.52) / lin(med))           # tudo claro e estourando: claro demais
    sobe = lambda v: float(enc(lin(v) * 2 ** ev))
    if fm is not None:
        if sobe(fm) < 0.28: ev = max(ev, np.log2(lin(0.34) / lin(fm)))        # rosto escuro demais (contraluz)
        if sobe(fm) > 0.80: ev = min(ev, np.log2(lin(0.74) / lin(fm)))        # rosto estourando
    if ev > 0 and sobe(med) > 0.6: ev = max(0.0, np.log2(lin(0.6) / lin(med)))
    ev = float(np.clip(ev, -1.5, 2.2))
    med_i = [float(np.median(enc(lin(f[::4, ::4].reshape(-1, 3)) * gw) @ L)) for f in FR]
    # variação da luz ao longo do vídeo: nivelada por trecho no 02_cortar.py
    mc = float(np.median(med_i)); evs = np.array([np.log2(lin(mc) / lin(max(m, 0.01))) for m in med_i])
    variacao = None
    if evs.max() - evs.min() > 0.45 and np.std(evs) > 0.18:
        variacao = [[round(t, 2), round(float(np.clip(e, -1.2, 1.2)), 3)] for t, e in zip(TS, evs)]
    # pretos, branco e estourados (depois da cor e da exposição)
    y = enc(lin(tudo) * gw * 2 ** ev); Y = y @ L
    preto = float(np.percentile(Y, 0.5)); branco = float(np.percentile(y.max(1), 99.9))
    estourado = float((tudo.max(1) > 0.985).mean())
    estourado_rosto = float((pele_px.max(1) > 0.985).mean()) if pele_px is not None else 0.0
    sat = float(np.median((y.max(1) - y.min(1)) / (y.max(1) + 1e-6)))
    return dict(ganhos=g.round(4).tolist(), forca_wb=forca_wb, ev=round(ev, 3), mediana=round(med, 3), rosto=None if fm is None else round(fm, 3),
                pele_angulo=None if ang0 is None else round(ang0, 1), preto=round(preto, 3), branco=round(branco, 3),
                estourado=round(estourado, 4), estourado_rosto=round(estourado_rosto, 4), saturacao=round(sat, 3),
                variacao=variacao, rostos=sum(b is not None for b in ROSTOS))

# ---------- estilos ----------
ESTILOS = {
    'natural':      dict(wb=0.8, tom=(1, 1, 1),        contraste=0.0,  vib=0.0,  matte=0.0,   estica=0.0),
    'profissional': dict(wb=1.0, tom=(1.015, 1, 0.98), contraste=0.18, vib=0.16, matte=0.0,   estica=0.6),
    'quente':       dict(wb=1.0, tom=(1.07, 1, 0.86),  contraste=0.08, vib=0.07, matte=0.025, estica=0.3),
}
def transformar(x, A, nome, forca=1.0):
    """x: Nx3 em 0..1 (como o vídeo mostra). Devolve Nx3 corrigido."""
    E = ESTILOS[nome]; g = np.array(A['ganhos']) ** (A['forca_wb'] * E['wb']); t = np.array(E['tom']); g = g * t / (t @ L)
    ev = A['ev']
    y = enc(lin(x) * g * 2 ** ev)
    if np.abs(np.log2(g)).max() > 0.15:   # branco estourado não tem cor para corrigir: deixa neutro
        seg = np.sort(x, 1)[:, 1]                         # 2º canal mais alto: perto de 1 = branco estourado de verdade (pele clara não)
        t = np.clip((seg - 0.9) / 0.07, 0, 1)[:, None] * 0.85
        y = y + t * ((y @ L)[:, None] - y)
    # pretos lavados: puxa o preto para baixo
    b = min(0.12, max(0.0, A['preto'] - 0.02) * 0.85) if A['preto'] > (0.05 if A['rostos'] else 0.1) else 0.0
    y = (y - b) / (1 - b)
    # brancos: "profissional" usa a faixa toda (estica até o branco quase cheio)
    wt = min(1.0, A['branco'])
    sf = 1 / (1 - E['estica'] * (1 - wt / 0.96)) if wt < 0.93 and E['estica'] else 1.0
    y = y * sf
    # ombro: o que passou do branco depois de clarear volta suave (sem cortar seco)
    topo = max(1.0, (A['branco'] - b) / (1 - b) * sf)
    k = 0.8
    if topo > 1.001:
        p = (topo - k) / (1 - k); tt = np.clip((y - k) / (topo - k), 0, 1)
        y = np.where(y > k, k + (1 - k) * (1 - (1 - tt) ** p), y)
    y = np.clip(y, 0, 1)
    # contraste em S (pontas presas)
    if E['contraste']:
        s = lambda v: 1 / (1 + np.exp(-6 * (v - 0.38)))
        y = (1 - E['contraste']) * y + E['contraste'] * (s(y) - s(0)) / (s(1) - s(0))
    # cor mais viva sem "laranjar" a pele (pele recebe só 30%)
    vib = E['vib'] + (0.06 if A['saturacao'] < 0.12 else 0)
    if vib:
        Yl = (y @ L)[:, None]; mx, mn = y.max(1), y.min(1); sat = (mx - mn) / (mx + 1e-6)
        i = y @ np.array([0.596, -0.274, -0.322]); q = y @ np.array([0.211, -0.523, 0.312])
        ehpele = np.exp(-(np.degrees(np.arctan2(q, i)) / 25) ** 2) * (i > 0)
        fator = 1 + vib * (1 - sat) * (1 - 0.7 * ehpele)
        y = np.clip(Yl + (y - Yl) * fator[:, None], 0, 1)
    if E['matte']: y = E['matte'] + y * (1 - E['matte'])
    return np.clip(x + forca * (y - x), 0, 1)

def aplicar_img(f, A, nome, forca=1.0):
    return transformar(f.reshape(-1, 3), A, nome, forca).reshape(f.shape).astype(np.float32)

def hald(A, nome, forca, caminho):   # nível 8: cubo 64x64x64 numa imagem 512x512, 16 bits
    n = 64; v = np.arange(n) / (n - 1)
    b, g, r = np.meshgrid(v, v, v, indexing='ij')
    x = np.stack([r.ravel(), g.ravel(), b.ravel()], 1)
    y = transformar(x, A, nome, forca).reshape(512, 512, 3)
    cv2.imwrite(caminho, cv2.cvtColor((y * 65535 + 0.5).astype(np.uint16), cv2.COLOR_RGB2BGR))

# ---------- diagnóstico em linguagem simples ----------
def diagnostico(A):
    d, g = [], np.array(A['ganhos']) ** A['forca_wb']      # só a parte da cor que vai ser corrigida
    ev = A['ev']
    if ev > 1.2: d.append('muito escuro')
    elif ev > 0.35: d.append('um pouco escuro')
    elif ev < -0.35: d.append('claro demais')
    if A['rosto'] is not None and A['rosto'] < 0.30 and A['mediana'] >= 0.33: d.append('rosto escuro em relação ao fundo (contraluz)')
    if A['preto'] > (0.06 if A['rostos'] else 0.1): d.append('imagem lavada (o preto parece cinza)')
    if A['estourado_rosto'] > 0.03: d.append('partes do rosto estouradas (branco sem detalhe; isso não volta)')
    elif A['estourado'] > 0.06: d.append('partes do fundo estouradas (janela ou luz; isso não volta)')
    rb = g[2] / g[0]
    if rb > 1.12: d.append('cor amarelada (luz de lâmpada quente)')
    elif rb < 0.89: d.append('cor azulada (luz fria ou dia nublado)')
    if g[1] < 0.95: d.append('cor esverdeada (lâmpada fluorescente)')
    elif g[1] > 1.06: d.append('cor rosada')
    if A['variacao']: d.append('a luz muda durante o vídeo (vou nivelar)')
    if not A['rostos'] and d: d.append('sem rosto no vídeo: a correção de cor fica leve')
    return d

A = analisar()
json.dump(A, open(os.path.join(OUT, 'analise.json'), 'w'), indent=1)
D = diagnostico(A)

def rotulo(img, txt):
    im = (np.clip(img, 0, 1) * 255).astype(np.uint8).copy()
    cv2.rectangle(im, (0, 0), (im.shape[1], 34), (0, 0, 0), -1)
    cv2.putText(im, txt, (10, 25), cv2.FONT_HERSHEY_SIMPLEX, 0.75, (255, 255, 255), 2, cv2.LINE_AA)
    return im
def recorte_rosto(f, b, w):
    x, y, bw, bh = b; m = int(bw * 0.6); c = f[max(0, y - m):y + bh + m, max(0, x - m):x + bw + m]
    return cv2.resize(c, (w, int(w * c.shape[0] / c.shape[1])))

if not USAR:
    com = [i for i, b in enumerate(ROSTOS) if b is not None]
    esc = [com[len(com) // 4], com[3 * len(com) // 4]] if len(com) >= 2 else [4, 11]
    cols = [('Original', None)] + [(n.capitalize(), n) for n in ESTILOS]
    linhas = []
    for i in esc:
        f = cv2.resize(FR[i], (300, int(300 * FR[i].shape[0] / FR[i].shape[1])))
        linhas.append(np.hstack([rotulo(f if n is None else aplicar_img(f, A, n), t) for t, n in cols]))
        if ROSTOS[i] is not None and len(linhas) == 1:
            r = recorte_rosto(FR[i], ROSTOS[i], 300)
            linhas.append(np.hstack([rotulo(r if n is None else aplicar_img(r, A, n), t + ' (rosto)') for t, n in cols]))
    larg = max(l.shape[1] for l in linhas)
    cv2.imwrite(os.path.join(OUT, 'opcoes.jpg'), cv2.cvtColor(np.vstack([np.pad(l, ((0, 6), (0, larg - l.shape[1]), (0, 0))) for l in linhas]), cv2.COLOR_RGB2BGR),
                [cv2.IMWRITE_JPEG_QUALITY, 90])
    print('DIAGNÓSTICO:', '; '.join(D) if D else 'a luz já está boa')
    print('RECOMENDAÇÃO:', 'natural' if D else 'não mexer (ou natural, que muda pouco)')
    print('medidas:', json.dumps({k: A[k] for k in ['ev', 'mediana', 'rosto', 'pele_angulo', 'preto', 'branco', 'estourado', 'rostos']}))
    print('comparação:', os.path.join(OUT, 'opcoes.jpg'))
    sys.exit(0)

# ---------- aplicar a escolha ----------
for k in ['hald', 'luz', 'luz_variacao']: cfg.pop(k, None)
if USAR != 'nenhum':
    if USAR not in ESTILOS: raise SystemExit(f'estilo desconhecido: {USAR} (use {", ".join(ESTILOS)} ou nenhum)')
    h = os.path.abspath(os.path.join(OUT, f'{USAR}.png')); hald(A, USAR, FORCA, h)
    cfg['hald'] = h
    cfg['luz'] = {'estilo': USAR, 'forca': FORCA, 'reduzir_ruido': A['ev'] * FORCA > 0.9}   # clarear muito realça o ruído
    if A['variacao']: cfg['luz_variacao'] = [[t, round(e * FORCA, 3)] for t, e in A['variacao']]
    i = next((i for i, b in enumerate(ROSTOS) if b is not None), 8)
    f = cv2.resize(FR[i], (360, int(360 * FR[i].shape[0] / FR[i].shape[1])))
    cv2.imwrite(os.path.join(OUT, 'antes_depois.jpg'), cv2.cvtColor(np.hstack([rotulo(f, 'Antes'), rotulo(aplicar_img(f, A, USAR, FORCA), 'Depois')]), cv2.COLOR_RGB2BGR))
json.dump(cfg, open(P, 'w'), ensure_ascii=False, indent=1)
print('luz:', USAR, f'(força {FORCA})' if USAR != 'nenhum' else '', '| ruído:', cfg.get('luz', {}).get('reduzir_ruido', False),
      '| nivelar variação:', bool(cfg.get('luz_variacao')))
````

### `scripts/02_cortar.py`
````python
#!/usr/bin/env python3
"""Corta silêncios e erros, limpa o áudio e gera o vídeo-base sincronizado, NA RESOLUÇÃO DE SAÍDA (out_w x out_h = a do bruto).
O base fica em media/base.mp4 (fora de public/) com um link em remotion/public/base.mp4: em 4K ele tem ~5 GB e não pode ser copiado.
Uso: python3 02_cortar.py <projeto.json>
REGRAS (aprendidas na prática):
 - limites de corte quantizados no quadro (1/fps) e áudio cortado por AMOSTRA exata (48000/fps por quadro)
 - segmentos com áudio PCM (nunca AAC por segmento: o "priming" do AAC desincroniza ao concatenar)
 - um único encode de áudio no final (ganho medido até -14 LUFS + limitador de pico)
 - pedaços com nome tirado do conteúdo: num ajuste depois da entrega, só os que mudaram são refeitos"""
import sys, os, json, subprocess, re, hashlib
cfg = json.load(open(sys.argv[1])); W = cfg["work"]
src, fps = cfg["source"], cfg["fps"]
SPF = 48000 // fps                       # amostras de áudio por quadro (24/25/30/50/60 -> inteiro)
words = json.load(open(os.path.join(W, "words.json")))
sil = [s for s in json.load(open(os.path.join(W, "silences.json"))) if s[1] - s[0] >= cfg.get("min_silence", 0.25)]
dur = float(subprocess.check_output(["ffprobe", "-v", "error", "-show_entries", "format=duration", "-of", "csv=p=0", src]))
PRE, POST = cfg.get("pad_pre", 0.05), cfg.get("pad_post", 0.08)

keep, prev = [], 0.0
for a, b in sil:
    if a > prev: keep.append([prev, a])
    prev = b
if prev < dur: keep.append([prev, dur])
keep = [[max(0, a - PRE), min(dur, b + POST)] for a, b in keep]
for ra, rb in cfg.get("remove", []):           # retomadas/erros aprovados pelo usuário (segundos do bruto)
    nk = []
    for a, b in keep:
        if rb <= a or ra >= b: nk.append([a, b]); continue
        if a < ra: nk.append([a, ra])
        if rb < b: nk.append([rb, b])
    keep = nk
merged = []
for a, b in sorted(keep):
    if merged and a <= merged[-1][1] + 0.01: merged[-1][1] = max(merged[-1][1], b)
    else: merged.append([a, b])
q = lambda x: round(x * fps) / fps
R = [(q(a), q(b)) for a, b in merged if q(b) - q(a) >= 0.1]
if cfg.get("order"):   # blocos do bruto na ordem de saída (ex.: trecho gravado depois que entra no meio)
    R = [r for blk in cfg["order"] for r in R if blk[0] <= r[0] < blk[1]]

# 1) limpeza de ruído no áudio inteiro (antes do corte)
os.makedirs(os.path.join(cfg["remotion"], "public"), exist_ok=True)
clean = os.path.join(W, "clean.wav")
# ajustes depois da entrega: se o bruto e a configuração do áudio não mudaram, o áudio limpo é reaproveitado
assin_audio = json.dumps([os.path.getsize(src), os.path.getmtime(src), cfg.get("audio_tratado"), cfg.get("deepfilter"),
                          bool(cfg.get("deepfilter")) and os.path.exists(cfg.get("deepfilter") or "")])
ca = os.path.join(W, "clean.json")
if os.path.exists(clean) and os.path.exists(ca) and open(ca).read() == assin_audio:
    print("áudio limpo reaproveitado")
else:
    if cfg.get("audio_tratado"):          # usuário já limpou o áudio em outro programa: só converte
        subprocess.run(f'ffmpeg -loglevel error -y -i "{src}" -vn -ar 48000 -ac 2 "{clean}"', shell=True, check=True)
    elif cfg.get("deepfilter") and not os.path.exists(cfg["deepfilter"]):
        print("AVISO: deep-filter não encontrado em", cfg["deepfilter"], "(rode 00_checar.sh). Usando o filtro simples.")
        subprocess.run(f'ffmpeg -loglevel error -y -i "{src}" -vn -af "highpass=f=80,lowpass=f=14000,afftdn=nr=12:nf=-40:tn=1" -ar 48000 -ac 2 "{clean}"', shell=True, check=True)
    elif cfg.get("deepfilter"):           # redução de ruído por IA (DeepFilterNet): pausas de -74 para -118 dB
        raw = os.path.join(W, "raw48.wav"); dfo = os.path.join(W, "df"); os.makedirs(dfo, exist_ok=True)
        subprocess.run(f'ffmpeg -loglevel error -y -i "{src}" -vn -ac 1 -ar 48000 "{raw}"', shell=True, check=True)
        subprocess.run([cfg["deepfilter"], "-D", "-o", dfo, raw], check=True)
        subprocess.run(f'ffmpeg -loglevel error -y -i "{dfo}/raw48.wav" -af "highpass=f=80" -ar 48000 -ac 2 "{clean}"', shell=True, check=True)
    else:                                 # reserva (mais fraco): afftdn
        subprocess.run(f'ffmpeg -loglevel error -y -i "{src}" -vn -af "highpass=f=80,lowpass=f=14000,afftdn=nr=12:nf=-40:tn=1" -ar 48000 -ac 2 "{clean}"', shell=True, check=True)
    open(ca, "w").write(assin_audio)

OW, OH = cfg['out_w'], cfg['out_h']
# escala para o tamanho de saída; se o formato do bruto for outro (ex.: horizontal -> vertical), recorta o centro
VF = f"scale={OW}:{OH}:force_original_aspect_ratio=increase:flags=lanczos,crop={OW}:{OH},setsar=1" + (',unsharp=5:5:0.5:5:5:0.0' if cfg.get('upscaled') else '')
HALD = cfg.get('hald')   # correção de luz/cor como Hald CLUT (rápido em 4K)
LUZ = cfg.get('luz', {}); VAR = cfg.get('luz_variacao')   # do 02a_luz.py
def luz_trecho(t):
    """Filtros de luz do trecho: tira ruído se o vídeo foi muito clareado e nivela a luz que muda durante a gravação."""
    f = 'hqdn3d=1.5:1.5:4:4,' if LUZ.get('reduzir_ruido') else ''
    if VAR:
        import numpy as np
        e = float(np.interp(t, [v[0] for v in VAR], [v[1] for v in VAR])); k = 2 ** (e / 2.2)   # EV na luz -> fator no sinal
        if k > 1.01: f += f'colorlevels=rimax={1 / k:.4f}:gimax={1 / k:.4f}:bimax={1 / k:.4f},'
        elif k < 0.99: f += f'colorlevels=romax={k:.4f}:gomax={k:.4f}:bomax={k:.4f},'
    return f
# 2) segmentos exatos
sd = os.path.join(W, "segs"); os.makedirs(sd, exist_ok=True)
# cada pedaço tem o nome tirado do que ele contém (trecho do bruto + luz + saída + áudio limpo). Num ajuste depois da
# entrega, só os pedaços que mudaram são codificados de novo; os outros vêm prontos da pasta segs/
assin = json.dumps([OW, OH, fps, VF, HALD and os.path.getmtime(HALD), LUZ, VAR, os.path.getmtime(clean)])
lst, segs, off, novos = [], [], 0.0, 0
for i, (a, b) in enumerate(R):
    n = round((b - a) * fps); d = n / fps; s0 = round(a * 48000); s1 = s0 + n * SPF
    nome = "s_" + hashlib.md5(f"{a:.4f}|{b:.4f}|{assin}".encode()).hexdigest()[:12] + ".mkv"
    o = os.path.join(sd, nome); lst.append(f"file '{nome}'")
    if os.path.exists(o) and os.path.getsize(o) > 0: segs.append([a, b, off]); off += d; continue
    novos += 1
    subprocess.run(
        f'ffmpeg -loglevel error -y -ss {max(0, a - 2):.4f} -i "{src}" -i "{clean}" ' + (f'-i "{HALD}" ' if HALD else '') + '-filter_complex '
        f'"[0:v]trim=start={min(a, 2):.6f}:duration={d:.6f},setpts=PTS-STARTPTS,fps={fps},{luz_trecho(a + d / 2)}{VF}' + ('[g];[g][2:v]haldclut' if HALD else '') + '[v];'
        f'[1:a]atrim=start_sample={s0}:end_sample={s1},asetpts=N/SR/TB,afade=t=in:st=0:d=0.03,afade=t=out:st={d - 0.03:.4f}:d=0.03[a]" '
        f'-map "[v]" -map "[a]" -frames:v {n} -c:v libx264 -crf 14 -preset ultrafast -pix_fmt yuv420p -c:a pcm_s16le "{o}"', shell=True, check=True)
    segs.append([a, b, off]); off += d
open(os.path.join(sd, "list.txt"), "w").write("\n".join(lst))
usados = {l[6:-1] for l in lst}
for f in os.listdir(sd):                       # pedaços que não fazem mais parte do vídeo saem (economiza disco no 4K)
    if f.endswith(".mkv") and f not in usados: os.remove(os.path.join(sd, f))
print(f"pedaços: {len(R) - novos} reaproveitados, {novos} codificados agora")
cat = os.path.join(W, "cut.mkv")
subprocess.run(f'ffmpeg -loglevel error -y -f concat -safe 0 -i "{sd}/list.txt" -c copy "{cat}"', shell=True, check=True)

# 3) voz clara: compressão suave + presença, depois ganho até -14 LUFS e limitador de pico (-1,5 dB)
pre = "acompressor=threshold=-20dB:ratio=2.5:attack=10:release=150:makeup=2,equalizer=f=3000:t=q:w=1:g=2"
LIM = "alimiter=limit=0.84:level=false:attack=5:release=60"
def lufs(af):
    e = subprocess.run(f'ffmpeg -hide_banner -i "{cat}" -vn -af "{af},ebur128" -f null -', shell=True, capture_output=True, text=True).stderr
    return float(re.findall(r"I:\s+(-?[\d.]+) LUFS", e)[-1])
i0 = lufs("anull")
if i0 < -26: pre = f"volume={min(30.0, -20 - i0):.1f}dB," + pre      # microfone muito baixo: sobe antes de comprimir
g = -14 - lufs(pre)
for _ in range(2):                                                     # o limitador come um pouco: confere e acerta
    ln = f"volume={g:.2f}dB,{LIM}"; err = -14 - lufs(f"{pre},{ln}")
    if abs(err) < 0.5: break
    g += err
if abs(err) > 2: print(f"AVISO: o áudio tem picos muito fortes (estalos?) e ficou em {-14 - err:.1f} LUFS em vez de -14. Ouça a prévia.")
OW, OH = cfg["out_w"], cfg["out_h"]
os.makedirs("media", exist_ok=True); base = os.path.abspath("media/base.mp4")
link = os.path.join(cfg["remotion"], "public", "base.mp4")
if os.path.islink(link) or os.path.exists(link): os.remove(link)
os.symlink(base, link)
subprocess.run(f'ffmpeg -loglevel error -y -i "{cat}" -af "{pre},{ln}" -ar 48000 -c:v copy -c:a aac -b:a 256k "{base}"', shell=True, check=True)
json.dump({"ranges": R, "segments": segs, "duration": off}, open(os.path.join(W, "edl.json"), "w"))
print(f"{len(R)} segmentos | {dur:.1f}s -> {off:.2f}s | base: {base}")
lim = cfg.get("duracaoMax", 0)
if lim and off > lim:   # vídeo curto (TikTok/Instagram): acima de 3 min o alcance cai
    print(f"AVISO: {off:.1f}s passa do limite de {lim}s ({int(lim // 60)}:{int(lim % 60):02d}). Faltam cortar {off - lim:.1f}s: proponha trechos redundantes e rode de novo.")
````

### `scripts/03b_enquadramento.py`
````python
#!/usr/bin/env python3
"""Acha onde está o rosto no vídeo e calcula o "layout" para nada cobrir nem cortar o rosto:
 - layout.rosto      [x, y, largura, altura]: caixa do rosto (cabelo a queixo) em tela cheia, sem zoom (a lib a faz crescer junto com o zoom).
                     Animações em tela cheia não podem entrar nela (o verificador acusa "X rosto").
 - layout.zoomOrigem centro do rosto (%): todos os zooms crescem a partir dele, então o rosto nunca sai do quadro.
 - layout.legendaY   altura da legenda em tela cheia: abaixo do queixo mesmo no zoom máximo (ou acima da cabeça, se o rosto estiver baixo).
 - layout.recorte    posição (0 a 100) do recorte do rosto no layout "dividida", para o rosto ficar inteiro na janela.
Gera trabalho/enquadramento.jpg: azul = rosto, azul-claro fino = rosto no zoom máximo, amarelo = legenda, verde = janela da "dividida".
Uso: python3 03b_enquadramento.py projeto.json   (roda sobre remotion/public/base.mp4; depois rode 03_legenda.py de novo)"""
import json, subprocess, sys, os
import numpy as np, cv2
P = sys.argv[1]; cfg = json.load(open(P)); W = cfg['work']; L = cfg.setdefault('layout', {})
src = os.path.join(cfg['remotion'], 'public', 'base.mp4')
VERT = cfg['out_h'] > cfg['out_w']
DW, DH = (1080, 1920) if VERT else (1920, 1080)          # espaço de desenho do Remotion
ZOOM = 1.3                                               # zoom máximo da lib (cortes x ênfase x aproximação lenta), a partir do centro do rosto
dur = float(subprocess.check_output(['ffprobe', '-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', src]))
XML = 'haarcascade_frontalface_default.xml'   # vem com o OpenCV 4; no OpenCV 5 o 00_checar.sh baixa para ~/kit
XP = next((p for p in [os.path.join(getattr(cv2, 'data', None) and cv2.data.haarcascades or '', XML), os.path.join(os.environ.get('KIT', os.path.expanduser('~/kit')), XML)] if os.path.exists(p)), None)
if not XP: raise SystemExit('Detector de rosto não encontrado: rode scripts/00_checar.sh')
casc = cv2.CascadeClassifier(XP)
caixas, quadros = [], []
for k in range(24):
    t = dur * (k + 0.5) / 24
    raw = subprocess.run(['ffmpeg', '-loglevel', 'error', '-ss', f'{t:.2f}', '-i', src, '-frames:v', '1', '-vf', f'scale={DW}:{DH}',
                          '-f', 'rawvideo', '-pix_fmt', 'bgr24', '-'], capture_output=True, check=True).stdout
    im = np.frombuffer(raw, np.uint8).reshape(DH, DW, 3).copy()
    f = casc.detectMultiScale(cv2.cvtColor(im, cv2.COLOR_BGR2GRAY), scaleFactor=1.1, minNeighbors=6, minSize=(DW // 10, DW // 10))
    for (x, y, w, h) in f: caixas.append((k, x, y, w, h))
    if k % 2 == 0: quadros.append(im)
if not caixas:
    raise SystemExit('Nenhum rosto encontrado. Se o vídeo não mostra rosto, use só o layout "cheia" e posicione livremente. '
                     'Se mostra, meça a caixa à mão num quadro e grave layout.rosto no projeto.json.')
# descarta detecções falsas: fica com a caixa mais perto da mediana em cada quadro (o rosto "de verdade" se repete)
c = np.array(caixas, float); med = np.median(c[:, 1:], axis=0)
boas = []
for k in sorted(set(c[:, 0])):
    cand = c[c[:, 0] == k][:, 1:]; b = cand[np.argmin(np.abs(cand - med).sum(1))]
    if np.abs(b - med).max() < med[2] * 0.6: boas.append(b)
c = np.array([(x - 0.2 * w, y - 0.5 * h, x + 1.2 * w, y + 1.3 * h) for x, y, w, h in boas])   # cabelo acima, queixo/barba abaixo
x0, y0, x1, y1 = c[:, 0].min(), c[:, 1].min(), c[:, 2].max(), c[:, 3].max()
cx, cy = (x0 + x1) / 2, (y0 + y1) / 2                         # o zoom cresce a partir do centro do rosto: o rosto não sai do quadro
L['zoomOrigem'] = [round(100 * cx / DW, 1), round(100 * cy / DH, 1)]
x0, y0, x1, y1 = [int(round(v)) for v in (max(0, x0), max(0, y0), min(DW, x1), min(DH, y1))]
L['rosto'] = [x0, y0, x1 - x0, y1 - y0]          # sem zoom: a lib faz a caixa crescer junto com o zoom
z = lambda v, o: o + (v - o) * ZOOM               # para a legenda, vale o rosto no zoom máximo
x0, x1 = max(0, z(x0, cx)), min(DW, z(x1, cx)); y0, y1 = max(0, z(y0, cy)), min(DH, z(y1, cy))
x0, y0, x1, y1 = [int(round(v)) for v in (x0, y0, x1, y1)]
# legenda em tela cheia: abaixo do queixo, sem entrar na faixa de baixo que o app cobre (botões e descrição)
base_segura = DH - (330 if VERT else 150)
if y1 + 30 + 90 <= base_segura: L['legendaY'] = y1 + 30
elif y0 - 150 >= (220 if VERT else 60): L['legendaY'] = y0 - 150
else: L['legendaY'] = base_segura - 90; print('ATENÇÃO: o rosto ocupa quase a tela toda; a legenda vai encostar no rosto. Sugira gravar com mais espaço.')
# recorte da janela do rosto no layout "dividida"
SEAM = L.get('divisa', 900 if VERT else 960)
if VERT:
    jan = DH - SEAM; meio = (y0 + y1) / 2; topo = min(max(meio - jan / 2, 0), DH - jan)
    L['recorte'] = round(100 * topo / (DH - jan), 1)
else:
    jan = DW - SEAM; meio = (x0 + x1) / 2; esq = min(max(meio - jan / 2, 0), DW - jan)
    L['recorte'] = round(100 * esq / (DW - jan), 1)
L['divisa'] = SEAM
json.dump(cfg, open(P, 'w'), ensure_ascii=False, indent=1)
# folha de conferência
mini = []
for im in quadros:
    rx, ry, rw, rh = L['rosto']; cv2.rectangle(im, (rx, ry), (rx + rw, ry + rh), (255, 120, 0), 6); cv2.rectangle(im, (x0, y0), (x1, y1), (255, 200, 120), 2)
    ly = L['legendaY']; cv2.rectangle(im, (60, ly), (DW - 60, ly + 90), (0, 220, 255), 6)
    if VERT:
        top = int(L['recorte'] / 100 * (DH - (DH - SEAM))); cv2.rectangle(im, (8, top), (DW - 8, top + DH - SEAM), (0, 200, 0), 6)
    else:
        lft = int(L['recorte'] / 100 * SEAM); cv2.rectangle(im, (lft, 8), (lft + DW - SEAM, DH - 8), (0, 200, 0), 6)
    mini.append(cv2.resize(im, (DW // 5, DH // 5)))
linhas = [np.hstack(mini[i:i + 6]) for i in range(0, 12, 6)]
cv2.imwrite(f'{W}/enquadramento.jpg', np.vstack(linhas))
print('layout:', json.dumps(L), f'| rosto em {len(boas)} de 24 quadros | conferir {W}/enquadramento.jpg')
````

### `scripts/03_legenda.py`
````python
#!/usr/bin/env python3
"""Mapeia as palavras para a linha do tempo cortada, aplica correções e gera âncoras.
Uso: python3 03_legenda.py <projeto.json>
projeto.json -> "corrections": [["texto ouvido", "texto certo"], ...] (sequências exatas de palavras)
             -> "anchors": {"chave": "frase falada que dispara a animação", ...}
Saídas: remotion/src/data.json (lido pela lib.tsx) e <work>/legenda.srt (legenda em arquivo separado, para subir na plataforma)"""
import sys, os, json
cfg = json.load(open(sys.argv[1])); W = cfg["work"]
words = json.load(open(os.path.join(W, "words.json"))); E = json.load(open(os.path.join(W, "edl.json")))
segs = E["segments"]
toks = []
for w in words:
    mid = (w["s"] + w["e"]) / 2
    for a, b, o in segs:
        if a <= mid <= b:
            toks.append({"text": w["w"], "s": round(max(w["s"], a) - a + o, 3), "e": round(min(w["e"], b) - a + o, 3)}); break

toks.sort(key=lambda t: t['s'])   # com "order" as palavras precisam seguir a linha do tempo cortada
def apply(old, new):
    o, n = old.split(), new.split()
    for i in range(len(toks) - len(o) + 1):
        if [t["text"] for t in toks[i:i + len(o)]] == o:
            seg = toks[i:i + len(o)]
            if len(n) == len(o):
                for t, nw in zip(seg, n): t["text"] = nw
            else:  # redistribui o tempo do trecho (só dentro da janela corrigida)
                s, e = seg[0]["s"], seg[-1]["e"]; st = (e - s) / len(n)
                toks[i:i + len(o)] = [{"text": nw, "s": round(s + k * st, 3), "e": round(s + (k + 1) * st, 3)} for k, nw in enumerate(n)]
            return True
    print("CORREÇÃO NÃO ENCONTRADA:", old); return False
for a, b in cfg.get("corrections", []): apply(a, b)

norm = lambda x: x.lower().strip(".,?!:;\"'")
wl = [norm(t["text"]) for t in toks]
def at(ph):
    p = [norm(x) for x in ph.split()]
    for i in range(len(toks)):
        if wl[i:i + len(p)] == p: return toks[i]["s"]
    raise SystemExit("ÂNCORA NÃO ENCONTRADA: " + ph)
A = {k: at(v) for k, v in cfg.get("anchors", {}).items()}
data = {"fps": cfg["fps"], "duration": E["duration"], "segments": segs, "tokens": toks, "anchors": A,
        "layout": {**cfg.get("layout", {}), "vertical": cfg["out_h"] > cfg["out_w"], "semRosto": bool(cfg.get("semRosto"))},
        "escala": round(cfg["out_w"] / (1080 if cfg["out_h"] > cfg["out_w"] else 1920), 4)}   # render na resolução do bruto
json.dump(data, open(os.path.join(cfg["remotion"], "src", "data.json"), "w"), ensure_ascii=False)

pages, cur = [], []
for i, t in enumerate(toks):
    cur.append(t); n = toks[i + 1] if i + 1 < len(toks) else None
    if not n or len(cur) >= 6 or t["text"][-1] in ".?!" or n["s"] - t["e"] > 0.4: pages.append(cur); cur = []
f = lambda x: f"{int(x // 3600):02d}:{int(x % 3600 // 60):02d}:{int(x % 60):02d},{int(round((x % 1) * 1000)) % 1000:03d}"
out = []
for k, p in enumerate(pages):
    e = p[-1]["e"] + 0.2
    if k + 1 < len(pages): e = min(e, pages[k + 1][0]["s"] - 0.01)
    out.append(f"{k + 1}\n{f(p[0]['s'])} --> {f(e)}\n{' '.join(x['text'] for x in p)}\n")
open(os.path.join(W, "legenda.srt"), "w").write("\n".join(out))
print(" ".join(t["text"] for t in toks)); print("\nÂNCORAS:", json.dumps(A, ensure_ascii=False))
````

### `scripts/04_marca.py`
````python
#!/usr/bin/env python3
"""Prepara a identidade visual (marca.json) para o Remotion:
 1) confere as cores (formato #RRGGBB e contraste de leitura)
 2) instala as fontes do Google Fonts pelo npm (@fontsource/<nome>) e copia os arquivos para remotion/public/fonts
 3) copia o logo (se houver) e grava remotion/src/marca.json, que a lib.tsx lê
Uso: python3 04_marca.py <marca.json> <pasta remotion>   (lê também estilo-animacao.json, se estiver ao lado do marca.json)
Depois rode: cd remotion && node stills.mjs out/marca --marca   (gera a folha da marca para a pessoa aprovar)"""
import json, os, re, shutil, subprocess, sys
mp, R = sys.argv[1], sys.argv[2]
M = json.load(open(mp)); base = os.path.dirname(os.path.abspath(mp))
erros = []
hexok = lambda c: isinstance(c, str) and re.fullmatch(r'#[0-9A-Fa-f]{6}', c)
for k in ['fundo', 'texto', 'destaque']:
    if not hexok(M.get('cores', {}).get(k)): erros.append(f'cores.{k} precisa ser uma cor no formato #RRGGBB')
for k, v in M.get('cores', {}).items():
    if not hexok(v): erros.append(f'cores.{k} = {v!r} não é #RRGGBB')
if erros: raise SystemExit('\n'.join(erros))

def lum(h):
    r, g, b = [int(h[i:i + 2], 16) / 255 for i in (1, 3, 5)]
    f = lambda c: c / 12.92 if c <= 0.03928 else ((c + 0.055) / 1.055) ** 2.4
    return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b)
def contraste(a, b):
    la, lb = sorted([lum(a), lum(b)], reverse=True); return (la + 0.05) / (lb + 0.05)
C = M['cores']
for a, b, minimo, uso in [('texto', 'fundo', 4.5, 'texto comum'), ('destaque', 'fundo', 3.0, 'títulos e destaques')]:
    r = contraste(C[a], C[b]); print(f'contraste {a} x {b}: {r:.1f} ({"ok" if r >= minimo else "BAIXO"}; mínimo {minimo} para {uso})')
    if r < minimo: print(f'  -> sugerir à pessoa clarear/escurecer "{a}" ou "{b}" para ler bem no celular')

# legenda: a palavra falada usa a cor de destaque sobre sombra preta. Destaque escuro some: a lib troca por caixa colorida
leg_ok = contraste(C['destaque'], '#000000') >= 4.5
print(f'destaque na legenda (sobre sombra preta): {contraste(C["destaque"], "#000000"):.1f} ({"ok" if leg_ok else "baixo: a palavra falada vai ganhar caixa colorida"})')

# fontes: @fontsource/<id> traz arquivos woff2 por peso; o subconjunto "latin" já tem acentos do português
os.makedirs(f'{R}/public/fonts', exist_ok=True)
fontes = {}
for papel, F in M.get('fontes', {}).items():
    pac = F.get('pacote') or '@fontsource/' + F['familia'].lower().replace(' ', '-')
    fid = pac.split('/')[-1]; peso = int(F.get('peso', 700))
    d = f'{R}/node_modules/{pac}/files'
    if not os.path.isdir(d):
        r = subprocess.run(['npm', 'install', '--no-audit', '--no-fund', '--save', pac], cwd=R, capture_output=True, text=True)
        if r.returncode: raise SystemExit(f'Fonte "{F["familia"]}" não existe no Google Fonts/npm ({pac}). Escolha outra parecida e livre.')
        # todo npm install desfaz o patch de 4K: aplica de novo
        subprocess.run([sys.executable, os.path.join(os.path.dirname(os.path.abspath(__file__)), 'patch_remotion_local.py')], cwd=R, check=True)
    arq = f'{fid}-latin-{peso}-normal.woff2'
    if not os.path.exists(f'{d}/{arq}'):
        pesos = sorted({int(m) for m in re.findall(rf'{re.escape(fid)}-latin-(\d+)-normal\.woff2', ' '.join(os.listdir(d)))})
        if not pesos: raise SystemExit(f'Sem arquivos latin em {pac}')
        peso = min(pesos, key=lambda p: abs(p - peso)); arq = f'{fid}-latin-{peso}-normal.woff2'
        print(f'fonte {F["familia"]}: peso pedido não existe, usando {peso} (disponíveis: {pesos})')
    shutil.copy(f'{d}/{arq}', f'{R}/public/fonts/{arq}')
    fontes[papel] = {'familia': F['familia'], 'peso': peso, 'arquivo': 'fonts/' + arq}
for papel in ['titulo', 'texto', 'legenda']:     # papéis que faltarem herdam de outro
    fontes.setdefault(papel, fontes.get('texto') or fontes.get('titulo'))
if not fontes.get('titulo'): raise SystemExit('Defina ao menos uma fonte em "fontes" (titulo ou texto).')

logo = None
if M.get('logo'):
    lp = M['logo'] if os.path.isabs(M['logo']) else os.path.join(base, M['logo'])
    if os.path.exists(lp):
        os.makedirs(f'{R}/public/marca', exist_ok=True); ext = os.path.splitext(lp)[1].lower()
        shutil.copy(lp, f'{R}/public/marca/logo{ext}'); logo = f'marca/logo{ext}'
    else: print('logo não encontrado:', lp)
out = {'nome': M.get('nome', ''), 'cores': {**C, **{k: v for k, v in {'apoio': C['destaque'], 'alerta': '#E5484D', 'positivo': '#30A46C'}.items() if k not in C}},
       'fontes': fontes, 'logo': logo, 'cantos': M.get('estilo', {}).get('cantos', 24), 'sombra': M.get('estilo', {}).get('sombra', True),
       'cta': M.get('cta', ['Curte o vídeo', 'Segue para mais']), 'destaqueLegivelNaLegenda': leg_ok}
ea = os.path.join(base, 'estilo-animacao.json')   # estilo tirado das referências visuais (passo 3), se já existir
if os.path.exists(ea): out['animacao'] = json.load(open(ea)); print('estilo de animação:', out['animacao'].get('resumo', '')[:120])
os.makedirs(f'{R}/src', exist_ok=True)
json.dump(out, open(f'{R}/src/marca.json', 'w'), ensure_ascii=False, indent=1)
sj = f'{R}/src/sons.json'   # efeitos sonoros: vazio até o 04c_sons.py (ou para sempre, se a pessoa não quiser sons)
if not os.path.exists(sj): json.dump([], open(sj, 'w'))
dj = f'{R}/src/data.json'   # antes do primeiro vídeo ainda não existe: cria um mínimo para a folha da marca abrir
if not os.path.exists(dj):
    json.dump({'fps': 30, 'duration': 5, 'segments': [[0, 5, 0]], 'tokens': [], 'anchors': {},
               'layout': {'vertical': M.get('formato', 'vertical') != 'horizontal'}}, open(dj, 'w'))
print('marca pronta:', json.dumps(out['fontes'], ensure_ascii=False))
````

### `scripts/04c_sons.py`
````python
#!/usr/bin/env python3
"""Efeitos sonoros (opcional): posiciona os sons do sfx-kit (CC0, 320 sons com ponto de sincronia e nível medido)
e calcula o volume de cada um SEMPRE abaixo da voz.
Uso: python3 04c_sons.py projeto.json        (rodar depois do 03_legenda.py; o render pega sozinho)
projeto.json -> "sons": [["chave_da_ancora" ou segundos, "id-do-som"], ...]   ex.: [["numero", "data-number-land"], [12.4, "whoosh-medium-soft"]]
               "sonsIntensidade": "discreto" (padrão) | "marcante"
Tempo = momento na linha do tempo JÁ CORTADA (as âncoras vêm do data.json). O som começa em (momento - sync.at do kit).
Regra obrigatória: o trecho mais alto do som fica pelo menos 8 dB abaixo da voz em volta dele (12 dB quando cai em cima
da fala). O script confere no áudio do media/base.mp4 e baixa o som se precisar; nunca aumenta um som.
Saídas: remotion/public/sons/<id>.wav e remotion/src/sons.json (lido pela lib.tsx)."""
import json, os, shutil, subprocess, sys, wave
import numpy as np
cfg = json.load(open(sys.argv[1])); R = cfg['remotion']
KIT = os.path.join(os.environ.get('KIT', os.path.expanduser('~/kit')), 'sfx-kit')
if not os.path.exists(f'{KIT}/sounds.json'): raise SystemExit('sfx-kit não encontrado: rode scripts/00_checar.sh')
SONS = {s['id']: s for s in json.load(open(f'{KIT}/sounds.json'))['sounds']}
D = json.load(open(f'{R}/src/data.json')); A = D['anchors']; toks = D['tokens']; DUR = D['duration']
ALVO = {'discreto': -27.0, 'marcante': -23.0}[cfg.get('sonsIntensidade', 'discreto')]   # loudness do pico do som (LUFS 150 ms); voz em -14 integrado
# áudio da voz (já cortado, limpo e nivelado) para conferir som x voz
wav = '/tmp/voz_sons.wav'
subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-i', 'media/base.mp4', '-vn', '-ac', '1', '-ar', '48000', wav], check=True)
w = wave.open(wav); x = np.frombuffer(w.readframes(w.getnframes()), np.int16).astype(np.float32) / 32768
def db_voz(a, b):   # nível da voz no trecho (RMS em dB, janelas de 150 ms; pega o percentil 80 para ignorar respiros)
    seg = x[int(max(0, a) * 48000):int(min(DUR, b) * 48000)]
    if len(seg) < 7200: return -90.0
    jan = seg[:len(seg) // 7200 * 7200].reshape(-1, 7200)
    return float(np.percentile(20 * np.log10(np.sqrt((jan ** 2).mean(1)) + 1e-9), 80))
def db_som(caminho):   # pico do som em RMS 150 ms
    s = wave.open(caminho); n = s.getnframes(); ch = s.getnchannels(); bw = s.getsampwidth()
    raw = np.frombuffer(s.readframes(n), np.uint8)
    if bw == 3: v = (raw.reshape(-1, 3) @ np.array([1, 256, 65536])).astype(np.int64); v = np.where(v >= 2 ** 23, v - 2 ** 24, v) / 2 ** 23
    else: v = np.frombuffer(raw.tobytes(), np.int16) / 32768
    v = v.reshape(-1, ch).mean(1); h = int(s.getframerate() * 0.15)
    return max(20 * np.log10(np.sqrt((v[i:i + h] ** 2).mean()) + 1e-9) for i in range(0, max(1, len(v) - h), h // 3))
fala = lambda a, b: any(t['s'] < b and t['e'] > a for t in toks)
os.makedirs(f'{R}/public/sons', exist_ok=True)
saida, ultimo = [], -9
for em, sid in cfg.get('sons', []):
    if sid not in SONS: raise SystemExit(f'som desconhecido: {sid} (veja ~/kit/sfx-kit/catalogue.md)')
    S = SONS[sid]; t = A[em] if isinstance(em, str) else float(em)
    ini = t - S['sync']['at']; corte = max(0.0, -ini); ini = max(0.0, ini)
    corpo = (ini + S['timing']['onset'] - corte, ini + S['timing']['body_end'] - corte)
    sobre_fala = fala(*corpo)
    if sobre_fala and any(a.lower().startswith('on top of speech') for a in S.get('avoid_for', [])):
        print(f'PULEI {sid} em {t:.2f}s: ele cobre a voz quando toca junto com a fala (escolha um mais suave ou mova para uma pausa)'); continue
    if t - ultimo < 1.0: print(f'AVISO {sid} em {t:.2f}s: menos de 1 s depois do som anterior (sons demais cansam)')
    ultimo = t
    ganho = min(0.0, ALVO - S['level']['lufs']) + (S.get('under_voiceover_db', 0) if sobre_fala else 0)
    arq = f'sons/{sid}.wav'; shutil.copy(f"{KIT}/{S['file']}", f'{R}/public/{arq}')
    pico = db_som(f'{R}/public/{arq}') + ganho
    voz = db_voz(corpo[0] - 0.5, corpo[1] + 0.5); folga = 12 if sobre_fala else 8
    if voz > -60 and pico > voz - folga: ganho -= pico - (voz - folga); pico = voz - folga   # regra: sempre abaixo da voz
    saida.append({'arquivo': arq, 'de': round(ini, 3), 'dur': round(S['duration'] - corte, 3), 'volume': round(10 ** (ganho / 20), 4), 'corte': round(corte, 3)})
    print(f'{t:7.2f}s {sid:32s} ganho {ganho:6.1f} dB | som {pico:6.1f} dB x voz {voz:6.1f} dB' + (' (em cima da fala)' if sobre_fala else ''))
json.dump(saida, open(f'{R}/src/sons.json', 'w'), indent=0)
print(f'{len(saida)} sons -> {R}/src/sons.json (todos abaixo da voz)')
````

### `scripts/05_referencias.py`
````python
#!/usr/bin/env python3
"""Prepara as referências visuais da pessoa para análise (vídeos e imagens que ela gosta).
Para cada VÍDEO gera, em <saida>/<nome>/:
  folha.jpg      1 quadro por segundo dos primeiros 30 s (visão geral: layout, cores, quantidade de texto, legenda)
  movimento.jpg  tiras de 10 quadros/s em volta das 4 maiores mudanças de imagem (para ver COMO os elementos entram e saem)
  ritmo.txt      tempos de corte/troca de cena e o tempo médio entre trocas (ritmo da edição)
Imagens (png/jpg/webp) são só listadas: abra direto.
Uso: python3 05_referencias.py <pasta_com_referencias> <saida>"""
import os, re, subprocess, sys
import numpy as np, cv2
ent, sai = sys.argv[1], sys.argv[2]; os.makedirs(sai, exist_ok=True)
VID = ('.mp4', '.mov', '.m4v', '.webm', '.mkv', '.avi'); IMG = ('.png', '.jpg', '.jpeg', '.webp', '.gif')
dur_de = lambda f: float(subprocess.check_output(['ffprobe', '-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', f]))
def quadro(f, t, w=270):
    raw = subprocess.run(['ffmpeg', '-loglevel', 'error', '-ss', f'{max(0, t):.3f}', '-i', f, '-frames:v', '1', '-vf', f'scale={w}:-2', '-f', 'image2pipe', '-vcodec', 'png', '-'],
                         capture_output=True).stdout
    return cv2.imdecode(np.frombuffer(raw, np.uint8), cv2.IMREAD_COLOR) if raw else None
def grade(ims, cols):
    ims = [i for i in ims if i is not None]
    if not ims: return None
    h, w = ims[0].shape[:2]; ims = [cv2.resize(i, (w, h)) for i in ims]
    while len(ims) % cols: ims.append(np.zeros_like(ims[0]))
    return np.vstack([np.hstack(ims[r:r + cols]) for r in range(0, len(ims), cols)])
for nome in sorted(os.listdir(ent)):
    f = os.path.join(ent, nome); ext = os.path.splitext(nome)[1].lower()
    if ext in IMG: print('IMAGEM', f); continue
    if ext not in VID: continue
    d = dur_de(f); o = os.path.join(sai, os.path.splitext(nome)[0]); os.makedirs(o, exist_ok=True)
    # trocas de cena (cortes e mudanças grandes de quadro): o ritmo da edição
    log = subprocess.run(['ffmpeg', '-hide_banner', '-i', f, '-vf', "select='gt(scene,0.12)',metadata=print", '-an', '-f', 'null', '-'], capture_output=True, text=True).stderr
    brutos = [(float(t), float(v)) for t, v in re.findall(r'pts_time:([\d.]+).*?lavfi\.scene_score=([\d.]+)', log, re.S)]
    trocas, sc = [], []
    for t, v in brutos:                     # junta detecções a menos de 0,3 s (uma transição gera várias)
        if trocas and t - trocas[-1] < 0.3: sc[-1] = max(sc[-1], v); continue
        trocas.append(t); sc.append(v)
    media = d / (len(trocas) + 1)
    with open(f'{o}/ritmo.txt', 'w') as r:
        r.write(f'duração {d:.1f}s | {len(trocas)} trocas | uma troca a cada {media:.1f}s em média\n' + '\n'.join(f'{t:.2f}s' for t in trocas) + '\n')
    cv2.imwrite(f'{o}/folha.jpg', grade([quadro(f, t) for t in np.arange(0.2, min(d, 30), 1.0)], 10))
    # movimento: 10 quadros/s em volta das maiores trocas (ou do começo, se não houver)
    picos = [t for _, t in sorted(zip(sc, trocas), reverse=True)[:4]] or [0.5]
    tiras = [grade([quadro(f, t + k / 10, 180) for k in range(-3, 9)], 12) for t in sorted(picos)]
    cv2.imwrite(f'{o}/movimento.jpg', np.vstack([x for x in tiras if x is not None]))
    print(f'VIDEO {nome}: {d:.1f}s, troca a cada {media:.1f}s -> {o}/folha.jpg, movimento.jpg, ritmo.txt')
````

### `scripts/06_ajuste_plano.py`
````python
#!/usr/bin/env python3
"""Ajustes finais SEM render completo. Depois de mudar 'remove' no projeto.json e rodar 02_cortar.py de novo:
 1) remapeia os horários literais do cenas.tsx (de:/ate: das cenas, em: dos zooms, at={n}, at={[...]} e ate={n} do NomeCargo)
    da linha do tempo antiga para a nova (o ate= do Numero é valor, não horário: fica igual)
 2) calcula quais quadros do render anterior podem ser reaproveitados e quais janelas precisam ser renderizadas
Uso: python3 06_ajuste_plano.py <edl_antigo.json> <edl_novo.json> <cenas.tsx> [--extra a-b ...]  (a-b em segundos da linha NOVA,
     ex.: cenas cujo desenho mudou) [--margem 60] [--nao-remapear]
Saída: trabalho/plan.json  {"windows": [[a,b],...] (quadros, inclusivo), "pieces": [[s,e,"old",offset] | [s,e,"win",a]], "n": total}"""
import json, re, sys
args = sys.argv[1:]; old_p, new_p, scenes = args[:3]
extra = [tuple(float(x) for x in args[i + 1].split('-')) for i, a in enumerate(args) if a == '--extra']
M = int(args[args.index('--margem') + 1]) if '--margem' in args else 60
E0, E1 = json.load(open(old_p)), json.load(open(new_p))
fps = json.load(open("projeto.json"))["fps"]
def frames(R):
    out, acc = [], 0
    for a, b in R:
        n = round((b - a) * fps); out.append((round(a * fps), round(b * fps), acc, acc + n)); acc += n
    return out, acc
O, _ = frames(E0['ranges']); N, total = frames(E1['ranges'])
# remapeamento de tempo (segundos): antigo -> bruto -> novo
def c2r(t, R):
    acc = 0
    for a, b in R:
        if t <= acc + (b - a): return a + (t - acc)
        acc += b - a
    return R[-1][1]
def r2c(x, R):
    acc = 0
    for a, b in R:
        if x < a: return acc
        if x <= b: return acc + (x - a)
        acc += b - a
    return acc
f = lambda t: round(r2c(c2r(t, E0['ranges']), E1['ranges']), 2)
if '--nao-remapear' not in args:
    s = open(scenes).read()
    # só HORÁRIOS mudam: de/ate das cenas, em dos zooms, at= de qualquer componente e ate= do NomeCargo.
    # Nunca o ate= do <Numero> (é o valor final da contagem, não um horário)
    s = re.sub(r'(\bde: *|\bate: *|\bem: *)([0-9]+\.?[0-9]*)', lambda m: m.group(1) + str(f(float(m.group(2)))), s)
    s = re.sub(r'(\bat=\{)([0-9]+\.?[0-9]*)(?=[}\s])', lambda m: m.group(1) + str(f(float(m.group(2)))), s)
    s = re.sub(r'<NomeCargo\b[^>]*>', lambda t: re.sub(r'(\bate=\{)([0-9]+\.?[0-9]*)(?=[}\s])',
               lambda m: m.group(1) + str(f(float(m.group(2)))), t.group(0)), s)
    s = re.sub(r'(\bat=\{\[)([0-9.,\s]+)(\]\})', lambda m: m.group(1) + ', '.join(str(f(float(x))) for x in m.group(2).split(',')) + m.group(3), s)
    open(scenes, 'w').write(s); print('cenas.tsx remapeado (tempos ligados a âncoras A.xxx se ajustam sozinhos no 03_legenda.py)')
# trechos reaproveitáveis: mesmo intervalo do bruto nos dois EDLs
idx = {(a, b): s for a, b, s, e in O}
reuse, changed = [], []
for a, b, s, e in N:
    if (a, b) in idx:
        d = idx[(a, b)] - s
        if reuse and reuse[-1][1] == s and reuse[-1][2] == d: reuse[-1][1] = e
        else: reuse.append([s, e, d])
    else: changed.append((s, e))
# janelas a renderizar: trechos novos, emendas (mudança de offset) com margem, e --extra
need = [(max(0, s - M), min(total - 1, e + M)) for s, e in changed]
for i in range(1, len(reuse)):
    if reuse[i][2] != reuse[i - 1][2] or reuse[i][0] != reuse[i - 1][1]:
        x = reuse[i][0]; need.append((max(0, x - M), min(total - 1, x + M)))
need += [(round(a * fps), round(b * fps)) for a, b in extra]
need.sort(); win = []
for a, b in need:
    if win and a <= win[-1][1] + 1: win[-1][1] = max(win[-1][1], b)
    else: win.append([a, b])
# peças finais
off = lambda n: next(d for s, e, d in reuse if s <= n < e)
pieces, n = [], 0
for a, b in win:
    if n < a: pieces.append([n, a, 'old', off(n)])
    pieces.append([a, b + 1, 'win', a]); n = b + 1
if n < total: pieces.append([n, total, 'old', off(n)])
# uma peça 'old' pode atravessar duas regiões com offsets diferentes só se faltar janela: checagem
for s, e, k, x in pieces:
    if k == 'old': assert off(s) == off(e - 1), ('emenda sem janela', s, e)
json.dump({'windows': win, 'pieces': pieces, 'n': total}, open('trabalho/plan.json', 'w'))
print('janelas (quadros):', win, f'| {sum(b - a + 1 for a, b in win)} de {total} quadros ({100 * sum(b - a + 1 for a, b in win) / total:.0f}%)')
````

### `scripts/07_emendar.py`
````python
#!/usr/bin/env python3
"""Monta o vídeo final a partir do render anterior + janelas novas (plan.json), com o áudio do base.mp4 novo.
Uso: python3 07_emendar.py <render_anterior.mp4> <pasta_janelas> <saida.mp4>   (rodar na pasta do projeto)
Lê quadro a quadro (decodifica cada fonte uma vez) e codifica uma única vez."""
import json, subprocess, sys
old_p, wdir, out = sys.argv[1:4]
cfg = json.load(open('projeto.json')); P = json.load(open('trabalho/plan.json'))
W, H, fps = cfg['out_w'], cfg['out_h'], cfg['fps']; FS = W * H * 3 // 2
dec = lambda f: subprocess.Popen(['ffmpeg', '-loglevel', 'error', '-i', f, '-f', 'rawvideo', '-pix_fmt', 'yuv420p', '-'], stdout=subprocess.PIPE, bufsize=FS * 2)
enc = subprocess.Popen(['ffmpeg', '-loglevel', 'error', '-y', '-f', 'rawvideo', '-pix_fmt', 'yuv420p', '-s', f'{W}x{H}', '-r', str(fps), '-i', '-',
    '-i', 'media/base.mp4', '-map', '0:v', '-map', '1:a', '-c:v', 'libx264', '-preset', 'veryfast', '-crf', '15',
    '-pix_fmt', 'yuv420p', '-c:a', 'copy', '-movflags', '+faststart', '-shortest', out], stdin=subprocess.PIPE)
old, opos = dec(old_p), 0
for s, e, k, x in P['pieces']:
    if k == 'old':
        while opos < s + x: old.stdout.read(FS); opos += 1
        for _ in range(s, e): enc.stdin.write(old.stdout.read(FS)); opos += 1
    else:
        p = dec(f'{wdir}/w{x}.mp4')
        for n in range(s, e):
            fr = p.stdout.read(FS); assert len(fr) == FS, ('janela curta', x, n); enc.stdin.write(fr)
        p.kill()
    print('ok', s, e, k, flush=True)
enc.stdin.close(); enc.wait(); old.kill(); print('DONE')
````

### `scripts/08_voz.py`
````python
#!/usr/bin/env python3
"""Voz clonada (vídeo sem a pessoa aparecer, ou frase que ela esqueceu de gravar), gerada no Voice Studio do computador dela.
Três etapas:
  python3 08_voz.py frases <atos.json> <pasta>         -> <pasta>/frases/NNN.txt (uma frase por arquivo), gerar_voz.bat/.ps1 (Windows)
                                                          e gerar_voz.command (Mac). A pessoa roda o script e o Voice Studio grava <pasta>/audios/NNN.wav
  python3 08_voz.py juntar <atos.json> <pasta> <modelo whisper>  -> confere cada áudio com o Whisper (frase errada: lista para gerar de novo),
                                                          tira o silêncio das pontas, junta com pausas (0,25 s entre frases, 0,6 s entre atos)
                                                          e nivela: <pasta>/narracao.wav
  python3 08_voz.py video <narracao.wav> <saida.mp4> <largura> <altura> <fps> <#cor_de_fundo>   -> "bruto" sem rosto: fundo da marca + narração
atos.json: {"voz": "Minha voz", "motor": "pockettts", "atos": [{"id": "a1", "falas": ["Frase curta.", "Outra frase."]}, ...]}
Texto falado: números por extenso, siglas como se fala, frases curtas (a legenda volta para dígitos com "corrections")."""
import difflib, json, os, re, subprocess, sys, unicodedata
cmd = sys.argv[1]

def frases_de(atos):
    out = []
    for a in atos['atos']:
        for k, f in enumerate(a['falas']): out.append((f'{len(out) + 1:03d}', a['id'], k, f.strip()))
    return out

if cmd == 'frases':
    atos = json.load(open(sys.argv[2])); P = sys.argv[3]; os.makedirs(f'{P}/frases', exist_ok=True)
    voz, motor = atos.get('voz', 'Minha voz'), atos.get('motor', 'pockettts')
    for n, _, _, f in frases_de(atos): open(f'{P}/frases/{n}.txt', 'w', encoding='utf-8').write(f)
    # Windows: dois cliques no .bat (ele chama o .ps1 sem esbarrar na política de scripts)
    open(f'{P}/gerar_voz.ps1', 'w', encoding='utf-8-sig').write(f'''$ErrorActionPreference = "Stop"
Set-Location $PSScriptRoot
New-Item -ItemType Directory -Force audios | Out-Null
$lista = Get-ChildItem frases\\*.txt | Sort-Object Name
$i = 0
foreach ($f in $lista) {{
  $i++
  $saida = "audios\\" + $f.BaseName + ".wav"
  if (Test-Path $saida) {{ continue }}
  Write-Host "Gerando frase $i de $($lista.Count)..."
  voicestudio speak --voice "{voz}" --engine {motor} --language pt --text-file $f.FullName -o $saida
}}
Write-Host ""
Write-Host "Pronto! Pode avisar o Claude." -ForegroundColor Green
''')
    open(f'{P}/gerar_voz.bat', 'w', encoding='utf-8').write('@echo off\r\npowershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0gerar_voz.ps1"\r\npause\r\n')
    open(f'{P}/gerar_voz.command', 'w', encoding='utf-8').write(f'''#!/bin/bash
cd "$(dirname "$0")" && mkdir -p audios
n=0; total=$(ls frases/*.txt | wc -l | tr -d ' ')
for f in frases/*.txt; do
  n=$((n+1)); s="audios/$(basename "$f" .txt).wav"; [ -f "$s" ] && continue
  echo "Gerando frase $n de $total..."
  voicestudio speak --voice "{voz}" --engine {motor} --language pt --text-file "$f" -o "$s" || exit 1
done
echo "Pronto! Pode avisar o Claude."
''')
    print(f'{len(frases_de(atos))} frases em {P}/frases | Windows: dois cliques em gerar_voz.bat | Mac: bash gerar_voz.command no Terminal')

elif cmd == 'juntar':
    atos = json.load(open(sys.argv[2])); P = sys.argv[3]; modelo = sys.argv[4]
    from pywhispercpp.model import Model
    m = Model(modelo, n_threads=max(2, os.cpu_count() or 2), redirect_whispercpp_logs_to=None)
    norm = lambda s: re.sub(r'[^a-z0-9 ]', ' ', unicodedata.normalize('NFKD', s.lower()).encode('ascii', 'ignore').decode()).split()
    ruins, partes, tempos, t, ato_ant = [], [], [], 0.0, None
    os.makedirs(f'{P}/tmp', exist_ok=True)
    for n, ato, k, texto in frases_de(atos):
        src = f'{P}/audios/{n}.wav'
        if not os.path.exists(src): ruins.append((n, 'faltando', texto)); continue
        lim = f'{P}/tmp/{n}.wav'   # 48 kHz mono, sem silêncio nas pontas (folga de 60 ms)
        subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-i', src, '-af',
                        'silenceremove=start_periods=1:start_threshold=-45dB:start_silence=0.06,areverse,'
                        'silenceremove=start_periods=1:start_threshold=-45dB:start_silence=0.06,areverse', '-ar', '48000', '-ac', '1', lim], check=True)
        w16 = f'{P}/tmp/{n}_16k.wav'; subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-i', lim, '-ar', '16000', w16], check=True)
        ouvido = ' '.join(s.text for s in m.transcribe(w16, language='pt'))
        nota = difflib.SequenceMatcher(None, norm(texto), norm(ouvido)).ratio()
        if nota < 0.9: ruins.append((n, f'nota {nota:.2f}', f'esperado: {texto} | ouvido: {ouvido.strip()}'))
        pausa = 0.0 if ato_ant is None else (0.6 if ato != ato_ant else 0.25)
        partes.append((lim, pausa)); ato_ant = ato
        d = float(subprocess.check_output(['ffprobe', '-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', lim]))
        t += pausa; tempos.append({'frase': n, 'ato': ato, 'de': round(t, 3), 'ate': round(t + d, 3), 'texto': texto}); t += d
    if ruins:
        for r in ruins: print('REFAZER', *r)
        print(f'{len(ruins)} frase(s) para gerar de novo: apague audios/<NNN>.wav dessas frases e rode o gerar_voz de novo '
              '(ele só gera as que faltam). Se a mesma frase errar 2 vezes, reescreva de leve.'); sys.exit(1)
    lista = f'{P}/tmp/lista.txt'
    with open(lista, 'w') as L:
        for i, (arq, pausa) in enumerate(partes):
            if pausa:
                s = f'{P}/tmp/pausa_{i}.wav'
                subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-f', 'lavfi', '-i', 'anullsrc=r=48000:cl=mono', '-t', str(pausa), s], check=True)
                L.write(f"file '{os.path.abspath(s)}'\n")
            L.write(f"file '{os.path.abspath(arq)}'\n")
    subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-f', 'concat', '-safe', '0', '-i', lista,
                    '-af', 'loudnorm=I=-16:TP=-1.5:LRA=11', '-ar', '48000', '-ac', '2', f'{P}/narracao.wav'], check=True)
    json.dump(tempos, open(f'{P}/frases.json', 'w'), ensure_ascii=False, indent=0)
    print(f'narração ok: {t:.1f}s, {len(tempos)} frases -> {P}/narracao.wav')

elif cmd == 'video':
    wav, out, w, h, fps, cor = sys.argv[2:8]
    subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-f', 'lavfi', '-i', f'color=c={cor.replace("#", "0x")}:s={w}x{h}:r={fps}', '-i', wav,
                    '-shortest', '-c:v', 'libx264', '-preset', 'veryfast', '-crf', '18', '-pix_fmt', 'yuv420p', '-c:a', 'aac', '-b:a', '256k', out], check=True)
    print('bruto sem rosto:', out)
````

### `scripts/09_inserir_trecho.py`
````python
#!/usr/bin/env python3
"""Encaixa no vídeo uma frase que a pessoa esqueceu de gravar, falada com a voz clonada dela (08_voz.py).
Durante a frase a imagem fica parada no último quadro antes do encaixe; na edição esse trecho é coberto por
uma cena com semRosto: true (tela inteira de animação), então ninguém vê a boca parada.
Uso: python3 09_inserir_trecho.py projeto.json <frase.wav> <segundo do bruto onde entra>
 - o ponto é ajustado para o silêncio mais próximo (nunca no meio de uma palavra)
 - o volume da frase é igualado ao da voz gravada
 - guarda o original em bruto_original.mp4 e grava o novo bruto.mp4 (reencodado em alta qualidade)
Depois: refaça a transcrição (4.3), porque todos os tempos depois do encaixe andaram."""
import json, os, re, shutil, subprocess, sys
cfg = json.load(open(sys.argv[1])); src = cfg['source']; wav = sys.argv[2]; t = float(sys.argv[3])
probe = lambda f, e: subprocess.check_output(['ffprobe', '-v', 'error', '-select_streams', 'v:0', '-show_entries', e, '-of', 'csv=p=0', f]).decode().strip()
orig = os.path.join(os.path.dirname(os.path.abspath(src)), 'bruto_original.mp4')
if not os.path.exists(orig): shutil.copy(src, orig)
# silêncio mais próximo
log = subprocess.run(['ffmpeg', '-hide_banner', '-i', orig, '-vn', '-af', 'silencedetect=n=-35dB:d=0.2', '-f', 'null', '-'], capture_output=True, text=True).stderr
ss = [float(x) for x in re.findall(r'silence_start: ([\d.]+)', log)]; se = [float(x) for x in re.findall(r'silence_end: ([\d.]+)', log)]
meios = [(a + b) / 2 for a, b in zip(ss, se)]
if meios: t = min(meios, key=lambda m: abs(m - t))
fr = probe(orig, 'stream=r_frame_rate').split('/'); fps = float(fr[0]) / float(fr[1] if len(fr) > 1 else 1)
lufs = lambda f: float(re.findall(r'I:\s+(-?[\d.]+) LUFS', subprocess.run(['ffmpeg', '-hide_banner', '-i', f, '-vn', '-af', 'ebur128', '-f', 'null', '-'],
                                                                           capture_output=True, text=True).stderr)[-1])
ganho = lufs(orig) - lufs(wav)
d = float(subprocess.check_output(['ffprobe', '-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', wav])) + 0.3
quadro = '/tmp/encaixe.png'
subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-ss', f'{max(0, t - 1 / fps):.3f}', '-i', orig, '-frames:v', '1', quadro], check=True)
fc = (f'[0:v]trim=end={t:.4f},setpts=PTS-STARTPTS[v1];[0:v]trim=start={t:.4f},setpts=PTS-STARTPTS[v3];'
      f'[1:v]fps={fps},format=yuv420p,setsar=1,trim=duration={d:.4f},setpts=PTS-STARTPTS[v2];'
      f'[v1]setsar=1,format=yuv420p[a1v];[v3]setsar=1,format=yuv420p[a3v];'
      f'[0:a]atrim=end={t:.4f},asetpts=N/SR/TB,aresample=48000,aformat=channel_layouts=stereo[a1];'
      f'[0:a]atrim=start={t:.4f},asetpts=N/SR/TB,aresample=48000,aformat=channel_layouts=stereo[a3];'
      f'[2:a]volume={ganho:.2f}dB,apad=pad_dur=0.3,aresample=48000,aformat=channel_layouts=stereo,atrim=duration={d:.4f}[a2];'
      f'[a1v][a1][v2][a2][a3v][a3]concat=n=3:v=1:a=1[v][a]')
subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-i', orig, '-loop', '1', '-framerate', str(fps), '-i', quadro, '-i', wav, '-filter_complex', fc,
                '-map', '[v]', '-map', '[a]', '-c:v', 'libx264', '-preset', 'veryfast', '-crf', '12', '-pix_fmt', 'yuv420p', '-c:a', 'pcm_s16le',
                '-f', 'matroska', '/tmp/bruto_novo.mkv'], check=True)
subprocess.run(['ffmpeg', '-loglevel', 'error', '-y', '-i', '/tmp/bruto_novo.mkv', '-c:v', 'copy', '-c:a', 'aac', '-b:a', '320k', src], check=True)
print(f'frase encaixada em {t:.2f}s do bruto ({d:.2f}s, volume {ganho:+.1f} dB). Original guardado em {orig}. Refaça a transcrição (4.3) '
      f'e cubra o trecho com uma cena semRosto: true (âncora numa palavra da frase).')
````

### `scripts/patch_remotion_local.py`
````python
#!/usr/bin/env python3
"""Faz o renderer do Remotion ler arquivos de public/ direto do disco (em vez de baixar uma cópia por render).
Necessário com base.mp4 em 4K (~5 GB): sem isso cada render copia 5 GB para /tmp e o disco enche.
Uso (dentro de ~/kit/remotion/): python3 ../scripts/patch_remotion_local.py   (rodar de novo após cada npm install). O comum.mjs ativa sozinho (REMOTION_LOCAL_PUBLIC)."""
import os
D = 'node_modules/@remotion/renderer/dist'
INJ = '''{ const __lp = process.env.REMOTION_LOCAL_PUBLIC; const __m = __lp && /^http:\\/\\/localhost:\\d+\\/public\\/([^?#]+)/.exec(src);
    if (__m) { const __p = PATH.join(__lp, decodeURIComponent(__m[1])); if (FS.existsSync(__p)) { notifyAssetIsDownloaded({ src, downloadMap, downloadDir, to: __p }); return __p; } } }
'''
for f, anchor, P, F, imp in [
    (f'{D}/esm/index.mjs', '  const { to } = await downloadFile({', '__rmPath', '__rmFs', 'import __rmPath from "node:path"; import __rmFs from "node:fs";\n'),
    (f'{D}/assets/download-and-map-assets-to-file.js', '    const { to } = await (0, download_file_1.downloadFile)({', 'require("path")', 'require("fs")', '')]:
    s = open(f).read()
    if 'REMOTION_LOCAL_PUBLIC' in s: print('já aplicado', f); continue
    assert s.count(anchor) == 1, f
    s = imp + s.replace(anchor, INJ.replace('PATH', P).replace('FS', F) + anchor)
    open(f, 'w').write(s); print('ok', f)
````

### `scripts/extrair_marca.js`
````js
// Extrai o "design system" de um site aberto no navegador: cores mais usadas (com peso pela área), cores de CSS (:root),
// fontes de títulos/texto/botões e candidatos a logo. Rodar no navegador (javascript_tool) com a página carregada.
// Devolve um JSON; a partir dele monte marca.json (cores com papéis: fundo, texto, destaque, apoio) e confirme com a pessoa.
(() => {
  const hex = (c) => { const m = c && c.match(/rgba?\((\d+),\s*(\d+),\s*(\d+)(?:,\s*([\d.]+))?\)/); if (!m || (m[4] !== undefined && +m[4] < 0.5)) return null;
    return '#' + [m[1], m[2], m[3]].map((x) => (+x).toString(16).padStart(2, '0')).join('').toUpperCase(); };
  const vis = (e) => { const r = e.getBoundingClientRect(); const s = getComputedStyle(e); return r.width > 4 && r.height > 4 && s.visibility !== 'hidden' && s.display !== 'none' && +s.opacity > 0.1; };
  const els = [...document.querySelectorAll('body, body *')].filter(vis).slice(0, 4000);
  const fundo = {}, texto = {}, borda = {};
  for (const e of els) {
    const s = getComputedStyle(e); const r = e.getBoundingClientRect(); const area = Math.min(r.width * r.height, 2e6);
    const b = hex(s.backgroundColor); if (b) fundo[b] = (fundo[b] || 0) + area;
    const hasText = [...e.childNodes].some((n) => n.nodeType === 3 && n.textContent.trim().length > 1);
    if (hasText) { const t = hex(s.color); if (t) texto[t] = (texto[t] || 0) + (e.textContent.trim().length || 1); }
    const bc = hex(s.borderTopColor); if (bc && parseFloat(s.borderTopWidth) > 0) borda[bc] = (borda[bc] || 0) + 1;
  }
  const top = (o, n) => Object.entries(o).sort((a, b) => b[1] - a[1]).slice(0, n).map(([c, v]) => ({cor: c, peso: Math.round(v)}));
  const vars = {}; const raiz = getComputedStyle(document.documentElement);
  for (const sh of [...document.styleSheets]) { let rules; try { rules = sh.cssRules; } catch { continue; }
    for (const r of [...rules]) if (r.selectorText && /:root|html/.test(r.selectorText)) for (const p of [...r.style]) if (p.startsWith('--')) {
      const v = raiz.getPropertyValue(p).trim(); if (/^#|rgb|hsl/.test(v)) vars[p] = v; } }
  const fonte = (sel) => { const e = document.querySelector(sel); if (!e) return null; const s = getComputedStyle(e);
    return {familia: s.fontFamily.split(',')[0].replace(/["']/g, '').trim(), peso: s.fontWeight, tamanho: s.fontSize, cor: hex(s.color)}; };
  const botoes = [...document.querySelectorAll('button, a[class*="btn"], a[class*="button"], [role="button"], input[type="submit"]')].filter(vis).slice(0, 12)
    .map((b) => { const s = getComputedStyle(b); return {texto: (b.innerText || b.value || '').trim().slice(0, 30), fundo: hex(s.backgroundColor), cor: hex(s.color), raio: s.borderRadius}; })
    .filter((b) => b.fundo);
  const logos = [...document.querySelectorAll('img, svg')].filter(vis).filter((e) => {
    const t = ((e.getAttribute('src') || '') + ' ' + (e.getAttribute('alt') || '') + ' ' + (e.getAttribute('class') || '') + ' ' + (e.id || '')).toLowerCase();
    return t.includes('logo') || !!e.closest('header, nav, [class*="logo"]'); }).slice(0, 5)
    .map((e) => e.tagName === 'IMG' ? {tipo: 'img', src: e.currentSrc || e.src, alt: e.alt} : {tipo: 'svg', svg: e.outerHTML.slice(0, 4000)});
  const meta = (n) => document.querySelector(`meta[name="${n}"], meta[property="${n}"]`)?.content || null;
  return JSON.stringify({url: location.href, titulo: document.title, theme_color: meta('theme-color'), og_image: meta('og:image'),
    fundos: top(fundo, 8), textos: top(texto, 6), bordas: top(borda, 4), variaveis_css: vars, botoes,
    fontes: {titulo: fonte('h1') || fonte('h2'), subtitulo: fonte('h2') || fonte('h3'), texto: fonte('p') || fonte('body'), botao: fonte('button') || fonte('a')},
    logos}, null, 1);
})();
````

### `remotion/package.json`
````json
{
  "name": "video-do-zero",
  "private": true,
  "type": "module",
  "dependencies": {
    "remotion": "4.0.532",
    "@remotion/cli": "4.0.532",
    "@remotion/bundler": "4.0.532",
    "@remotion/renderer": "4.0.532",
    "@remotion/fonts": "4.0.532",
    "react": "19.3.0",
    "react-dom": "19.3.0"
  }
}
````

### `remotion/src/index.ts`
````ts
import {registerRoot} from 'remotion';
import {Root} from './Root';
registerRoot(Root);
````

### `remotion/src/Root.tsx`
````tsx
import React from 'react';
import {Composition} from 'remotion';
import {DW, DH, FPS, DUR, makeMain, FolhaDaMarca, AmostraDoEstilo} from './lib';
import * as cenas from './cenas';
const Main = makeMain(cenas.CENAS, cenas.GFX, {zooms: (cenas as any).ZOOMS});
// Desenho em 1080x1920 (vertical) ou 1920x1080 (horizontal). O render.mjs aplica a escala do bruto sozinho (4K = escala 2).
export const Root: React.FC = () => (<>
  <Composition id="Video" component={Main} durationInFrames={Math.max(1, Math.round(DUR * FPS))} fps={FPS} width={DW} height={DH} />
  <Composition id="Marca" component={FolhaDaMarca} durationInFrames={90} fps={30} width={DW} height={DH} />
  <Composition id="Amostra" component={AmostraDoEstilo} durationInFrames={180} fps={30} width={DW} height={DH} />
</>);
````

### `remotion/src/lib.tsx`
````tsx
// lib.tsx: componentes de animação que seguem a identidade visual (src/marca.json). Não muda de um vídeo para outro.
import React from 'react';
import {AbsoluteFill, OffthreadVideo, Audio, Img, Sequence, staticFile, useCurrentFrame, spring, interpolate, Easing,
  getInputProps, delayRender, continueRender} from 'remotion';
import {loadFont} from '@remotion/fonts';
import data from './data.json';
import marca from './marca.json';
import sons from './sons.json';      // efeitos sonoros (04c_sons.py); [] quando a pessoa não quis

// ---------- dados do vídeo e da marca ----------
const D = data as any; const M = marca as any;
export const FPS: number = D.fps ?? 30;
export const DUR: number = D.duration ?? 5;
export const A = (D.anchors ?? {}) as Record<string, number>;   // âncoras: segundo em que a frase-chave é dita
export const F = (s: number) => Math.round(s * FPS);
const LAY = (D.layout ?? {}) as {vertical?: boolean; rosto?: number[]; legendaY?: number; recorte?: number; divisa?: number; zoomOrigem?: number[]; semRosto?: boolean};
export const SEM_ROSTO = !!LAY.semRosto;   // vídeo sem a pessoa (voz clonada): fundo da marca no lugar do rosto
export const VERT = LAY.vertical ?? true;
export const DW = VERT ? 1080 : 1920, DH = VERT ? 1920 : 1080;
export const SEAM = LAY.divisa ?? (VERT ? 900 : 960);           // divisa painel / rosto no layout "dividida"
export const ROSTO = (LAY.rosto ?? [DW * 0.25, DH * 0.2, DW * 0.5, DH * 0.4]) as number[];
export const C = M.cores as {fundo: string; texto: string; destaque: string; apoio: string; alerta: string; positivo: string};
const fontes = M.fontes as Record<'titulo' | 'texto' | 'legenda', {familia: string; peso: number; arquivo: string}>;
const vistos = new Set<string>();
Object.values(fontes).forEach((f) => { const k = f.familia + f.peso; if (vistos.has(k)) return; vistos.add(k);
  loadFont({family: f.familia, url: staticFile(f.arquivo), weight: String(f.peso)}); });
export const FT = {
  titulo: {fontFamily: `"${fontes.titulo.familia}", sans-serif`, fontWeight: fontes.titulo.peso},
  texto: {fontFamily: `"${fontes.texto.familia}", sans-serif`, fontWeight: fontes.texto.peso},
  legenda: {fontFamily: `"${fontes.legenda.familia}", sans-serif`, fontWeight: fontes.legenda.peso},
};
// estilo de animação analisado das referências visuais da pessoa (_MARCA/estilo-animacao.json -> marca.json "animacao")
const AN = (M.animacao ?? {}) as {entrada?: 'pop' | 'deslizar' | 'subir' | 'aparecer'; velocidade?: 'rapida' | 'normal' | 'suave'; transicao?: 'faixa' | 'flash' | 'corte';
  zoomCortes?: number; zoom?: {cortes?: number; enfase?: number; enfaseTipo?: 'suave' | 'seco'; lento?: number}; cartoes?: {cantos?: number; sombra?: boolean; borda?: boolean};
  legenda?: {caixaAlta?: boolean; palavrasPorVez?: number; destaque?: 'cor' | 'caixa' | 'nenhum'; tamanho?: number; fundo?: 'sombra' | 'caixa'}};
const RAIO = AN.cartoes?.cantos ?? M.cantos ?? 24;
const SOMBRA = (AN.cartoes?.sombra ?? M.sombra) === false ? 'none' : '0 14px 40px rgba(0,0,0,0.35)';
const BORDA = AN.cartoes?.borda ? `4px solid ${(M.cores as any).texto}` : undefined;
const MOLA = {rapida: {damping: 12, stiffness: 260, mass: 0.5}, normal: {damping: 14, stiffness: 160, mass: 0.6}, suave: {damping: 20, stiffness: 90, mass: 0.9}}[AN.velocidade ?? 'normal'];
// zooms que prendem a atenção (intensidade vem das referências): alternado nos cortes, ênfase em palavras-chave e aproximação lenta
const ZMAX = 0.3;                                                     // zoom total nunca passa de 130%
const ZC = Math.min(0.15, Math.max(0, AN.zoom?.cortes ?? AN.zoomCortes ?? 0.1));
const ZE = Math.min(0.25, Math.max(0, AN.zoom?.enfase ?? 0.18));
const ZL = Math.min(0.08, Math.max(0, AN.zoom?.lento ?? 0.03));

// ---------- áreas livres por layout (posicione as animações dentro delas) ----------
export type Layout = 'cheia' | 'dividida' | 'painel';
// semRosto: true na cena = trecho sem imagem da pessoa (ex.: frase gerada com a voz clonada); a tela toda vira painel
export type Cena = {de: number; ate: number; layout: Layout; gfx?: string; semRosto?: boolean};
export const AREA = VERT
  ? {dividida: {x: 50, y: 130, w: 980, h: SEAM - 130 - 140}, painel: {x: 50, y: 150, w: 980, h: 760}, livre: {x: 60, y: 170, w: 960, h: 1160}}
  : {dividida: {x: 70, y: 80, w: SEAM - 140, h: 760}, painel: {x: 80, y: 80, w: 1340, h: 760}, livre: {x: 100, y: 80, w: 1720, h: 760}};
// AREA.livre: a tela toda acima da legenda, só para vídeo ou cena sem rosto

// ---------- utilidades de animação ----------
export const usePop = (at: number, atraso = 0) => {
  const f = useCurrentFrame();
  return spring({frame: f - F(at) - atraso, fps: FPS, config: MOLA});
};
const lerp = (p: number, a: number, b: number) => interpolate(p, [0, 1], [a, b]);
// como os elementos entram (definido pelas referências): pop, deslizar, subir ou aparecer
export const entra = (p: number, tipo = AN.entrada ?? 'pop'): React.CSSProperties => ({opacity: Math.min(1, p * 1.5),
  transform: tipo === 'pop' ? `scale(${lerp(p, 0.7, 1)})` : tipo === 'deslizar' ? `translateX(${lerp(p, -60, 0)}px)` : tipo === 'subir' ? `translateY(${lerp(p, 40, 0)}px)` : undefined});
// cor de texto legível sobre um fundo (preto ou branco, o que contrastar mais)
const lum = (h: string) => { const v = [1, 3, 5].map((i) => parseInt(h.slice(i, i + 2), 16) / 255).map((c) => c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4);
  return 0.2126 * v[0] + 0.7152 * v[1] + 0.0722 * v[2]; };
export const sobre = (fundo: string) => (lum(fundo) > 0.35 ? '#111111' : '#FFFFFF');

// ---------- componentes (todos marcam a área com data-box para o verificador de sobreposição) ----------
type Pos = {x: number; y: number; w?: number};

// Título: palavras sobem uma a uma
export const Titulo: React.FC<Pos & {at: number; texto: string; tamanho?: number; cor?: string; alinhar?: 'left' | 'center'}> =
  ({at, texto, x, y, w = 900, tamanho = 96, cor = C.texto, alinhar = 'left'}) => {
  const f = useCurrentFrame();
  return (
    <div data-box={'titulo:' + texto.slice(0, 18)} style={{position: 'absolute', left: x, top: y, width: w, ...FT.titulo, fontSize: tamanho, lineHeight: 1.08,
      color: cor, textAlign: alinhar, opacity: f >= F(at) - 1 ? 1 : 0}}>
      {texto.split(' ').map((p, i) => {
        const s = spring({frame: f - F(at) - i * 2, fps: FPS, config: MOLA});
        return <span key={i} style={{display: 'inline-block', marginRight: '0.25em', ...entra(s, AN.entrada === 'pop' || !AN.entrada ? 'subir' : AN.entrada)}}>{p}</span>;
      })}
    </div>
  );
};

// Texto corrido (até 3 linhas): entra deslizando
export const Texto: React.FC<Pos & {at: number; texto: string; tamanho?: number; cor?: string; alinhar?: 'left' | 'center'}> =
  ({at, texto, x, y, w = 900, tamanho = 54, cor = C.texto, alinhar = 'left'}) => {
  const p = usePop(at);
  return <div data-box={'texto:' + texto.slice(0, 18)} style={{position: 'absolute', left: x, top: y, width: w, ...FT.texto, fontSize: tamanho, lineHeight: 1.2,
    color: cor, textAlign: alinhar, ...entra(p), whiteSpace: 'pre-line'}}>{texto}</div>;
};

// Card: caixa colorida com texto (destaque de uma ideia)
export const Card: React.FC<Pos & {at: number; texto: string; tamanho?: number; fundo?: string; cor?: string}> =
  ({at, texto, x, y, w = 600, tamanho = 54, fundo = C.destaque, cor}) => {
  const p = usePop(at);
  return <div data-box={'card:' + texto.slice(0, 18)} style={{position: 'absolute', left: x, top: y, width: w, padding: '22px 30px', borderRadius: RAIO, background: fundo,
    boxShadow: SOMBRA, border: BORDA, ...FT.titulo, fontSize: tamanho, lineHeight: 1.12, color: cor ?? sobre(fundo), textAlign: 'center',
    ...entra(p), transformOrigin: 'center'}}>{texto}</div>;
};

// Lista: itens entram um por vez (at = um tempo por item, ou um tempo só e 0,7 s entre itens)
export const Lista: React.FC<Pos & {at: number | number[]; itens: string[]; tamanho?: number; cor?: string; marcador?: string}> =
  ({at, itens, x, y, w = 900, tamanho = 58, cor = C.texto, marcador = C.destaque}) => (
  <div data-box={'lista:' + itens[0].slice(0, 12)} style={{position: 'absolute', left: x, top: y, width: w}}>
    {itens.map((it, i) => <ItemLista key={i} at={Array.isArray(at) ? at[i] : at + i * 0.7} texto={it} tamanho={tamanho} cor={cor} marcador={marcador} />)}
  </div>
);
const ItemLista: React.FC<{at: number; texto: string; tamanho: number; cor: string; marcador: string}> = ({at, texto, tamanho, cor, marcador}) => {
  const p = usePop(at);
  return <div style={{display: 'flex', alignItems: 'center', gap: tamanho * 0.4, marginBottom: tamanho * 0.45, ...entra(p, AN.entrada === 'pop' || !AN.entrada ? 'deslizar' : AN.entrada)}}>
    <div style={{width: tamanho * 0.42, height: tamanho * 0.42, borderRadius: RAIO > 8 ? '50%' : 4, background: marcador, flexShrink: 0}} />
    <div style={{...FT.texto, fontSize: tamanho, lineHeight: 1.15, color: cor}}>{texto}</div>
  </div>;
};

// Número que conta de "de" até "ate" (formato brasileiro: 1.234,5)
export const Numero: React.FC<Pos & {at: number; ate: number; de?: number; dur?: number; casas?: number; prefixo?: string; sufixo?: string; tamanho?: number; cor?: string; alinhar?: 'left' | 'center'}> =
  ({at, ate, de = 0, dur = 1.2, casas = 0, prefixo = '', sufixo = '', x, y, w = 900, tamanho = 200, cor = C.destaque, alinhar = 'center'}) => {
  const f = useCurrentFrame(); const p = usePop(at);
  const k = interpolate(f, [F(at), F(at + dur)], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp', easing: Easing.out(Easing.cubic)});
  const v = (de + (ate - de) * k).toLocaleString('pt-BR', {minimumFractionDigits: casas, maximumFractionDigits: casas});
  return <div data-box={'numero:' + ate} style={{position: 'absolute', left: x, top: y, width: w, ...FT.titulo, fontSize: tamanho, lineHeight: 1, color: cor,
    textAlign: alinhar, ...entra(p), fontVariantNumeric: 'tabular-nums', whiteSpace: 'nowrap'}}>{prefixo}{v}{sufixo}</div>;
};

// Foto ou print (arquivo em public/img/), com borda na cor de destaque e crédito opcional
export const Foto: React.FC<Pos & {at: number; src: string; h: number; credito?: string; pos?: string; borda?: string}> =
  ({at, src, x, y, w = 600, h, credito, pos = '50% 40%', borda = C.destaque}) => {
  const p = usePop(at);
  return <div data-box={'foto:' + src} style={{position: 'absolute', left: x, top: y, width: w, ...entra(p)}}>
    <Img src={staticFile(src)} style={{width: w, height: h, objectFit: 'cover', objectPosition: pos, borderRadius: RAIO, border: `6px solid ${borda}`, boxShadow: SOMBRA, display: 'block'}} />
    {credito && <div style={{...FT.texto, fontSize: 24, color: C.texto, opacity: 0.75, marginTop: 8}}>{credito}</div>}
  </div>;
};

// Nome e cargo (lower third): entra pela esquerda em "at" e sai em "ate"
export const NomeCargo: React.FC<{at: number; ate: number; nome: string; cargo?: string; x?: number; y?: number}> = ({at, ate, nome, cargo, x = 60, y = posLivre(140)}) => {
  const f = useCurrentFrame();
  if (f < F(at) || f > F(ate)) return null;
  const e = spring({frame: f - F(at), fps: FPS, config: {damping: 16, stiffness: 140}});
  const s = interpolate(f, [F(ate) - 8, F(ate)], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
  const tam = VERT ? 54 : 46;
  return <div data-box={'nome:' + nome} style={{position: 'absolute', left: x, top: y, display: 'flex', gap: 18, opacity: 1 - s,
    transform: `translateX(${lerp(e, -40, 0) - s * 40}px)`}}>
    <div style={{width: 12, borderRadius: 6, background: C.destaque, transform: `scaleY(${e})`}} />
    <div style={{background: C.fundo, padding: '14px 26px', borderRadius: RAIO / 2, boxShadow: SOMBRA}}>
      <div style={{...FT.titulo, fontSize: tam, color: C.texto, lineHeight: 1.1, whiteSpace: 'nowrap'}}>{nome}</div>
      {cargo && <div style={{...FT.texto, fontSize: tam * 0.6, color: C.destaque, lineHeight: 1.2, whiteSpace: 'nowrap', opacity: interpolate(e, [0.5, 1], [0, 1], {extrapolateLeft: 'clamp'})}}>{cargo}</div>}
    </div>
  </div>;
};

// Marcador: barra que "risca" por baixo de um texto já na tela
export const Marcador: React.FC<{at: number; x: number; y: number; w: number; cor?: string; altura?: number}> = ({at, x, y, w, cor = C.destaque, altura = 14}) => {
  const f = useCurrentFrame();
  const p = interpolate(f, [F(at), F(at) + 10], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp', easing: Easing.out(Easing.cubic)});
  return <div style={{position: 'absolute', left: x, top: y, width: w, height: altura, borderRadius: altura, background: cor, transform: `scaleX(${p})`, transformOrigin: 'left'}} />;
};

// Logo da marca (se houver em marca.json)
export const Logo: React.FC<Pos & {at: number}> = ({at, x, y, w = 220}) => {
  const p = usePop(at);
  if (!M.logo) return null;
  return <Img data-box="logo" src={staticFile(M.logo)} style={{position: 'absolute', left: x, top: y, width: w, opacity: p, transform: `scale(${lerp(p, 0.8, 1)})`}} />;
};

// ---------- infraestrutura: fundo do painel, rosto, legenda, CTA, transição, verificador ----------
const Painel: React.FC = () => <AbsoluteFill style={{background: `radial-gradient(ellipse at 30% 20%, ${C.fundo}EE, ${C.fundo} 70%)`, backgroundColor: C.fundo}} />;

// zoom alternado a cada corte em tela cheia: esconde o "pulo" da emenda
const offs = ((D.segments ?? [[0, DUR, 0]]) as number[][]).map((s) => s[2]);
export type Zoom = {em: number; dur?: number; escala?: number};   // ênfase: em = segundo (use a âncora: A.chave), dur = quanto tempo fica
let ZOOMS: Zoom[] = [];
const zoomEm = (t: number) => {
  let k = 0; offs.forEach((o, i) => { if (o <= t) k = i; });
  const corte = [1, 1 + ZC, 1 + ZC / 2][k % 3];
  const ini = offs[k] ?? 0, fim = offs[k + 1] ?? DUR;                // aproximação lenta dentro de cada trecho entre cortes
  const lento = 1 + ZL * Math.min(1, (t - ini) / Math.max(1, fim - ini));
  let enf = 1;
  for (const z of ZOOMS) {
    const d = z.dur ?? 1.2, alvo = (z.escala ?? 1 + ZE) - 1, seco = AN.zoom?.enfaseTipo === 'seco';
    if (t < z.em - 0.05 || t > z.em + d + 0.35) continue;
    const ent = seco ? (t >= z.em ? 1 : 0) : interpolate(t, [z.em - 0.05, z.em + 0.22], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp', easing: Easing.out(Easing.cubic)});
    const sai = seco ? (t > z.em + d ? 0 : 1) : interpolate(t, [z.em + d, z.em + d + 0.35], [1, 0], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp', easing: Easing.inOut(Easing.cubic)});
    enf = Math.max(enf, 1 + alvo * Math.min(ent, sai));
  }
  return Math.min(1 + ZMAX, corte * lento * enf);
};
const ORIG = LAY.zoomOrigem ?? [50, 50];

const Rosto: React.FC<{layout: Layout; t: number}> = ({layout, t}) => {
  const vid = (st: React.CSSProperties) => <OffthreadVideo src={staticFile('base.mp4')} muted style={st} />;
  if (layout === 'cheia') return (<>
    <AbsoluteFill style={{transform: `scale(${zoomEm(t)})`, transformOrigin: `${ORIG[0]}% ${ORIG[1]}%`}}>{vid({width: DW, height: DH})}
      {/* a caixa do rosto cresce junto com o zoom: o verificador enxerga o rosto do tamanho que ele aparece */}
      <div data-box="rosto" style={{position: 'absolute', left: ROSTO[0], top: ROSTO[1], width: ROSTO[2], height: ROSTO[3]}} /></AbsoluteFill>
  </>);
  if (layout === 'dividida') {
    const box = VERT ? {left: 0, top: SEAM, width: DW, height: DH - SEAM} : {left: SEAM, top: 0, width: DW - SEAM, height: DH};
    const rec = LAY.recorte ?? 50;
    return <div data-box="rosto" style={{position: 'absolute', ...box, overflow: 'hidden'}}>
      {vid({width: '100%', height: '100%', objectFit: 'cover', objectPosition: VERT ? `50% ${rec}%` : `${rec}% 50%`})}
      <div style={{position: 'absolute', ...(VERT ? {left: 0, right: 0, top: 0, height: 10} : {left: 0, top: 0, bottom: 0, width: 10}), background: C.destaque}} />
    </div>;
  }
  // painel: rosto num quadrinho no canto, ampliado para a cabeça caber inteira
  const pw = VERT ? 380 : 420, ph = VERT ? 480 : 320, px = DW - pw - 50, py = VERT ? 1110 : DH - ph - 60;
  const s = Math.min(pw / ROSTO[2], ph / ROSTO[3]) * 0.95;
  const cx = ROSTO[0] + ROSTO[2] / 2, cy = ROSTO[1] + ROSTO[3] / 2;
  const ox = Math.min(0, Math.max(pw - DW * s, pw / 2 - cx * s)), oy = Math.min(0, Math.max(ph - DH * s, ph / 2 - cy * s));
  return <div data-box="rosto" style={{position: 'absolute', left: px, top: py, width: pw, height: ph, overflow: 'hidden', borderRadius: RAIO, border: `6px solid ${C.destaque}`, boxShadow: SOMBRA}}>
    <div style={{position: 'absolute', left: ox, top: oy, width: DW, height: DH, transform: `scale(${s})`, transformOrigin: '0 0'}}>{vid({width: DW, height: DH})}</div>
  </div>;
};

// Legenda: 1 a 3 palavras por vez, palavra falada na cor de destaque, "pop" por palavra
type Tok = {text: string; s: number; e: number};
const TOK = (D.tokens ?? []) as Tok[];
const MAXP = AN.legenda?.palavrasPorVez ?? M.palavrasPorVez ?? 3;
const CAIXA_ALTA = AN.legenda?.caixaAlta ?? M.legendaCaixaAlta ?? false;
const PAGINAS: Tok[][] = (() => { const out: Tok[][] = []; let cur: Tok[] = [];
  TOK.forEach((tk, i) => { cur.push(tk); const n = TOK[i + 1];
    if (!n || cur.length >= MAXP || /[.,?!:;]$/.test(tk.text) || n.s - tk.e > 0.3 || tk.e - cur[0].s > 1.2) { out.push(cur); cur = []; } });
  return out; })();
const LEG_LIVRE = VERT ? DH - 520 : DH - 170;   // legenda quando não há rosto (vídeo ou cena semRosto)
export const legendaY = (layout: Layout, semRosto = SEM_ROSTO) => layout === 'dividida' ? (VERT ? SEAM - 120 : DH - 170) : layout === 'painel' ? (VERT ? 950 : DH - 150)
  : semRosto ? LEG_LIVRE : (LAY.legendaY ?? LEG_LIVRE);
// Tela cheia: devolve um "y" onde cabe um bloco de altura h sem tocar o rosto nem a legenda (acima da cabeça, entre queixo e legenda, ou abaixo da legenda)
export const posLivre = (h: number) => {
  const topo = VERT ? 150 : 60, base = DH - (VERT ? 330 : 60), lg = legendaY('cheia');
  const oy = DH * ORIG[1] / 100, z = (v: number) => oy + (v - oy) * (1 + ZMAX);   // rosto no zoom máximo
  const r0 = z(ROSTO[1]), r1 = z(ROSTO[1] + ROSTO[3]);
  const faixas: [number, number][] = SEM_ROSTO ? [[topo, lg - 20], [lg + 110, base]] : [[topo, r0 - 20], [r1 + 20, lg - 20], [lg + 110, base]];
  const f = faixas.find(([a, b]) => b - a >= h);
  return f ? f[0] : topo;
};
const Legenda: React.FC<{layout: Layout; semRosto?: boolean}> = ({layout, semRosto}) => {
  const f = useCurrentFrame(); const t = f / FPS;
  const i = PAGINAS.findIndex((p, k) => t >= p[0].s - 0.05 && t < (PAGINAS[k + 1] ? Math.min(PAGINAS[k + 1][0].s - 0.05, p[p.length - 1].e + 0.6) : p[p.length - 1].e + 0.6));
  if (i < 0) return null;
  const larg = layout === 'dividida' && !VERT ? {left: 60, width: SEAM - 120} : layout === 'painel' && !VERT ? {left: 80, width: 1300} : {left: 80, width: DW - 160};
  return <div style={{position: 'absolute', top: legendaY(layout, semRosto || SEM_ROSTO), ...larg, display: 'flex', justifyContent: 'center'}}><LinhaLegenda pagina={PAGINAS[i]} f={f} /></div>;
};
// uma "página" de legenda no estilo das referências (cor ou caixa na palavra falada, sombra ou caixa atrás)
const LinhaLegenda: React.FC<{pagina: Tok[]; f: number}> = ({pagina, f}) => {
  const t = f / FPS; const tam = AN.legenda?.tamanho ?? (VERT ? 64 : 54); const caixa = AN.legenda?.fundo === 'caixa';
  // cor de destaque escura some na sombra preta da legenda: nesse caso a palavra falada ganha uma caixa colorida (sempre legível)
  const pedido = AN.legenda?.destaque ?? 'cor'; const destaque = pedido === 'cor' && M.destaqueLegivelNaLegenda === false ? 'caixa' : pedido;
  return <div data-box="legenda" style={{...FT.legenda, fontSize: tam, lineHeight: 1.15, textAlign: 'center', textTransform: CAIXA_ALTA ? 'uppercase' : 'none',
    textShadow: caixa ? 'none' : '0 0 6px rgba(0,0,0,0.95), 0 4px 14px rgba(0,0,0,0.9)', ...(caixa ? {background: 'rgba(0,0,0,0.72)', padding: '8px 22px', borderRadius: 14} : {})}}>
    {pagina.map((w, k) => {
      const p = spring({frame: f - F(w.s) + 2, fps: FPS, config: {damping: 13, mass: 0.5, stiffness: 220}});
      const falando = destaque !== 'nenhum' && t >= w.s - 0.03 && t < w.e + 0.05;
      const st: React.CSSProperties = destaque === 'caixa' && falando ? {background: C.destaque, color: sobre(C.destaque), borderRadius: 10, padding: '0 10px', textShadow: 'none'}
        : {color: falando ? C.destaque : '#FFFFFF'};
      return <span key={k} style={{display: 'inline-block', marginRight: '0.24em', opacity: p, transform: `scale(${lerp(p, 0.75, 1)})`, ...st}}>{w.text}</span>;
    })}
  </div>;
};

// Chamada final (CTA): textos de marca.json "cta", entram um a um na âncora "cta" (ou nos últimos 3,5 s)
const CTA: React.FC<{de: number; layout: Layout}> = ({de, layout}) => {
  const f = useCurrentFrame();
  if (f < F(de) - 10 || layout !== 'cheia') return null;   // o CTA aparece com o rosto em tela cheia: a última cena de painel termina antes dele
  const itens = (M.cta ?? []) as string[]; const alt = VERT ? 100 : 80, gap = 18;
  const y = posLivre(itens.length * (alt + gap));
  return <div style={{position: 'absolute', top: y, left: 0, width: DW, display: 'flex', flexDirection: 'column', alignItems: 'center', gap}}>
    {itens.map((txt, i) => {
      const p = spring({frame: f - F(de) - i * 6, fps: FPS, config: MOLA});
      const fundo = i === itens.length - 1 ? C.destaque : C.fundo;
      return <div key={txt} data-box={'cta:' + txt} style={{height: alt, padding: '0 44px', display: 'flex', alignItems: 'center', borderRadius: alt / 2, background: fundo,
        border: `4px solid ${C.destaque}`, boxShadow: SOMBRA, ...FT.titulo, fontSize: alt * 0.46, color: sobre(fundo), ...entra(p)}}>{txt}</div>;
    })}
  </div>;
};

// Transição: faixa na cor de destaque varre a tela quando muda de layout
const Transicao: React.FC<{em: number}> = ({em}) => {
  const f = useCurrentFrame(); const d = f - F(em);
  if (d < -5 || d > 5 || AN.transicao === 'corte') return null;
  if (AN.transicao === 'flash') return <AbsoluteFill style={{background: '#FFFFFF', opacity: interpolate(Math.abs(d), [0, 4], [0.85, 0], {extrapolateRight: 'clamp'})}} />;
  const p = interpolate(d, [-5, 5], [-1.1, 1.1]);
  return <AbsoluteFill style={{background: C.destaque, transform: VERT ? `translateY(${p * 100}%)` : `translateX(${p * 100}%)`}} />;
};

// Verificador de sobreposição: só roda com --props='{"probe":true}'. Imprime "OVL <quadro> :: A X B [largura x altura]".
const Probe: React.FC = () => {
  const f = useCurrentFrame();
  React.useLayoutEffect(() => {
    const h = delayRender('probe');
    const go = () => {
      const imgs = Array.from(document.querySelectorAll('img')) as HTMLImageElement[];
      if (imgs.some((i) => !i.complete)) { setTimeout(go, 20); return; }
      const bx = (Array.from(document.querySelectorAll('[data-box]')) as HTMLElement[]).map((e) => ({n: e.dataset.box!, r: e.getBoundingClientRect(), o: Number(getComputedStyle(e).opacity)}))
        .filter((b) => b.r.width > 2 && b.r.height > 2 && b.o > 0.05);
      const sc = (document.querySelector('[data-root]') as HTMLElement)?.getBoundingClientRect().width / DW || 1;
      const T = 6 * sc; const out: string[] = [];
      for (let i = 0; i < bx.length; i++) for (let j = i + 1; j < bx.length; j++) {
        const a = bx[i].r, b = bx[j].r;
        const ox = Math.min(a.right, b.right) - Math.max(a.left, b.left), oy = Math.min(a.bottom, b.bottom) - Math.max(a.top, b.top);
        if (ox > T && oy > T) out.push(`${bx[i].n} X ${bx[j].n} [${Math.round(ox / sc)}x${Math.round(oy / sc)}]`);
      }
      for (const b of bx) { const r = b.r, R = (document.querySelector('[data-root]') as HTMLElement).getBoundingClientRect();
        if (r.left < R.left - T || r.top < R.top - T || r.right > R.right + T || r.bottom > R.bottom + T) if (b.n !== 'rosto') out.push(`${b.n} SAI DA TELA`); }
      if (out.length) console.log('OVL ' + f + ' (' + (f / FPS).toFixed(1) + 's) :: ' + out.join(' | '));
      continueRender(h);
    };
    setTimeout(go, 30);
  }, [f]);
  return null;
};

// efeitos sonoros: início (s), duração (s), volume já calculado pelo 04c_sons.py (sempre abaixo da voz) e corte do começo (s)
const SONS = (sons ?? []) as {arquivo: string; de: number; dur: number; volume: number; corte?: number}[];

// ---------- montagem do vídeo ----------
export const makeMain = (CENAS: Cena[], GFX: Record<string, React.FC>, opts: {cta?: number | null; zooms?: Zoom[]} = {}) => {
  ZOOMS = opts.zooms ?? [];
  const ctaEm = opts.cta === null ? null : opts.cta ?? A.cta ?? Math.max(0, DUR - 3.5);
  const trocas = CENAS.flatMap((c) => [c.de, c.ate]).filter((t, i, a) => t > 0.05 && t < DUR - 0.05 && a.indexOf(t) === i);
  const Main: React.FC = () => {
    const f = useCurrentFrame(); const t = f / FPS;
    const cena = CENAS.find((c) => t >= c.de && t < c.ate);
    const layout: Layout = cena ? cena.layout : 'cheia';
    const Gfx = cena?.gfx ? GFX[cena.gfx] : null;
    const semRosto = SEM_ROSTO || !!cena?.semRosto;
    return (
      <AbsoluteFill data-root style={{backgroundColor: C.fundo}}>
        <Audio src={staticFile('base.mp4')} />
        {SONS.map((s, i) => <Sequence key={'som' + i} from={F(s.de)} durationInFrames={Math.max(1, F(s.dur) + 2)} layout="none">
          <Audio src={staticFile(s.arquivo)} volume={s.volume} trimBefore={F(s.corte ?? 0)} /></Sequence>)}
        {(layout !== 'cheia' || semRosto) && <Painel />}
        {!semRosto && <Rosto layout={layout} t={t} />}
        {Gfx && <Gfx />}
        {ctaEm !== null && t >= ctaEm - 0.4 && <CTA de={ctaEm} layout={layout} />}
        {trocas.map((x) => <Transicao key={x} em={x} />)}
        <Legenda layout={layout} semRosto={semRosto} />
        {(getInputProps() as any).probe ? <Probe /> : null}
      </AbsoluteFill>
    );
  };
  return Main;
};

// ---------- folha da marca (para a pessoa aprovar cores e fontes antes do primeiro vídeo) ----------
export const FolhaDaMarca: React.FC = () => {
  const cores = Object.entries(C) as [string, string][];
  const s = VERT ? 1 : 0.8; const col = VERT ? 1 : 2;
  return <AbsoluteFill style={{background: C.fundo, padding: 70 * s, display: 'flex', flexDirection: 'column', gap: 40 * s}}>
    <div style={{display: 'flex', alignItems: 'center', gap: 30}}>
      {M.logo && <Img src={staticFile(M.logo)} style={{height: 120 * s}} />}
      <div style={{...FT.titulo, fontSize: 92 * s, color: C.texto, lineHeight: 1}}>{M.nome || 'Minha marca'}</div>
    </div>
    <div style={{display: 'grid', gridTemplateColumns: `repeat(${3 * col}, 1fr)`, gap: 20 * s}}>
      {cores.map(([nome, hex]) => <div key={nome} style={{borderRadius: RAIO, overflow: 'hidden', border: '3px solid rgba(255,255,255,0.25)'}}>
        <div style={{height: 150 * s, background: hex}} />
        <div style={{background: '#FFFFFF', padding: 12, ...FT.texto, fontSize: 30 * s, color: '#111'}}>{nome}<br /><b>{hex}</b></div>
      </div>)}
    </div>
    <div style={{...FT.titulo, fontSize: 84 * s, color: C.destaque, lineHeight: 1.05}}>Título em {fontes.titulo.familia}</div>
    <div style={{...FT.texto, fontSize: 50 * s, color: C.texto, lineHeight: 1.25}}>Texto de apoio em {fontes.texto.familia}. Ação, edição, atenção: acentos ok.</div>
    <div style={{display: 'flex', gap: 30, alignItems: 'center', flexWrap: 'wrap'}}>
      <div style={{padding: '22px 30px', borderRadius: RAIO, background: C.destaque, boxShadow: SOMBRA, ...FT.titulo, fontSize: 52 * s, color: sobre(C.destaque)}}>Card de destaque</div>
      <div style={{...FT.titulo, fontSize: 150 * s, color: C.destaque, lineHeight: 1}}>1.234</div>
    </div>
    <div style={{background: '#555', borderRadius: RAIO, padding: '40px 20px', textAlign: 'center', ...FT.legenda, fontSize: 64 * s,
      textShadow: '0 0 6px rgba(0,0,0,0.95), 0 4px 14px rgba(0,0,0,0.9)', textTransform: CAIXA_ALTA ? 'uppercase' : 'none'}}>
      <span style={{color: '#fff'}}>assim fica </span><span style={{color: C.destaque}}>a legenda</span>
    </div>
  </AbsoluteFill>;
};

// ---------- amostra do estilo (6 s): a pessoa aprova o jeito das animações antes do primeiro vídeo ----------
const AM_TOK: Tok[] = 'assim ficam as animações na sua marca'.split(' ').map((w, i) => ({text: w, s: 0.3 + i * 0.55, e: 0.3 + i * 0.55 + 0.5}));
export const AmostraDoEstilo: React.FC = () => {
  const f = useCurrentFrame(); const t = f / FPS; const a = VERT ? AREA.dividida : AREA.painel;
  const pags: Tok[][] = []; for (let i = 0; i < AM_TOK.length; i += MAXP) pags.push(AM_TOK.slice(i, i + MAXP));
  const pg = pags.find((p, k) => t >= p[0].s && (!pags[k + 1] || t < pags[k + 1][0].s)) ?? pags[0];
  return <AbsoluteFill style={{backgroundColor: C.fundo}}>
    <Painel />
    <Titulo at={0.1} texto={M.nome || 'Sua marca'} x={a.x} y={a.y} w={a.w} tamanho={92} />
    <Card at={1.0} texto="Uma ideia por cena" x={a.x} y={a.y + 150} w={Math.min(620, a.w)} />
    <Lista at={2.0} itens={['Grava', 'Manda', 'Aprova']} x={a.x} y={a.y + 300} w={a.w / 2} />
    <Numero at={3.3} ate={1234} x={a.x + a.w / 2} y={a.y + 330} w={a.w / 2} tamanho={150} />
    {t > 4.6 && t < 5.1 && <Transicao em={4.85} />}
    <div style={{position: 'absolute', top: VERT ? 1300 : DH - 200, left: 80, width: DW - 160, display: 'flex', justifyContent: 'center'}}><LinhaLegenda pagina={pg} f={f} /></div>
  </AbsoluteFill>;
};
````

### `remotion/src/cenas.tsx`
````tsx
// CENAS DO VÍDEO: o único arquivo que muda a cada vídeo.
// Tempos em segundos da linha do tempo JÁ CORTADA. A.<chave> = segundo em que a frase-âncora (projeto.json "anchors") é dita.
// Layouts: "cheia" (rosto em tela cheia), "dividida" (painel + rosto), "painel" (painel inteiro + rosto num quadrinho).
// Áreas livres para posicionar: AREA.dividida e AREA.painel (lib.tsx). Em "cheia", nada entra na caixa ROSTO.
import React from 'react';
import {A, C, AREA, Cena, Zoom, Titulo, Texto, Card, Lista, Numero, Foto, NomeCargo, Marcador, Logo} from './lib';

const a = AREA.dividida;   // atalho para a área livre do painel na "dividida"

export const CENAS: Cena[] = [
  {de: 0, ate: 3.2, layout: 'dividida', gfx: 'gancho'},     // gancho: elemento forte já no primeiro quadro
  {de: 3.2, ate: 7.5, layout: 'cheia', gfx: 'apresenta'},    // rosto em tela cheia com nome e cargo
  {de: 7.5, ate: 13, layout: 'dividida', gfx: 'passos'},
  {de: 13, ate: 15.5, layout: 'painel', gfx: 'numero'},   // termina antes da âncora 'cta': o CTA aparece em tela cheia
];

// Zoom de ênfase no rosto (só em tela cheia): na palavra-chave, número forte ou punchline. Use âncoras: {em: A.chave}
export const ZOOMS: Zoom[] = [{em: 5.0}];

export const GFX: Record<string, React.FC> = {
  gancho: () => (<>
    <Titulo at={0} texto="Você edita vídeo no braço?" x={a.x} y={a.y} w={a.w} tamanho={92} />
    <Card at={1.2} texto="Dá para editar conversando" x={a.x + 90} y={a.y + 330} w={a.w - 180} />
  </>),
  apresenta: () => <NomeCargo at={3.6} ate={7.2} nome="Seu nome" cargo="O que você faz" />,   // sem "y": acha sozinho um lugar livre fora do rosto
  passos: () => (<>
    <Titulo at={7.6} texto="Em 3 passos" x={a.x} y={a.y} w={a.w} tamanho={84} cor={C.destaque} />
    <Marcador at={8.1} x={a.x} y={a.y + 100} w={360} />
    <Lista at={[8.4, 9.6, 10.8]} itens={['Grava o vídeo', 'Manda para o Claude', 'Aprova a prévia']} x={a.x} y={a.y + 170} w={a.w} />
  </>),
  numero: () => (<>
    <Texto at={13.1} texto="tempo de edição" x={AREA.painel.x} y={AREA.painel.y + 40} w={AREA.painel.w} tamanho={60} alinhar="center" />
    <Numero at={13.4} de={0} ate={80} sufixo="% menos" x={AREA.painel.x} y={AREA.painel.y + 160} w={AREA.painel.w} tamanho={150} />
  </>),
};
````

### `remotion/comum.mjs`
````js
// Usado por stills.mjs, render.mjs e verificar.mjs. Um bundle por execução.
import {bundle} from '@remotion/bundler';
import {selectComposition} from '@remotion/renderer';
import path from 'path'; import fs from 'fs'; import os from 'os';
export const args = process.argv.slice(2);
export const opt = (k, d) => { const i = args.indexOf(k); return i >= 0 ? args[i + 1] : d; };
// navegador: --browser <caminho>, ou o que o 00_checar.sh achou (kit/navegador.txt), ou o Remotion baixa o dele
const kit = opt('--kit', path.join(os.homedir(), 'kit'));
const nav = fs.existsSync(path.join(kit, 'navegador.txt')) ? fs.readFileSync(path.join(kit, 'navegador.txt'), 'utf8').trim() : '';
export const browserExecutable = opt('--browser', nav || undefined);
export const concurrency = Math.max(1, Math.min(os.cpus().length, 4));
// limites de memória: sem eles o "compositor" do Remotion é morto (SIGKILL) em máquinas com pouca RAM
export const limites = {offthreadVideoCacheSizeInBytes: 1200 * 1024 * 1024, offthreadVideoThreads: 1, timeoutInMilliseconds: 240000};
// qualidade original: o desenho é em 1080 de largura (ou 1920 no horizontal) e o render sai na resolução do bruto (escala = largura do bruto / 1080)
const dj = path.resolve('src/data.json');
export const escala = fs.existsSync(dj) ? (JSON.parse(fs.readFileSync(dj, 'utf8')).escala ?? 1) : 1;
// 4K: o base.mp4 tem ~5 GB. O Remotion lê public/ direto do disco (patch_remotion_local.py) em vez de copiar a cada render
process.env.REMOTION_LOCAL_PUBLIC = path.resolve('public');
if (!fs.readFileSync('node_modules/@remotion/renderer/dist/esm/index.mjs', 'utf8').includes('REMOTION_LOCAL_PUBLIC')) {
  console.error('FALTA O PATCH DE 4K (um npm install desfez): rode "python3 ~/kit/scripts/patch_remotion_local.py" dentro desta pasta e tente de novo'); process.exit(1); }
export const preparar = async (id, inputProps = {}) => {
  const serveUrl = await bundle({entryPoint: path.resolve('src/index.ts'), symlinkPublicDir: true});   // public/base.mp4 é um link: não duplica o vídeo
  const composition = await selectComposition({serveUrl, id, inputProps, browserExecutable});
  return {serveUrl, composition};
};
let ult = -1;
export const progresso = ({progress}) => { const p = Math.floor(progress * 100); if (p !== ult && p % 5 === 0) { ult = p; console.log(new Date().toLocaleTimeString('pt-BR'), p + '%'); } };
````

### `remotion/stills.mjs`
````js
// Fotos (stills) para conferir antes de renderizar. Rodar dentro de remotion/:
//   node stills.mjs <pasta> --marca            -> folha da marca (marca.jpg)
//   node stills.mjs <pasta> --cenas            -> início, meio e fim de cada cena + trechos em tela cheia
//   node stills.mjs <pasta> 3.5 12 40.2        -> segundos escolhidos
import {renderStill} from '@remotion/renderer';
import fs from 'fs';
import {args, preparar, browserExecutable, limites} from './comum.mjs';
const dir = args[0]; fs.mkdirSync(dir, {recursive: true});
if (args.includes('--marca')) {
  const {serveUrl, composition} = await preparar('Marca');
  await renderStill({composition, serveUrl, frame: 0, output: `${dir}/marca.jpg`, imageFormat: 'jpeg', jpegQuality: 88, scale: 0.6, browserExecutable});
  console.log('ok', `${dir}/marca.jpg`); process.exit(0);
}
const {serveUrl, composition} = await preparar('Video');
let ts = args.slice(1).filter((x) => !x.startsWith('--') && !isNaN(+x)).map(Number);
if (args.includes('--cenas')) {
  const src = fs.readFileSync('src/cenas.tsx', 'utf8');
  const S = [...src.matchAll(/de: *([\d.]+), *ate: *([\d.]+)/g)].map((m) => [+m[1], +m[2]]);
  S.forEach(([a, b], i) => { ts.push(a + 0.8, (a + b) / 2, b - 0.4); const nx = S[i + 1]; if (nx && nx[0] - b > 2) ts.push((b + nx[0]) / 2); });
  ts.push(composition.durationInFrames / composition.fps - 1);
}
for (const t of ts) {
  const frame = Math.min(composition.durationInFrames - 1, Math.round(t * composition.fps));
  await renderStill({composition, serveUrl, frame, output: `${dir}/t${t.toFixed(1).padStart(6, '0')}.jpg`, imageFormat: 'jpeg', jpegQuality: 80, scale: 0.4, browserExecutable, ...limites});
}
console.log('ok', ts.length, 'fotos em', dir);
````

### `remotion/verificar.mjs`
````js
// Verificador de sobreposição: renderiza rápido (1/4 do tamanho, 1 de cada 2 quadros) e lista tudo que encosta em outra coisa.
// Rodar dentro de remotion/: node verificar.mjs      -> "OVL total 0" = nada sobreposto
import {renderMedia} from '@remotion/renderer';
import {preparar, browserExecutable, concurrency, limites} from './comum.mjs';
const inputProps = {probe: true};
const {serveUrl, composition} = await preparar('Video', inputProps);
const out = new Set();
await renderMedia({composition, serveUrl, codec: 'h264', inputProps, scale: 0.25, everyNthFrame: 2, muted: true, concurrency, browserExecutable, logLevel: 'error', ...limites,
  outputLocation: '/tmp/verificar.mp4', onBrowserLog: (l) => { if (l.text.startsWith('OVL')) out.add(l.text); }});
// agrupa: cada par de elementos que se encostam vira uma linha com o trecho (segundos) em que acontece
const fps = composition.fps, grupos = new Map();
for (const l of out) { const q = +l.split(' ')[1]; for (const par of l.split(' :: ')[1].split(' | ')) { const k = par.replace(/ \[.*\]$/, '');
  const g = grupos.get(k) ?? {de: q, ate: q, max: par}; g.de = Math.min(g.de, q); g.ate = Math.max(g.ate, q); g.max = par; grupos.set(k, g); } }
[...grupos.values()].sort((a, b) => a.de - b.de).forEach((g) => console.log(`OVL ${(g.de / fps).toFixed(1)}s a ${(g.ate / fps).toFixed(1)}s :: ${g.max}`));
console.log('OVL total', grupos.size, grupos.size ? '(corrigir posição/tamanho/tempo e rodar de novo)' : '(nada sobreposto)');
````

### `remotion/render.mjs`
````js
// Prévia e render final. Rodar dentro de remotion/:
//   node render.mjs <saida.mp4> --amostra             -> amostra de 6 s do estilo de animação (antes do primeiro vídeo)
//   node render.mjs <saida.mp4> --previa [--ate 20]    -> primeiros 20 s, metade do tamanho (para a pessoa aprovar o estilo)
//   node render.mjs <saida.mp4> --janelas ../trabalho/plan.json  -> só os trechos que mudaram num ajuste (depois: 07_emendar.py)
//   node render.mjs <saida.mp4>                        -> vídeo inteiro NA RESOLUÇÃO DO BRUTO (4K se o bruto for 4K). --scale força outra escala
import {renderMedia} from '@remotion/renderer';
import path from 'path';
import {args, opt, preparar, browserExecutable, concurrency, progresso, limites, escala} from './comum.mjs';
const out = path.resolve(args[0]); const amostra = args.includes('--amostra'); const previa = args.includes('--previa') || amostra;
const {serveUrl, composition} = await preparar(amostra ? 'Amostra' : 'Video');
const ultimo = composition.durationInFrames - 1;
const plano = opt('--janelas');
if (plano) {   // ajuste por partes: renderiza só as janelas, sem som (o som vem do base.mp4 novo na emenda)
  const fs = await import('fs'); const {windows} = JSON.parse(fs.readFileSync(plano, 'utf8')); const dir = path.join(path.dirname(out), 'janelas'); fs.mkdirSync(dir, {recursive: true});
  for (const [s, e] of windows) { await renderMedia({composition, serveUrl, codec: 'h264', browserExecutable, concurrency, ...limites, scale: Number(opt('--scale', escala)), crf: 12, muted: true,
    frameRange: [s, e], outputLocation: path.join(dir, `w${s}.mp4`), onProgress: progresso}); console.log('janela ok', s, e); }
  console.log('PRONTO', dir); process.exit(0);
}
await renderMedia({composition, serveUrl, codec: 'h264', outputLocation: out, browserExecutable, concurrency, onProgress: progresso, ...limites,
  ...(previa ? {scale: 0.5, crf: 23, frameRange: [0, Math.min(ultimo, Math.round(Number(opt('--ate', 20)) * composition.fps))]}
             : {scale: Number(opt('--scale', escala)), crf: 16, audioBitrate: '256k'})});
console.log('escala', previa ? 0.5 : Number(opt('--scale', escala)));
console.log('PRONTO', out);
````
