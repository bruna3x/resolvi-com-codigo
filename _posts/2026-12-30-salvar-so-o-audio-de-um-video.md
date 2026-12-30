---
layout: post
title: "Como salvar só o áudio de um vídeo pelo terminal"
date: 2026-12-30 09:00:00 -0300
resumo: "Um comando para transformar um vídeo em MP3, seja um arquivo do computador ou um vídeo da internet, e outro para converter uma pasta inteira de uma vez."
ferramentas: [FFmpeg, yt-dlp, PowerShell]
sistema: Windows
nivel: "Quem nunca programou"
---

Uma aula gravada, uma palestra, uma reunião: muitas vezes só o som interessa, para ouvir no celular ou no carro. O vídeo ocupa dez vezes mais espaço e não acrescenta nada. Separar o áudio é trabalho de um comando, com uma ferramenta gratuita chamada **FFmpeg**.

Há dois caminhos, conforme onde o vídeo está:

- **O vídeo já é um arquivo no seu computador:** use o FFmpeg.
- **O vídeo está na internet:** use o yt-dlp, que baixa direto só o áudio.

## Instalação (só na primeira vez)

Abra o PowerShell e cole:

```powershell
winget install Gyan.FFmpeg
```

Depois **feche e reabra o PowerShell**. Para conferir se funcionou:

```powershell
ffmpeg -version
```

Se aparecer um texto começando com `ffmpeg version`, está pronto.

## Vídeo que está no computador

Primeiro, leve o PowerShell até a pasta do vídeo. Se ele está em Downloads:

```powershell
cd Downloads
```

Agora o comando, trocando os dois nomes pelos seus:

```powershell
ffmpeg -i "aula.mp4" -vn -q:a 2 "aula.mp3"
```

O MP3 aparece na mesma pasta. O vídeo original não é alterado nem apagado.

Cada parte do comando:

| Parte | O que faz |
|---|---|
| `ffmpeg` | Chama o programa |
| `-i "aula.mp4"` | O arquivo de entrada (`i` de *input*) |
| `-vn` | Descarta o vídeo (*video: no*) |
| `-q:a 2` | Qualidade do áudio, de `0` (melhor, arquivo maior) a `9` (pior, arquivo menor) |
| `"aula.mp3"` | O arquivo de saída. A extensão define o formato |

As aspas são necessárias sempre que o nome do arquivo tiver espaço. Como não atrapalham quando não tem, vale usar sempre.

## O que você pode mudar

| Quero | Como |
|---|---|
| Arquivo menor | Aumente o número: `-q:a 5`. Para voz, a diferença quase não se ouve |
| Qualidade máxima | `-q:a 0` |
| Outro formato | Troque a extensão da saída: `"aula.m4a"`, `"aula.wav"`, `"aula.ogg"` |
| Só um trecho | Acrescente o início e o fim antes do `-vn` (veja abaixo) |
| Salvar em outra pasta | Escreva o caminho na saída: `"Music\aula.mp3"`. A pasta precisa existir |

### Só um trecho

Para guardar do minuto 1:30 ao minuto 5:00:

```powershell
ffmpeg -i "aula.mp4" -ss 00:01:30 -to 00:05:00 -vn -q:a 2 "trecho.mp3"
```

`-ss` é onde começa e `-to` é onde termina, no formato hora:minuto:segundo.

### Áudio para transcrição

Ferramentas de transcrição costumam pedir áudio em WAV, com um canal só e taxa de 16 kHz:

```powershell
ffmpeg -i "aula.mp4" -vn -ac 1 -ar 16000 "aula.wav"
```

`-ac 1` junta tudo em um canal (mono) e `-ar 16000` define a taxa.

### Sem perder qualidade nenhuma

Converter para MP3 comprime o som de novo, e toda compressão perde um pouco. Para tirar o áudio exatamente como está dentro do vídeo, sem recomprimir:

```powershell
ffmpeg -i "aula.mp4" -vn -c:a copy "aula.m4a"
```

`-c:a copy` significa "copie o áudio sem mexer". É quase instantâneo, mesmo em vídeo longo. Só funciona se a extensão da saída combinar com o tipo de áudio que está no vídeo: em arquivos MP4, quase sempre é `.m4a`.

## Uma pasta inteira de uma vez

É aqui que o terminal ganha de qualquer programa de clicar. Para converter todos os MP4 da pasta atual:

