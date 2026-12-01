# Universo en la nube (sin la PC)

La rutina "Universo en la nube" corre domingo, lunes, miércoles y viernes a las 21:00 UTC (18:00 en Argentina) y sigue esta guía.
Rama de trabajo: `claude/contenido-astronomia` (hacer `git checkout` y `git pull` antes de nada; commit y push al terminar, sin forzar).
Este repositorio es público: nunca guardar claves, IDs de cuentas, enlaces temporales ni datos personales.

## Cómo lo usa el dueño (desde el celular)
En la sesión de la rutina (claude.ai/code) puede escribir en lenguaje normal:
- "no subas el 06" → marcarlo en `contenido/CALENDARIO.md` como `CANCELADO por el dueño`, commit y push.
- "subí el 06 ahora" → seguir "Publicar" con ese video.
- "cambiá tal frase del 06" → corregir guion y spec, volver a verificar y renderizar, commit y push.
- "estado" → qué está publicado, qué sale y cuándo, y qué falló.

## Render (siempre en el entorno remoto de Composio, `COMPOSIO_REMOTE_WORKBENCH`)
1. `git clone --depth 1 -b claude/contenido-astronomia <url de este repo>` (o `git pull` si ya está). Los cambios tienen que estar subidos antes.
2. `pip install -q edge-tts pillow imageio-ffmpeg`
3. `python produccion/build_video.py produccion/specs/<spec>.json` tarda unos 4–5 minutos y el límite por celda es 180 s: lanzarlo con `subprocess.Popen` escribiendo a un log, y esperar en celdas siguientes.
4. Subir con `upload_local_file` el `.mp4` y la hoja `-contactos.png` de `produccion/salida/`.

## Domingo: preparar la semana (no publica)
Seguir `contenido/PROCESO.md` (pasos 1 a 5) y escribir los specs (`produccion/README.md`). Renderizar cada video, revisar la hoja de contactos (cada imagen coincide con lo que se dice) y corregir lo que no. Terminar con un resumen para el dueño: por video, día, título, enlace al mp4 y texto de publicación; avisar que puede cancelar cualquiera. Enviar una notificación si hay herramienta para eso.

## Lunes, miércoles y viernes: publicar (máximo 1 por corrida)
1. En `CALENDARIO.md` elegir el próximo video que corresponda, no publicado ni cancelado. Si uno está frenado y nadie lo corrigió, saltearlo.
2. Comprobar que no esté ya en Instagram: `INSTAGRAM_GET_IG_USER_MEDIA` (cuenta Composio con alias `fisicacosmica`), comparando captions. Si hoy ya se publicó algo, no publicar.
3. Verificar: el guion tiene 2 fuentes por cifra clave y lo no confirmado va como "posible"/"candidato". Renderizar y mirar la hoja de contactos de verdad (descargar el PNG y abrirlo). **Si no se puede mirar, no publicar y avisar.**
4. `INSTAGRAM_POST_IG_USER_MEDIA` con `ig_user_id: "me"`, `media_type: "REELS"`, `video_file` (s3key del paso de render) y el "Texto para la publicación" del guion como `caption`. Esperar `FINISHED` con `INSTAGRAM_GET_POST_STATUS` y recién ahí `INSTAGRAM_POST_IG_USER_MEDIA_PUBLISH`. Usar siempre la cuenta `fisicacosmica`, nunca otra.
5. Antes de reintentar una publicación dudosa, volver a mirar `INSTAGRAM_GET_IG_USER_MEDIA`.
6. Marcar PUBLICADO con fecha y link en `CALENDARIO.md` y `cola.md`, commit y push. Avisar con el link.

Si algo falla: no improvisar otra vía ni reintentar en bucle; contar qué quedó hecho y qué falta.
Solo Instagram. No publicar en YouTube ni mandar mensajes a terceros.
