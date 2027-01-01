# clip-that — clipar vídeo igual OpusClip

## Gatilho: /clip + link ou arquivo

Quando o usuário disser **`/clip` seguido de um link ou arquivo de vídeo** (ex.: `/clip https://youtube.com/watch?v=...`, `/clip https://twitch.tv/videos/...`, ou um arquivo anexado), execute sem pedir mais nada:

1. Baixe ou obtenha o vídeo (yt-dlp para YouTube/Twitch; arquivo local usa direto).
2. Transcreva com timestamps por palavra.
3. Analise a transcrição e selecione os trechos com potencial viral.
4. Pontue cada corte de 0 a 100, com justificativa de uma linha.
5. Corte em vertical 1080x1920, com legenda palavra por palavra queimada.
6. Entregue os cortes ordenados do melhor pro pior, cada um com título chamativo e descrição pronta pra postar.

Se o usuário disser só `/clip` sem link nem arquivo, peça o link — é a única pergunta permitida.

## O que é

- Transforma vídeo longo (live, podcast, gameplay, entrevista, aula) em cortes curtos verticais prontos pra TikTok/Reels/Shorts — o que o OpusClip faz, sem pagar assinatura.
- O julgamento de "trecho bom" é da IA lendo a transcrição; o corte, enquadramento e legenda são determinísticos (ffmpeg). Não prometa viralização: entregue cortes bem escolhidos e bem feitos, com a nota explicando o porquê.
- Quantidade padrão: 5 a 10 cortes por vídeo de até ~30 min. Se o usuário pedir um número, obedeça o número.

## Fluxo completo

### 1. Obter o vídeo

- **YouTube / Twitch VOD / clip da Twitch:** `yt-dlp -f "bv*[height<=1080]+ba/b" --merge-output-format mp4 -o fonte.mp4 <link>`. Se o yt-dlp não estiver instalado, instale (`pip install yt-dlp`) antes de desistir.
- **Arquivo local:** use o arquivo como está; confira duração e resolução com `ffprobe`.
- **Live da Twitch ao vivo:** não dá pra clipar o futuro. Marque os momentos bons enquanto rola e clipe ao fim da live, ou em blocos de ~30 min (baixar o VOD parcial e clipar a leva). Avise o usuário qual caminho vai seguir.
- **Clip pronto da Twitch:** pule a seleção de trecho; só reformate (vertical, legenda, título).

### 2. Transcrever com timestamps

- Extraia o áudio (`ffmpeg -i fonte.mp4 -vn -ar 16000 -ac 1 audio.wav`) e transcreva com Whisper local (faster-whisper ou openai-whisper; instale se faltar), pedindo timestamps por palavra (`word_timestamps=True`).
- Idioma: detecte ou fixe `pt` quando o conteúdo for brasileiro. Modelo `small` é o equilíbrio; `medium` se o áudio for ruim e houver tempo.
- Guarde a transcrição com os tempos — ela é a base da seleção E da legenda. Sem timestamp por palavra, não há legenda palavra por palavra sincronizada.

### 3. Selecionar e pontuar os trechos

Leia a transcrição inteira e marque candidatos com potencial de corte:

- **Frase forte** — afirmação que funciona sozinha, sem contexto.
- **Virada** — antes/depois, revelação, "ninguém te conta isso".
- **Polêmica** — opinião que gera comentário (sem inventar treta que não está no vídeo).
- **Humor** — punchline, reação, erro engraçado.
- **Emoção** — história pessoal, momento sincero.
- **Número/dado chocante** — estatística ou valor que prende nos 2 primeiros segundos.

Regras de corte:

- Duração ideal: **20 a 60 segundos**. Menos de 15s só se a frase for perfeita; mais de 90s perde retenção.
- Comece **no gancho**, não na introdução do assunto. Corte o "então, gente, hoje eu vou falar de..." — o corte abre na frase que prende.
- Termine na conclusão da ideia ou no punchline, nunca no meio da frase. Ajuste início/fim pelas fronteiras de palavra da transcrição.
- Cada corte precisa fazer sentido **sozinho**, sem ter visto o vídeo original.
- Não repita o mesmo momento em dois cortes.

