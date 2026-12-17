---
layout: post
title: "Como baixar um vídeo de um site pelo terminal"
date: 2026-12-17 09:00:00 -0300
resumo: "Um comando para salvar vídeo ou só o áudio, e o que fazer quando o site exige login e o comando responde que a URL não é suportada."
ferramentas: [Python, yt-dlp, FFmpeg]
sistema: Windows
nivel: "Quem nunca programou"
---

Extensões de navegador para baixar vídeo vivem quebrando, e sites de "download online" vêm cheios de propaganda. Programadores usam outra coisa: o **yt-dlp**, um programa de terminal gratuito que baixa vídeo de centenas de sites com um comando.

> Baixe só o que você tem direito de guardar: vídeos seus, conteúdo com licença livre ou material que o site permite salvar. Esta receita não funciona com streaming protegido, como Netflix e Prime Video, e não é para isso.

## O que você precisa

Três peças, instaladas uma vez só.

| Peça | Para que serve |
|---|---|
| yt-dlp | Encontra e baixa o vídeo |
| FFmpeg | Junta vídeo e áudio, que muitos sites entregam separados, e converte formatos |
| Deno | Executa o JavaScript que o YouTube exige. Sem ele, o YouTube falha |

Também precisa do Python, baixado de [python.org](https://www.python.org/downloads/).

## Instalação (só na primeira vez)

Abra o PowerShell e cole, uma linha por vez:

```powershell
py -m pip install -U "yt-dlp[default]"
winget install Gyan.FFmpeg
winget install DenoLand.Deno
```

Depois **feche e reabra o PowerShell**. Sem isso, ele não enxerga os programas recém-instalados.

## Baixando um vídeo

```powershell
py -m yt_dlp "https://endereco-do-video"
```

O arquivo é salvo na pasta em que o PowerShell está, com o título do vídeo como nome. Para abrir essa pasta, digite `explorer .`

Dois detalhes que derrubam quem está começando:

- **As aspas no endereço são obrigatórias.** Endereços costumam ter o símbolo `&`, que o PowerShell interpreta como comando.
- **Na instalação o nome é `yt-dlp`, com hífen. Para rodar é `yt_dlp`, com sublinhado.** O Python não aceita hífen em nome de módulo.

## O que você pode mudar

As opções entram entre `yt_dlp` e o endereço.

| Quero | Acrescente |
|---|---|
| Só o áudio, em MP3 | `-x --audio-format mp3` |
| Limitar a qualidade a 720p | `-S "res:720"` |
| Ver os formatos disponíveis antes de baixar | `-F` |
| Salvar em outra pasta | `-P "Videos"` |
| Escolher o nome do arquivo | `-o "minha-aula.mp4"` |
| Baixar a legenda em português | `--write-subs --sub-langs "pt.*"` |
| Só um vídeo, e não a playlist inteira | `--no-playlist` |

Exemplo combinando duas opções, para guardar só o áudio na pasta Músicas:

```powershell
py -m yt_dlp -x --audio-format mp3 -P "Music" "https://endereco-do-video"
```

## Quando aparece "Unsupported URL"

Foi o primeiro erro que eu levei, tentando salvar a gravação de uma aula numa plataforma de curso:

```plaintext
WARNING: [generic] Falling back on generic information extractor
ERROR: Unsupported URL: https://...
```

Acontece por dois motivos, que costumam vir juntos:

1. **O site não está na lista dos que o yt-dlp conhece.** No YouTube ele acha o vídeo sozinho; num site desconhecido, não.
2. **A página exige login.** O yt-dlp não está logado na sua conta, então recebe a tela de entrada em vez do vídeo.

A saída é parar de entregar o endereço da **página** e entregar o endereço do **vídeo**.

### Como achar o endereço do vídeo

1. No navegador, logado no site, abra a página do vídeo.
2. Aperte **F12** e clique na aba **Network** (Rede).
3. No campo de filtro, digite `m3u8`.
4. Aperte **F5** para recarregar e dê play no vídeo.
5. Clique com o botão direito na primeira linha que aparecer, que costuma se chamar `master.m3u8` ou `index.m3u8`, e escolha **Copy → Copy URL**.

Se nada aparecer com `m3u8`, troque o filtro por `mp4` e repita.

Agora rode o yt-dlp com esse endereço, dando um nome ao arquivo:

```powershell
py -m yt_dlp -o "aula.mp4" "COLE-AQUI-O-ENDERECO"
```

Esses endereços costumam valer por poucos minutos. Se demorar entre copiar e rodar, copie de novo.

> Não compartilhe esse endereço com ninguém. Ele pode carregar uma chave de acesso à sua conta.

### Como saber se o vídeo ainda existe

Na mesma aba Network, a coluna **Status** de cada linha diz o que o servidor respondeu:

| Status | Significa |
|---|---|
| `200` ou `206` | O vídeo existe e pode ser baixado |
| `403` | O servidor recusou o pedido. Às vezes resolve com a opção `--referer` (veja abaixo) |
| `404` ou `410` | O arquivo foi removido ou expirou |
| Nenhuma linha | A página nem tentou buscar o vídeo; também é sinal de que ele não existe mais |

Vídeo expirado não tem conserto pelo terminal: o yt-dlp só baixa o que o servidor ainda entrega. Nesse caso, resta pedir a gravação ao suporte do site. A lição prática é baixar enquanto o prazo está valendo.

## Se algo der errado

| O que aconteceu | Como resolver |
|---|---|
| `No module named yt_dlp` | A instalação não rodou, ou você usou `python` em vez de `py`. Refaça a primeira linha da instalação |
| `ffmpeg not found` ou vídeo sem som | O FFmpeg não foi instalado, ou o PowerShell não foi reaberto depois da instalação |
| YouTube falha com erro sobre JavaScript ou "n challenge" | Falta o Deno, ou o PowerShell não foi reaberto |
| Funcionava e parou de repente | Os sites mudam com frequência. Atualize repetindo a primeira linha da instalação |
| `ERROR: Unsupported URL` | Veja a seção acima |
| `HTTP Error 403: Forbidden` | Acrescente `--referer "https://endereco-do-site/"` ao comando, com o endereço do site onde o vídeo está |
| O comando quebra no meio do endereço | Faltaram as aspas em volta do endereço |

## Resumo

**Uma vez só:**

```powershell
py -m pip install -U "yt-dlp[default]"
winget install Gyan.FFmpeg
winget install DenoLand.Deno
```

Feche e reabra o PowerShell.

**Para baixar:**

```powershell
py -m yt_dlp "https://endereco-do-video"
```

**Se der "Unsupported URL":** F12, aba Network, filtro `m3u8`, play, copiar o endereço e rodar:

```powershell
py -m yt_dlp -o "aula.mp4" "COLE-AQUI-O-ENDERECO"
```

## Conceitos desta receita

- **Extrator:** a parte do yt-dlp que sabe onde cada site esconde o vídeo. Site sem extrator cai no modo genérico, que só funciona se o vídeo estiver exposto na página.
- **`.m3u8`:** não é o vídeo, e sim uma lista de pedacinhos de vídeo. O yt-dlp lê a lista, baixa os pedaços e o FFmpeg junta tudo em um arquivo.
- **Aba Network:** mostra tudo o que a página pede ao servidor. É o mesmo princípio do "Inspecionar" usado na receita de [salvar páginas em PDF]({{ '/receitas/salvar-pagina-web-em-pdf/' | relative_url }}).
- **Código de status:** o número com que o servidor responde a cada pedido. Os da casa dos 200 são sucesso; os da casa dos 400 são recusa ou arquivo inexistente.
