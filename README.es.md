# Content2Video ARCKHÉ

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

Entra un enlace, sale un video editable. El proyecto lee una pÃ¡gina, crea el guion, el storyboard, la narraciÃ³n, los subtÃ­tulos y el motion design en HyperFrames, deja todo disponible para revisiÃ³n y solo entonces renderiza el MP4.

El estÃ¡ndar actual es un video vertical en portuguÃ©s brasileÃ±o, de aproximadamente 1 minuto y con un 30% de tolerancia (42â€“78 s), voz fija `pt-BR-FranciscaNeural` y calificaciÃ³n mÃ­nima de 8. El idioma de la pÃ¡gina de origen no cambia la voz: una fuente en inglÃ©s sigue recibiendo narraciÃ³n en pt-BR, salvo que se solicite explÃ­citamente lo contrario.

[Abrir la guÃ­a visual](https://linnoff88-dev.github.io/ Â· [Plan del proyecto](docs/plano_content2video_ARCKHÉ.md)

VersiÃ³n actual: `v1.06.00`. El historial y las evoluciones planificadas estÃ¡n en el [ROADMAP](ROADMAP.md).

## Arquitectura y proveedores de la versiÃ³n actual

La `v1.06.00` no usa un servicio externo de generaciÃ³n de video. El resultado actual es una composiciÃ³n programable: el agente crea el guion y las escenas, HyperFrames organiza y anima los elementos, y FFmpeg entrega el MP4.

| Componente | Responsabilidad actual | Â¿Genera clips con IA? |
|---|---|---|
| Codex vÃ­a OAuth o OpenAI API | Investiga la fuente, planifica el video y crea o edita el guion, HTML, las escenas y los metadatos | No |
| HyperFrames | Arma la lÃ­nea de tiempo, anima, valida, abre el editor y renderiza la composiciÃ³n | No; renderiza la composiciÃ³n creada |
| Edge TTS | Genera la narraciÃ³n, usando `pt-BR-FranciscaNeural` para las salidas en portuguÃ©s brasileÃ±o | No |
| FFmpeg/FFprobe | Procesa audio y video, verifica el archivo y adjunta el CTA al MP4 final | No |
| Medios locales | Proporcionan imÃ¡genes, videos, fuentes, Ã­conos y otros archivos usados por las escenas | No por sÃ­ solos |

`AI_PROVIDER=codex` y `AI_PROVIDER=openai` eligen cÃ³mo se ejecuta el agente de producciÃ³n. Esta configuraciÃ³n no elige un generador de clips y no significa que el video sea generado por los modelos de video de OpenAI.

En esta versiÃ³n no estÃ¡n integrados proveedores de clips generativos ni avatares, como HeyGen, Veo, Runway, Kling o Sora. Por lo tanto, la interfaz todavÃ­a no permite elegir un proveedor de video, un modelo, la duraciÃ³n del clip ni crÃ©ditos de ese tipo de servicio.

El flujo actual produce principalmente motion graphics, tipografÃ­a animada, diagramas, imÃ¡genes y medios locales. Un proyecto puede usar un video ya disponible como medio, pero Content2Video no solicita ese clip a un proveedor generativo.

### EvoluciÃ³n prevista

Una versiÃ³n futura podrÃ¡ permitir elegir por escena entre:

- composiciÃ³n y motion graphic de HyperFrames;
- clip generado con IA;
- presentador o avatar;
- imagen animada;
- medio enviado o seleccionado por el usuario.

Esta evoluciÃ³n deberÃ¡ registrar en cada escena el proveedor, el modelo, la duraciÃ³n, el estado de la solicitud, el costo estimado y los crÃ©ditos efectivamente consumidos. La integraciÃ³n tambiÃ©n deberÃ¡ mantener una opciÃ³n de respaldo para HyperFrames o medios locales cuando un proveedor falle o no se seleccione.

## Requisitos previos

- Node.js 22 o superior;
- FFmpeg y FFprobe;
- `curl`, usado por la verificaciÃ³n de estado de `start.sh`;
- Codex CLI autenticado con `codex login` (predeterminado), o una clave de OpenAI configurada en `.env`;
- acceso a internet para leer la URL y obtener HyperFrames en la primera ejecuciÃ³n.

Comprueba la instalaciÃ³n:

```bash
node --version
ffmpeg -version
codex --version
codex login status
```

## InstalaciÃ³n

```bash
git clone https://github.com/linnoff88-dev/content2video.git
cd content2video
cp .env.example .env
npm install
```

El `.env` real nunca se versiona. Los valores predeterminados documentados estÃ¡n en `.env.example`. De manera predeterminada, `APP_HOST=0.0.0.0` y `PREVIEW_HOST=0.0.0.0` ponen la interfaz y el editor a disposiciÃ³n de todas las interfaces de red de la mÃ¡quina.

## Usar la interfaz

Inicia el servidor en segundo plano:

```bash
./start.sh
```

El script crea `.runtime/content2video.pid`, guarda la salida en `.runtime/content2video.log` y evita iniciar una segunda instancia. Para detener el servidor y los editores que abriÃ³:

```bash
./stop.sh
```

`stop.sh` valida que el PID pertenezca a este proyecto antes de enviar `SIGTERM`, espera hasta 10 segundos a que el proceso se cierre normalmente y usa `SIGKILL` solo si el proceso no responde. Los archivos de ejecuciÃ³n en `.runtime/` no se versionan.

En la misma mÃ¡quina, abre `http://127.0.0.1:3080`. En otra computadora, celular o tableta de la red local, usa la IP de la mÃ¡quina que ejecuta Content2Video, por ejemplo:

```text
http://192.168.2.99:3080
http://192.168.1.172:3080
```

Lista las direcciones disponibles con `hostname -I`. La direcciÃ³n `0.0.0.0` es solo la direcciÃ³n de escucha del servidor y no debe escribirse en el navegador.

### OperaciÃ³n y diagnÃ³stico

```bash
# iniciar
./start.sh

# consultar el proceso
cat .runtime/content2video.pid

# seguir el registro
tail -f .runtime/content2video.log

# detener
./stop.sh
```

`APP_PORT` sigue tomando su valor de `.env` (predeterminado `3080`). Es posible sobrescribir los parÃ¡metros para una ejecuciÃ³n especÃ­fica:

```bash
APP_PORT=4080 ./start.sh
```

Para restringir la interfaz a una direcciÃ³n especÃ­fica, define `APP_HOST` y `PREVIEW_HOST` antes del comando o modifica `.env`. Los scripts dan prioridad a las variables indicadas en la terminal.

> Seguridad: la interfaz no tiene inicio de sesiÃ³n. Ãšsala solo en redes confiables y limita el puerto `3080` a la LAN en el firewall. No redirijas este puerto en el router ni expongas el servicio directamente a internet.

TambiÃ©n es posible ejecutarlo en primer plano, lo que resulta Ãºtil durante el desarrollo:

```bash
npm start
```

En la interfaz:

1. Pega el enlace de la pÃ¡gina o el artÃ­culo.
2. Si quieres orientar el enfoque, completa **Objetivo del video**. Esta instrucciÃ³n complementa el enlace y define el pÃºblico, el enfoque y el mensaje sin sustituir los datos de la fuente.
3. Elige **9:16 Vertical** (`1080 Ã— 1920`) o **16:9 Horizontal** (`1920 Ã— 1080`).
4. En el menÃº desplegable **Forma de hablar**, elige **Popular y sencillo**, **ConversaciÃ³n natural** o **TÃ©cnico y detallado**. El estilo popular predeterminado usa frases cortas y palabras comunes, y explica los tÃ©rminos difÃ­ciles con ejemplos.
5. En el menÃº desplegable **Ritmo del habla**, elige **Tranquilo** (`-10%`), **Natural** (`+0%`) o **RÃ¡pido** (`+12%`).
6. Deja marcada la opciÃ³n **Agregar CTA ARCKHÉ AI al final** o desmÃ¡rcala para crear el video sin el cierre.
7. Elige el **Preset visual**. El predeterminado **AutomÃ¡tico â€” el plan decide** analiza la fuente, el pÃºblico y el formato para definir una direcciÃ³n especÃ­fica; los demÃ¡s presets aplican lineamientos visuales definidos. Usa **Editar preset en otra pantalla** para ajustar la paleta, la tipografÃ­a, la composiciÃ³n, el movimiento y los medios.
8. Haz clic en **Crear direcciÃ³n visual**. El sistema investiga la fuente y prepara solo el briefing, el storyboard y una escena piloto.
9. En la etapa de revisiÃ³n visual, comprueba la imagen. Usa **Aprobar visual y producir**, **Editar preset** o **Actualizar escena piloto**. La voz y las escenas completas solo se generan despuÃ©s de la aprobaciÃ³n.
10. Durante la producciÃ³n, el estado muestra la actividad actual y mantiene bloqueados el editor, la ediciÃ³n con prompt, la copia y el render para evitar abrir o modificar una composiciÃ³n incompleta.
11. Cuando la producciÃ³n termine sin MP4, el estado mostrarÃ¡ **En espera de revisiÃ³n**: usa **Abrir editor** o **Editar con prompt**.
12. Usa **Crear copia** cuando quieras adaptar una versiÃ³n sin tocar el proyecto original.
13. Haz clic en **Aprobar y renderizar** y descarga el MP4 desde la tarjeta del proyecto.
14. Cuando el estado cambie a **Listo para ver**, aparecerÃ¡ el botÃ³n de reproducciÃ³n en la portada y abrirÃ¡ el MP4 final.

Las dos opciones quedan registradas en `BRIEF.md` y `meta.json` como `conversation_style`, `speech_pace` y `voice_rate` antes de generar el audio. Las ediciones y regeneraciones conservan el estilo y el ritmo del proyecto.

### Fases, reanudaciÃ³n y cancelaciÃ³n

Cada trabajo muestra su tipo, formato, tiempo total, fase actual y cuÃ¡nto tiempo se empleÃ³ en cada etapa. La duraciÃ³n de la etapa activa sigue contando; las etapas completadas conservan el tiempo final. La generaciÃ³n, la copia, la ediciÃ³n con prompt y el renderizado tienen flujos propios. Mientras el trabajo estÃ© en cola o en ejecuciÃ³n, el botÃ³n **Cancelar** detiene los procesos de Codex, HyperFrames, el navegador y FFmpeg asociados al trabajo.

La interfaz usa la actividad mÃ¡s reciente del generador para evitar anunciar la validaciÃ³n mientras todavÃ­a se construyen las escenas. Un trabajo solo se completa cuando `index.html` contiene una composiciÃ³n armada; el archivo inicial vacÃ­o no habilita el editor.

La cancelaciÃ³n conserva los archivos generados hasta ese momento para inspeccionarlos o reanudar el trabajo. El historial de trabajos permanece en memoria durante la sesiÃ³n actual del servidor; al reiniciar la aplicaciÃ³n, se borra la lista de jobs, pero los proyectos y los archivos permanecen en `output/content2video/`.

Cuando falla o se cancela un render, los archivos vÃ¡lidos quedan como puntos de control en `.runtime/render-staging/`. Durante la misma sesiÃ³n del servidor, la acciÃ³n **Continuar desde donde quedÃ³** reutiliza esos archivos y omite la validaciÃ³n, el renderizado o el CTA que ya se hayan completado. Las fases omitidas aparecen como **reutilizada** y no reciben un nuevo tiempo.

Este es el comportamiento predeterminado: continuar aprovecha lo que ya estÃ¡ listo. Usa **Rehacer render completo** solo cuando quieras descartar el punto de control de ese intento y volver a ejecutar todas las fases. Cuando el MP4 se guarda correctamente en `output/content2video/<projeto>/renders/`, se eliminan los puntos de control temporales.

### Editar visualmente o con prompt

- El botÃ³n de reproducciÃ³n aparece en la portada solo cuando hay un MP4 listo y reproduce directamente el video final.
- **Abrir editor** abre HyperFrames Studio para revisar y editar directamente.
- **Editar con prompt** modifica el proyecto actual. Escribe lo que quieres cambiar y, de preferencia, lo que se debe conservar.
- Dentro de **Editar con prompt**, el acceso directo **Continuar desde donde quedÃ³** completa el material incompleto, conserva lo que ya estÃ¡ correcto, corrige la validaciÃ³n y prepara capturas sin renderizar.
- **Crear copia** duplica el proyecto, elimina los renders antiguos de la copia y aplica la instrucciÃ³n solo a la nueva carpeta. La copia recibe un nombre como `<projeto>-copia` o `<projeto>-copia-2`.

Ejemplo de instrucciÃ³n:

```text
Quita la escena sobre los precios, conserva la voz y los colores actuales,
cambia el CTA final y haz que el ritmo sea mÃ¡s directo.
```

Las ediciones y las copias permiten cambiar el formato y la opciÃ³n de CTA desde el mismo panel. El agente actualiza la composiciÃ³n, el briefing y los metadatos, conserva `pt-BR-FranciscaNeural` cuando la salida estÃ¡ en portuguÃ©s brasileÃ±o y ejecuta la validaciÃ³n antes de habilitar la revisiÃ³n.

### Biblioteca de prompts para editar

Copia un bloque en **Objetivo del video** al crear una direcciÃ³n o en **Editar con prompt** para un video existente. En el objetivo, orienta la nueva producciÃ³n; en la ediciÃ³n, modifica el proyecto actual.

**Cambiar solo la direcciÃ³n visual**

```text
Cambia solo la direcciÃ³n visual. Usa una estÃ©tica editorial premium, con fondo oscuro,
tipografÃ­a potente, una idea dominante por cuadro y movimiento breve. Conserva los datos,
el guion, la duraciÃ³n, la voz y el CTA. Evita el neÃ³n, el glassmorphism y el exceso de tarjetas.
```

**Mejorar la legibilidad sin rediseÃ±ar**

```text
Conserva la identidad visual actual. Mejora el contraste, la jerarquÃ­a y el espacio.
Divide los tÃ­tulos segÃºn su sentido, mantenlos dentro del Ã¡rea segura y dales tiempo real de lectura.
No cambies el guion, la narraciÃ³n, las imÃ¡genes ni la duraciÃ³n sin necesidad.
```

**Editorial cientÃ­fica**

```text
Usa una direcciÃ³n editorial cientÃ­fica: diagramas claros, datos con la fuente visible, una paleta sobria
y tipografÃ­a precisa. Explica visualmente la relaciÃ³n entre causa y efecto. Evita las imÃ¡genes
decorativas, la jerga sin explicaciÃ³n y el aspecto de una presentaciÃ³n corporativa.
```

**TecnologÃ­a sin neÃ³n**

```text
Crea una estÃ©tica de tecnologÃ­a madura, con azul profundo, blanco y un solo acento.
Usa interfaces, flujos y detalles reales del producto. No uses neÃ³n, cuadrÃ­culas futuristas,
cÃ³digos aleatorios, robots genÃ©ricos ni brillo decorativo.
```

**Los datos como protagonistas**

```text
Transforma las cifras principales en una narrativa visual. Muestra el contexto, la comparaciÃ³n
y la consecuencia; una mÃ©trica por momento. Conserva la precisiÃ³n y escribe la fuente en el cuadro.
Evita los grÃ¡ficos 3D, los ejes engaÃ±osos y los contadores sin referencia.
```

**Simplificar el movimiento**

```text
Reduce el movimiento a lo necesario para orientar la atenciÃ³n. Usa entradas breves, pausas
para leer y transiciones motivadas por el contenido. Conserva el diseÃ±o y la identidad.
Elimina la flotaciÃ³n continua, el parallax decorativo y las animaciones simultÃ¡neas.
```

**Reforzar el gancho inicial**

```text
Reescribe solo los primeros 5 segundos para abrir con la consecuencia mÃ¡s concreta
del artÃ­culo. Haz que la imagen demuestre la frase. Conserva los datos, la voz, el estilo y el resto del video.
No uses una pregunta genÃ©rica ni una promesa sensacionalista.
```

**Auditar el Ã¡rea segura**

```text
Valida todos los titulares al inicio, en el pico y al final de cada animaciÃ³n, despuÃ©s de que se carguen las fuentes.
En 9:16, mantÃ©n un ancho mÃ¡ximo del 85% y mÃ¡rgenes laterales del 7,5%.
Divide segÃºn el sentido antes de reducir la fuente. Corrige cualquier pÃ­xel fuera del Ã¡rea segura.
```

**Adaptar correctamente el formato**

```text
Adapta esta versiÃ³n a 9:16. Recompon cada escena para el nuevo encuadre; no te limites a recortar
ni a escalar el diseÃ±o horizontal. Conserva el guion, la voz, la identidad y el tiempo de lectura.
Reubica las imÃ¡genes y los datos para aprovechar la lectura vertical.
```

**Reutilizar el estilo de otro proyecto**

```text
Usa como referencia visual el proyecto <nome-do-projeto>: paleta, tipografÃ­a, densidad,
tratamiento de imagen y ritmo de movimiento. No copies el contenido ni la estructura de las escenas.
Conserva el guion y la voz de este video, y registra la referencia en el briefing.
```

### CTA automÃ¡tico

La opciÃ³n **Agregar CTA ARCKHÉ AI al final** viene marcada de forma predeterminada al crear un proyecto, editar con prompt y crear copias. La elecciÃ³n se guarda como `include_cta` en el `meta.json` del proyecto y aparece en la tarjeta como **CTA al final** o **Sin CTA**.

Al hacer clic en **Aprobar y renderizar**, el sistema renderiza la composiciÃ³n editable y, si la opciÃ³n estÃ¡ activa, adjunta un cierre de 5,5 segundos adecuado al formato elegido. El CTA no se inserta en las escenas editables: se une solo al MP4 final. AsÃ­, se puede activar o desactivar en una ediciÃ³n futura sin cambiar el contenido del video.

Los archivos reutilizados por el render estÃ¡n en:

```text
output/content2video/ARCKHÉ-club-cta/renders/ARCKHÉ-club-cta.mp4
output/content2video/ARCKHÉ-club-cta/renders/ARCKHÉ-club-cta-16x9.mp4
```

Durante el render, la interfaz muestra por separado **Renderizando video** y **Agregando CTA**. Si el CTA estÃ¡ desmarcado, se omite esta etapa.

El comando `npm run video:render -- <projeto>` tambiÃ©n respeta `include_cta`. En cambio, el comando directo `npx hyperframes render` solo produce la composiciÃ³n y no une el CTA automÃ¡ticamente.

La interfaz no requiere un inicio de sesiÃ³n propio. EstÃ¡ diseÃ±ada para usarse localmente o en una red privada; no la expongas directamente a internet sin agregar autenticaciÃ³n y HTTPS.

## Usar sin interfaz, desde la terminal

Consulta los comandos disponibles:

```bash
npm run video -- --help
```

Crea un proyecto a partir de una URL. El Ãºltimo argumento, opcional, define el nombre de la carpeta:

```bash
npm run video:create -- https://www.ARCKHÉ AI/ ARCKHÉ-club-promo
```

El comando crea `output/content2video/ARCKHÉ-club-promo/`, genera el material editable y valida la composiciÃ³n, pero no la renderiza automÃ¡ticamente. DespuÃ©s:

```bash
npm run video:list
npm run video:check -- ARCKHÉ-club-promo
npm run video:preview -- ARCKHÉ-club-promo
npm run video:render -- ARCKHÉ-club-promo
```

El MP4 final queda en:

```text
output/content2video/<nome-do-projeto>/renders/<nome-do-projeto>.mp4
```

TambiÃ©n es posible ejecutar HyperFrames directamente dentro de cualquier video:

```bash
cd output/content2video/ARCKHÉ-club-promo
npx --yes hyperframes@0.8.20 check
npx --yes hyperframes@0.8.20 preview
npx --yes hyperframes@0.8.20 render --quality high --output renders/ARCKHÉ-club-promo.mp4
```

## OAuth de la suscripciÃ³n o API

De manera predeterminada, se reutiliza la sesiÃ³n OAuth ya conectada en Codex CLI:

```dotenv
AI_PROVIDER=codex
```

AutentÃ­cate una vez en la computadora:

```bash
codex login
```

Para usar la OpenAI API, modifica solo el `.env` local:

```dotenv
# AI_PROVIDER=codex
AI_PROVIDER=openai
OPENAI_API_KEY=sk-...
# OPENAI_MODEL=
```

Nunca envÃ­es la clave a Git. `.gitignore` ya excluye `.env` y sus variantes locales.

Estas dos opciones controlan el agente que construye el proyecto. Ninguna de ellas activa la generaciÃ³n de clips de video en la `v1.06.00`.

## Valores configurables

`.env.example` reÃºne el idioma, la voz, la duraciÃ³n, la tolerancia, la calificaciÃ³n mÃ­nima, el formato, la resoluciÃ³n, los FPS, la calidad, las carpetas y las direcciones de la interfaz. Las reglas editoriales ejecutables tambiÃ©n estÃ¡n en `config/production-defaults.json` y `AGENTS.md`.

| ConfiguraciÃ³n | Predeterminado |
|---|---|
| Idioma | `pt-BR` |
| Voz | `pt-BR-FranciscaNeural` vÃ­a Edge TTS |
| DuraciÃ³n | 60 s, rango aceptado de 42 a 78 s |
| Calidad mÃ­nima | 8 |
| Formato | 9:16, 1080 Ã— 1920, 30 fps |
| Formato alternativo | 16:9, 1920 Ã— 1080, 30 fps |
| Render | MP4 en calidad alta, despuÃ©s de la aprobaciÃ³n |

## Proyectos de ejemplo

- `output/content2video/ARCKHÉ-club-promo`: video de ARCKHÉ AI;
- `output/content2video/zuckerberg-anti-dolly-parton`: artÃ­culo en inglÃ©s narrado con la misma voz brasileÃ±a;
- `output/content2video/mudancas-compostas`: MVP original de aproximadamente 1 minuto.

Para validar un ejemplo completo:

```bash
npm run video:check -- mudancas-compostas
ffprobe output/content2video/mudancas-compostas/renders/mudancas-compostas.mp4
```

## Estructura

```text
app/                         interfaz y servidor local
config/                      valores predeterminados de producciÃ³n
docs/                        plan e informe del MVP
scripts/video.mjs            comandos de terminal
start.sh                     inicia el servidor en segundo plano
stop.sh                      detiene de forma segura la instancia iniciada
output/content2video/<projeto>/  fuentes editables, medios, capturas y renders
.runtime/                    PID y registro locales, ignorados por Git
.env.example                 configuraciÃ³n de referencia segura
```

## Seguridad y publicaciÃ³n

- no versiones `.env`, tokens, cookies ni credenciales;
- revisa los derechos de uso de los medios capturados de la pÃ¡gina de origen;
- mantÃ©n la interfaz restringida a una red confiable mientras no tenga inicio de sesiÃ³n;
- comprueba los titulares en el Ã¡rea segura y escucha la narraciÃ³n antes del render final.

## Versionado

La versiÃ³n mostrada sigue el formato `vMAJOR.RECURSO.CORRECCIÃ“N`:

- `v1.01.00`: se entrega una nueva funciÃ³n; incrementa RECURSO y reinicia CORRECCIÃ“N en `00`;
- `v1.01.01`: correcciÃ³n de un error sin una nueva funciÃ³n; incrementa solo CORRECCIÃ“N;
- `v2.00.00`: cambio importante o incompatible; incrementa MAJOR y reinicia los demÃ¡s campos.

Los campos RECURSO y CORRECCIÃ“N se muestran con dos dÃ­gitos, pero son numÃ©ricamente compatibles con `package.json` (`1.1.1`, por ejemplo).

## Licencia

Uso interno y educativo de ARCKHÉ. Verifica los derechos del contenido de origen y de los medios antes de distribuir cada video.
