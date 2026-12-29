# Editar vídeo do zero

Skill para o Claude que leva quem nunca editou um vídeo do "tenho um vídeo gravado" até o MP4 pronto para postar.

## O que ela faz

1. Prepara as ferramentas de edição: Whisper, Remotion e ffmpeg.
2. Monta a sua identidade visual (cores, fontes e logo), a partir do que você já tem ou do zero.
3. Aprende o estilo de animação pelos vídeos de referência que você mandar.
4. Edita o vídeo com cortes de silêncio e de erros de fala, áudio limpo, legenda palavra por palavra, zooms e chamada final.
5. Se você quiser, inclui animações, ajuste de luz e cor e efeitos sonoros.
6. Também cria vídeo sem você aparecer, com a sua própria voz clonada no Voice Studio.

Antes do vídeo final, você aprova o plano de cortes e uma prévia de 20 segundos.

## Como instalar

**Claude Code no Windows (PowerShell)**

```powershell
git clone https://github.com/lucasmachadoux/editar-video-do-zero "$HOME\.claude\skills\editar-video-do-zero"
```

**Claude Code no Mac (Terminal)**

```bash
git clone https://github.com/lucasmachadoux/editar-video-do-zero ~/.claude/skills/editar-video-do-zero
```

Sem Git: baixe o `SKILL.md` e salve em `.claude/skills/editar-video-do-zero/`, dentro da sua pasta de usuário.

Para editar no próprio computador pelo Claude Code, você também precisa de ffmpeg, Node.js 22 ou mais novo e Python 3.10 ou mais novo. O guia explica como instalar.

## Como usar

Abra uma sessão nova e escreva:

> Quero editar um vídeo

O Claude conduz o resto, uma pergunta por vez.

## Cuidados

- Clone só a sua voz, ou a de quem autorizou por escrito.
- Ative o rótulo de conteúdo gerado por IA da plataforma quando usar voz clonada.
- Use fotos e materiais de terceiros só com permissão ou licença livre, e com crédito.

## Licença

[MIT](LICENSE): use, modifique e compartilhe, mantendo o aviso de autoria.