```powershell
Get-ChildItem *.mp4 | ForEach-Object {
    ffmpeg -i $_.FullName -vn -q:a 2 "$($_.BaseName).mp3"
}
```

Cole as três linhas de uma vez e aperte Enter. Cada vídeo gera um MP3 com o mesmo nome.

| Parte | O que faz |
|---|---|
| `Get-ChildItem *.mp4` | Lista todos os arquivos MP4 da pasta |
| `ForEach-Object { ... }` | Repete o que está entre chaves para cada arquivo da lista |
| `$_` | "O arquivo da vez" |
| `$_.FullName` | O caminho completo dele |
| `$_.BaseName` | O nome dele sem a extensão |

Para outros formatos de vídeo, troque `*.mp4` por `*.mkv`, `*.mov` ou `*.webm`.

## Vídeo que está na internet

Não precisa baixar o vídeo para depois extrair o som. O yt-dlp faz as duas coisas de uma vez:

```powershell
py -m yt_dlp -x --audio-format mp3 "https://endereco-do-video"
```

`-x` significa "extrair só o áudio". A instalação do yt-dlp e o que fazer quando o site exige login estão na receita [Como baixar um vídeo de um site pelo terminal]({{ '/receitas/baixar-video-de-um-site-pelo-terminal/' | relative_url }}).

> Vale o mesmo cuidado daquela receita: baixe só o que você tem direito de guardar.

## Se algo der errado

| O que aparece | Causa | Como resolver |
|---|---|---|
| `ffmpeg : O termo 'ffmpeg' não é reconhecido` | O FFmpeg não foi instalado, ou o PowerShell não foi reaberto | Refaça a instalação e reabra o PowerShell |
| `No such file or directory` | O PowerShell está em outra pasta, ou o nome foi digitado errado | Confira com `ls` se o arquivo aparece na pasta atual |
| `File 'aula.mp3' already exists. Overwrite? [y/N]` | Já existe um arquivo com esse nome | Digite `y` para substituir ou `n` para cancelar |
| `Output file does not contain any stream` | O vídeo não tem áudio | Não há o que extrair |
| `Invalid audio stream. Exactly one MP3 audio stream is required` | Você usou `-c:a copy` com saída `.mp3`, mas o áudio do vídeo não é MP3 | Troque a saída para `.m4a`, ou use `-q:a 2` no lugar de `-c:a copy` |
| O comando parte no meio do nome do arquivo | Faltaram as aspas em um nome com espaço | Coloque o nome entre aspas |

Para saber que tipo de áudio existe dentro de um vídeo, rode o FFmpeg só com a entrada:

```powershell
ffmpeg -i "aula.mp4"
```

Procure a linha que contém `Audio:`. Ela diz o formato (`aac`, `mp3`, `opus`), a taxa e o número de canais. O aviso `At least one output file must be specified` no fim é esperado: você pediu só para olhar.

## Resumo

**Uma vez só:**

```powershell
winget install Gyan.FFmpeg
```

Feche e reabra o PowerShell.

**Um vídeo do computador:**

```powershell
ffmpeg -i "aula.mp4" -vn -q:a 2 "aula.mp3"
```

**Todos os vídeos da pasta:**

```powershell
Get-ChildItem *.mp4 | ForEach-Object {
    ffmpeg -i $_.FullName -vn -q:a 2 "$($_.BaseName).mp3"
}
```

**Um vídeo da internet:**

```powershell
py -m yt_dlp -x --audio-format mp3 "https://endereco-do-video"
```

## Conceitos desta receita

- **Contêiner e fluxo:** um arquivo de vídeo é uma caixa (MP4, MKV) com fluxos separados dentro: um de imagem, um ou mais de som. Extrair o áudio é tirar um fluxo da caixa.
- **Codec:** o método usado para comprimir cada fluxo. AAC e MP3 são codecs de áudio.
- **Recomprimir e copiar:** converter para outro formato recomprime e perde um pouco de qualidade; `copy` tira o fluxo como está, sem perda.
- **Laço:** repetir o mesmo comando para vários itens. O `ForEach-Object` do PowerShell faz o papel do `for` do Python.
- **Opções de linha de comando:** letras precedidas de hífen (`-i`, `-vn`) que ajustam o que o programa faz, sempre escritas antes do arquivo a que se aplicam.
