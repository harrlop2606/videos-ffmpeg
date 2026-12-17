# Informe · Práctica UD4 · Vídeo y audio con FFmpeg

Nombre y apellidos:Hugo Arrabal López
Grupo:2ºDAW

Este informe es lo único que se entrega. Copia los comandos tal como los has escrito
y los datos tal como los muestra la herramienta. Los pesos se anotan en kB.

## 1. Entorno

Primera línea de `ffmpeg -version`:

```
ffmpeg version 9.1-full_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers
```

Salida de la comprobación de los cuatro codificadores
(`ffmpeg -encoders | grep -E "libx264|libvpx-vp9|libmp3lame|libopus"` en Linux,
`ffmpeg -encoders | findstr "libx264 libvpx-vp9 libmp3lame libopus"` en Windows):

```
 V....D libx264              libx264 H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10 (codec h264)
 V....D libx264rgb           libx264 H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10 RGB (codec h264)
 V....D libvpx-vp9           libvpx VP9 (codec vp9)
 A....D libmp3lame           libmp3lame MP3 (MPEG audio layer 3) (codec mp3)
 A....D libopus              libopus Opus (codec opus)
```

## 2. Material de partida (ffprobe)

Datos que muestra `ffprobe -hide_banner` para cada archivo.

| Archivo | Contenedor | Códec | Resolución o canales | Duración | Tasa de bits | Peso |
|---------|------------|-------|----------------------|----------|--------------|------|
| entrada.mov | mov,mp4,m4a,3gp,3g2,mj2	 | vídeo h264 (High) + audio aac (LC) | 1280x720 | 00:00:15.00	 | 3537 kb/s | 6477 kB |
| entrada.wav | wav | pcm_s16le	 | 1 canal (mono) | 00:00:40.00	 | 705 kb/s | 3445 kB |

## 3. Conversiones

Una fila por archivo. «Códec según ffprobe» es lo que muestra `ffprobe` sobre el archivo
resultante, no lo que pediste en el comando.

| Archivo | Comando (una sola línea) | Códec según ffprobe | Peso | % del original |
|---------|--------------------------|---------------------|------|----------------|
| video.mp4 | ffmpeg -i entrada.mov -c:v libx264 -crf 23 -c:a aac -movflags +faststart video.mp4 | vídeo h264 (High) + audio aac (LC) | 1572 kB | 24,3 % |
| video.webm | 	ffmpeg -i entrada.mov -c:v libvpx-vp9 -crf 33 -b:v 0 -c:a libopus video.webm | vídeo vp9 (Profile 0) + audio opus | 619 kB | 9,6 % |
| audio.mp3 | 	ffmpeg -i entrada.wav -c:a libmp3lame -q:a 4 audio.mp3 | mp3 (mp3float), 44100 Hz, mono | 349 kB | 10,1 % |
| audio.opus | 	ffmpeg -i entrada.wav -c:a libopus -ac 1 -b:a 32k audio.opus | opus, 48000 Hz, mono | 178 kB | 5,2 % |

El porcentaje del vídeo se calcula sobre `entrada.mov` y el del audio sobre `entrada.wav`.

## 4. Recorte, redimensionado y fotograma

| Archivo | Comando (una sola línea) | Resultado según ffprobe (duración y resolución) |
|---------|--------------------------|--------------------------------------------------|
| recorte.mp4 | ffmpeg -i entrada.mov -ss 2 -t 8 -vf scale=640:-2 -c:v libx264 -crf 23 -c:a aac recorte.mp4 | Duración 00:00:08.00, resolución 640x360 |
| poster.jpg | ffmpeg -i entrada.mov -ss 3 -frames:v 1 poster.jpg | Una sola imagen (duración 00:00:00.04), resolución 1280x720 |

## 5. Efecto de -crf

Vídeo sin audio (`-an`) codificado con H.264 y cuatro valores de `-crf`. Reprodúcelos y
compáralos antes de contestar.

| -crf | Peso | ¿Se nota la pérdida de calidad? |
|------|------|---------------------------------|
| 18 | 4272 kB | No |
| 23 | 1434 kB | Levemente |
| 28 | 533 kB | Levemente |
| 35 | 222 kB | Si |

Conclusión: al subir el valor de -crf el peso baja muy deprisa: de 4272 kB con -crf 18 a 222 kB con -crf 35, que es solo un 5 % del tamaño inicial. Con -crf 18 no noté pérdida; empiezo a notarla levemente a partir de -crf 23, y con -crf 35 se ve claramente. Para la web elegiría -crf 28: pesa 533 kB, un 37 % de lo que pesa con -crf 23 (1434 kB), y la pérdida sigue siendo leve, así que la página carga mucho más rápido sin un deterioro molesto.

## 6. Contenido de la carpeta

Pega la salida de `ls -l` (Linux) o de `dir` (Windows), entre las tres comillas.

```
-a---l        17/12/2026     22:45         226894 v35.mp4                                                                                                                                               
-a---l        17/12/2026     22:32        1609959 video.mp4                                                                                                                                             
-a---l        17/12/2026     22:32         634242 video.webm
```
