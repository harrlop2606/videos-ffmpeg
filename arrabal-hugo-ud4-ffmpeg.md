# Informe · Práctica UD4 · Vídeo y audio con FFmpeg

Nombre y apellidos:
Grupo:

Este informe es lo único que se entrega. Copia los comandos tal como los has escrito
y los datos tal como los muestra la herramienta. Los pesos se anotan en kB.

## 1. Entorno

Primera línea de `ffmpeg -version`:

```
(pega aquí la línea)
```

Salida de la comprobación de los cuatro codificadores
(`ffmpeg -encoders | grep -E "libx264|libvpx-vp9|libmp3lame|libopus"` en Linux,
`ffmpeg -encoders | findstr "libx264 libvpx-vp9 libmp3lame libopus"` en Windows):

```
(pega aquí la salida)
```

## 2. Material de partida (ffprobe)

Datos que muestra `ffprobe -hide_banner` para cada archivo.

| Archivo | Contenedor | Códec | Resolución o canales | Duración | Tasa de bits | Peso |
|---------|------------|-------|----------------------|----------|--------------|------|
| entrada.mov |  |  |  |  |  |  |
| entrada.wav |  |  |  |  |  |  |

## 3. Conversiones

Una fila por archivo. «Códec según ffprobe» es lo que muestra `ffprobe` sobre el archivo
resultante, no lo que pediste en el comando.

| Archivo | Comando (una sola línea) | Códec según ffprobe | Peso | % del original |
|---------|--------------------------|---------------------|------|----------------|
| video.mp4 |  |  |  |  |
| video.webm |  |  |  |  |
| audio.mp3 |  |  |  |  |
| audio.opus |  |  |  |  |

El porcentaje del vídeo se calcula sobre `entrada.mov` y el del audio sobre `entrada.wav`.

## 4. Recorte, redimensionado y fotograma

| Archivo | Comando (una sola línea) | Resultado según ffprobe (duración y resolución) |
|---------|--------------------------|--------------------------------------------------|
| recorte.mp4 |  |  |
| poster.jpg |  |  |

## 5. Efecto de -crf

Vídeo sin audio (`-an`) codificado con H.264 y cuatro valores de `-crf`. Reprodúcelos y
compáralos antes de contestar.

| -crf | Peso | ¿Se nota la pérdida de calidad? |
|------|------|---------------------------------|
| 18 |  |  |
| 23 |  |  |
| 28 |  |  |
| 35 |  |  |

Conclusión: qué ocurre con el peso al subir el valor, a partir de qué valor empiezas a notar
la pérdida y cuál elegirías para la web y por qué.

## 6. Contenido de la carpeta

Pega la salida de `ls -l` (Linux) o de `dir` (Windows), entre las tres comillas.

```
(pega aquí el listado)
```
