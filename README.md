# clip-that ✂️

Skill para IAs cliparem vídeo longo igual OpusClip — live, podcast, gameplay, entrevista — e entregarem cortes curtos verticais prontos pra TikTok, Reels e Shorts, com legenda palavra por palavra, nota de potencial viral e título pronto pra postar. Sem assinatura mensal: o custo é o tempo de processamento.

## Como usar

Instale a skill na sua IA (Claude, Muse, Copilot, Cursor...) e mande o gatilho com o link ou arquivo:

```
/clip https://youtube.com/watch?v=...
/clip https://twitch.tv/videos/...
```

Só isso. A IA baixa o vídeo, transcreve com timestamps por palavra, lê a transcrição inteira, seleciona os trechos com potencial (frase forte, virada, polêmica, humor, emoção, número chocante), pontua cada corte de 0 a 100 com justificativa, corta em vertical 1080x1920 com legenda queimada palavra por palavra, e entrega de 5 a 10 cortes ordenados do melhor pro pior — cada um com título chamativo, descrição pronta e o tempo dele no vídeo original. Você posta o primeiro sem pensar.

Funciona com YouTube, VOD e clip da Twitch e arquivo local. Live ao vivo não se clipa em tempo real: a skill marca os momentos e clipa ao fim da live, ou em blocos de ~30 min.

## Por que não pagar o OpusClip?

Porque o trabalho é o mesmo — transcrever, pontuar, cortar vertical, legendar — e aqui ele roda na sua máquina, quando você quiser, sem limite de minutos por mês. Serve pra sua live/gameplay, pro seu podcast, e como serviço: clipar vídeo de cliente é produto vendável igual landing page.

## O que a skill ensina

- **Seleção com critério** — corte de 20 a 60 segundos, começa no gancho (nunca no "então, gente, hoje eu vou falar de..."), termina na conclusão da ideia, faz sentido sozinho sem ter visto o original.
- **Nota honesta de 0 a 100** — força do gancho nos 2 primeiros segundos, clareza sem contexto, emoção/humor, potencial de comentário. Nota é estimativa de potencial, não promessa de view.
- **Enquadramento em ordem de preferência** — crop no rosto de quem fala, crop central, ou fundo desfocado quando o crop cortaria informação importante (chat da live, placar, duas pessoas nas pontas).
- **Legenda palavra por palavra** queimada no vídeo, a partir dos timestamps da transcrição, com a palavra atual destacada.
- **Verificação obrigatória antes de entregar** — resolução, áudio audível, legenda sincronizada, início no gancho, rosto fora do corte. Corte com defeito conhecido não é entregue.

## Requisitos

A IA precisa de acesso a terminal com `yt-dlp`, `ffmpeg` e Whisper local (faster-whisper ou openai-whisper) — a skill manda instalar o que faltar antes de desistir. Vídeo de até ~30 min funciona bem; acima de 1h demora e pode ser clipado em partes.

## Limite honesto

Enquadramento em rosto é o ponto fraco do processo — quando a detecção falha, a skill volta pro crop central ou fundo desfocado em vez de entregar corte torto. Nota 90/100 significa trecho forte, não viralização garantida: algoritmo, horário e conta pesam tanto quanto o corte. E clipe conteúdo próprio ou com permissão do dono — a skill avisa antes quando o conteúdo é de terceiro.

## Arquivos

- `SKILL.md` — a skill completa: gatilho `/clip`, fluxo de download, transcrição, seleção, pontuação, corte, legenda, entrega e verificação.

## Licença

MIT — use, copie e melhore à vontade.

Feito por [Miguel Pires](https://github.com/miguelpiresmatiassilva) · TexWeb