Pontuação 0–100 por corte, com justificativa curta e honesta (ex.: "87 — frase forte + polêmica, abre com gancho"). Critérios: força do gancho nos 2s iniciais, clareza sem contexto, emoção/humor, potencial de comentário/compartilhamento. Nota é estimativa de potencial, não promessa de view — diga isso se o usuário tratar como garantia.

### 4. Cortar e enquadrar (ffmpeg)

Saída: **1080x1920 (9:16), 30fps, H.264 + AAC**, áudio normalizado (loudnorm ou volume consistente entre os cortes).

Enquadramento, nesta ordem de preferência:

1. **Crop no rosto** de quem fala, quando der pra detectar o rosto de forma confiável e ele ficar estável no quadro.
2. **Crop central** do vídeo original (9:16 do meio) — padrão seguro pra gameplay e tela dividida.
3. **Fundo desfocado** — vídeo original inteiro no centro, fundo é ele mesmo borrado e ampliado preenchendo o 9:16. Use quando o crop central cortar informação importante (chat da live, placar, duas pessoas nas pontas).

Enquadramento em rosto é o ponto fraco do processo: se a detecção falhar ou o rosto sair do quadro, volte pro crop central ou fundo desfocado em vez de entregar corte torto.

### 5. Legenda palavra por palavra

- Queimada no vídeo (não arquivo separado), a partir dos timestamps por palavra da transcrição.
- Estilo: fonte grande e legível, poucas palavras por vez (2–4), palavra atual destacada em cor diferente (ex.: amarelo), contorno/sombra pra ler em qualquer fundo, posição no terço inferior sem cobrir o rosto.
- Gere o arquivo de legenda (.ass permite destaque por palavra) e queime com ffmpeg (`-vf subtitles=...` ou `ass=...`).
- Confira a sincronia num trecho de cada corte antes de entregar — legenda atrasada mata retenção.

### 6. Título e descrição

Para cada corte, entregue junto:

- **Título chamativo** — curto, com o gancho do trecho, sem clickbait que o vídeo não cumpre.
- **Descrição pronta pra postar** — 1–3 linhas + hashtags do nicho, no tom da plataforma.
- **Nota e justificativa** do corte, e o tempo dele no vídeo original (ex.: 12:34–13:21).

## Entrega

- Pasta com os cortes nomeados por ordem de nota: `01-nota87-titulo-curto.mp4`, `02-nota81-...`, etc.
- Resumo em texto: quantos cortes, a lista com nota/título/duração, e onde estão os arquivos.
- Ordene do melhor pro pior — o usuário posta o primeiro sem pensar.

## Verificação antes de entregar (obrigatória)

Confira cada corte, arquivo por arquivo:

1. Arquivo existe e abre; resolução **1080x1920**.
2. **Áudio audível** — confira volume (volumedetect); corte mudo é erro, não entrega.
3. Legenda presente, legível e **sincronizada** com a fala.
4. Início no gancho e fim em fronteira de frase — nada cortado no meio da palavra.
5. Enquadramento não cortou o rosto nem a informação importante.

Se um corte falhar em qualquer item, refaça ele antes de entregar. Não entregue lote com defeito conhecido.

## Limites honestos

- **Vídeo longo demora.** Transcrição + render de vários cortes leva tempo real; até ~30 min de fonte funciona bem. Acima de 1h, avise que vai demorar e considere clipar em partes.
- **Enquadramento em rosto** é o ponto fraco — crop central e fundo desfocado são os planos B, não vergonha.
- **Nota não é garantia.** 90/100 significa trecho forte, não view prometida. Algoritmo, horário e conta pesam tanto quanto o corte.
- **Direitos:** clipe conteúdo próprio ou com permissão do dono. Não republicar obra alheia como própria, não remover marca d'água/crédito de outro criador, e credite a fonte na descrição quando o conteúdo não for do usuário. Clipar live de terceiro pra farmar view na conta dele é problema de direitos e de plataforma — avise antes.
- Live ao vivo não se clipa em tempo real; é marcar momento e cortar depois, ou em blocos.

## Por que usar

- Ferramentas de clipagem cobram assinatura mensal pra fazer exatamente isto: transcrever, pontuar, cortar vertical, legendar. Aqui o custo é o tempo de processamento — a skill é sua, roda quando você quiser, sem limite de minutos por mês.
- Serve pra sua live/gameplay, podcast, e como serviço: clipar vídeo de cliente é produto vendável igual landing page.
