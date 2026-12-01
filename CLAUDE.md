# Universo en 1 Minuto (@fisicacosmica)

Cuenta de Instagram Reels / YouTube Shorts de astronomía y física. Todo en español rioplatense ("sentís", "podés", "seguinos").

## Flujo
- Semana: 3–4 videos, base 1 hallazgo + 3 curiosidades, flexible. Proceso completo en `contenido/PROCESO.md`.
- Guiones en `contenido/`, specs en `produccion/specs/`, render con `python produccion/build_video.py <spec>` (ffmpeg + edge-tts + imágenes NASA). Ver `produccion/README.md`.
- Una tarea programada ("universo-semana-contenido", domingos 18:47) hace todo el ciclo y manda los videos al dueño.

## Reglas
- Solo imágenes reales de NASA/ESA con `nasa_id` verificado; nunca IA generativa de video ni ilustraciones inventadas.
- Voz por defecto `es-ES-AlvaroNeural`. Videos ≤ 58 s, 1080×1920.
- Datos siempre con 2 fuentes; lo no confirmado va como "posible"/"candidato".
- Publicación (decisión del dueño, 2026-11-20): se publica SOLO en Instagram `@fisicacosmica` sin pedir OK, pero únicamente si el video pasó la verificación (2 fuentes, "posible" donde corresponda, frames revisados). Si algo falla: no publicar y avisar.
- Aviso previo: cada video nuevo se le manda al dueño apenas se renderiza (domingo) para que lo vea antes del día de publicación (lun/mié/vie/sáb-dom). Si responde "cancelar"/"no subas X", no se publica.
- Cómo se publica (desde el 2026-12-01): rutina en la nube "Universo en la nube" (domingo, lunes, miércoles y viernes), que sigue `contenido/NUBE.md`. Render y publicación en el entorno remoto de Composio, sin la PC. Las tareas locales `universo-semana-contenido` y `universo-publicar` quedaron apagadas: no reactivarlas mientras la rutina esté activa. En la PC, `git pull` antes de tocar nada.
- Ya publicado: 04 (planeta enano 2026 ED138) el 2026-11-20; 02 (cielo azul) el 2026-11-25; 05 (sin Luna) el 2026-11-30. Perfil: foto PERFIL-FINAL.png, nombre "Universo en 1 Minuto", bio cargada.
