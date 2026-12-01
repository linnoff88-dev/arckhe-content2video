# Content2Video ARCKHê

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Entra un enlace, sale un video editable. El proyecto lee una pêÂ¡gina, crea el guion, el storyboard, la narraciêÂ³n, los subtêÂ­tulos y el motion design en HyperFrames, deja todo disponible para revisiêÂ³n y solo entonces renderiza el MP4.

El estêÂ¡ndar actual es un video vertical en portuguêÂ©s brasileêÂ±o, de aproximadamente 1 minuto y con un 30% de tolerancia (42ê¢â¬â78 s), voz fija `pt-BR-FranciscaNeural` y calificaciêÂ³n mêÂ­nima de 8. El idioma de la pêÂ¡gina de origen no cambia la voz: una fuente en inglêÂ©s sigue recibiendo narraciêÂ³n en pt-BR, salvo que se solicite explêÂ­citamente lo contrario.

[Abrir la guêÂ­a visual](https://linnoff88-dev.github.io/arckhe-content2video/ êÂ· [Plan del proyecto](docs/plano_content2video_ARCKHê.md)

VersiêÂ³n actual: `v1.06.00`. El historial y las evoluciones planificadas estêÂ¡n en el [ROADMAP](ROADMAP.md).

## Arquitectura y proveedores de la versiêÂ³n actual

La `v1.06.00` no usa un servicio externo de generaciêÂ³n de video. El resultado actual es una composiciêÂ³n programable: el agente crea el guion y las escenas, HyperFrames organiza y anima los elementos, y FFmpeg entrega el MP4.

| Componente | Responsabilidad actual | êÂ¿Genera clips con IA? |
|---|---|---|
| Codex vêÂ­a OAuth o OpenAI API | Investiga la fuente, planifica el video y crea o edita el guion, HTML, las escenas y los metadatos | No |
| HyperFrames | Arma la lêÂ­nea de tiempo, anima, valida, abre el editor y renderiza la composiciêÂ³n | No; renderiza la composiciêÂ³n creada |
| Edge TTS | Genera la narraciêÂ³n, usando `pt-BR-FranciscaNeural` para las salidas en portuguêÂ©s brasileêÂ±o | No |
| FFmpeg/FFprobe | Procesa audio y video, verifica el archivo y adjunta el CTA al MP4 final | No |
| Medios locales | Proporcionan imêÂ¡genes, videos, fuentes, êÂ­conos y otros archivos usados por las escenas | No por sêÂ­ solos |

`AI_PROVIDER=codex` y `AI_PROVIDER=openai` eligen cêÂ³mo se ejecuta el agente de producciêÂ³n. Esta configuraciêÂ³n no elige un generador de clips y no significa que el video sea generado por los modelos de video de OpenAI.

En esta versiêÂ³n no estêÂ¡n integrados proveedores de clips generativos ni avatares, como HeyGen, Veo, Runway, Kling o Sora. Por lo tanto, la interfaz todavêÂ­a no permite elegir un proveedor de video, un modelo, la duraciêÂ³n del clip ni crêÂ©ditos de ese tipo de servicio.

El flujo actual produce principalmente motion graphics, tipografêÂ­a animada, diagramas, imêÂ¡genes y medios locales. Un proyecto puede usar un video ya disponible como medio, pero Content2Video no solicita ese clip a un proveedor generativo.

### EvoluciêÂ³n prevista

Una versiêÂ³n futura podrêÂ¡ permitir elegir por escena entre:

- composiciêÂ³n y motion graphic de HyperFrames;
- clip generado con IA;
- presentador o avatar;
- imagen animada;
- medio enviado o seleccionado por el usuario.

Esta evoluciêÂ³n deberêÂ¡ registrar en cada escena el proveedor, el modelo, la duraciêÂ³n, el estado de la solicitud, el costo estimado y los crêÂ©ditos efectivamente consumidos. La integraciêÂ³n tambiêÂ©n deberêÂ¡ mantener una opciêÂ³n de respaldo para HyperFrames o medios locales cuando un proveedor falle o no se seleccione.

## Requisitos previos

- Node.js 22 o superior;
- FFmpeg y FFprobe;
- `curl`, usado por la verificaciêÂ³n de estado de `start.sh`;
- Codex CLI autenticado con `codex login` (predeterminado), o una clave de OpenAI configurada en `.env`;
- acceso a internet para leer la URL y obtener HyperFrames en la primera ejecuciêÂ³n.

Comprueba la instalaciêÂ³n:

```bash
node --version
ffmpeg -version
codex --version
codex login status
```

## InstalaciêÂ³n

```bash
git clone https://github.com/linnoff88-dev/arckhe-content2video.git
cd content2video
cp .env.example .env
npm install
```

El `.env` real nunca se versiona. Los valores predeterminados documentados estêÂ¡n en `.env.example`. De manera predeterminada, `APP_HOST=0.0.0.0` y `PREVIEW_HOST=0.0.0.0` ponen la interfaz y el editor a disposiciêÂ³n de todas las interfaces de red de la mêÂ¡quina.

## Usar la interfaz

Inicia el servidor en segundo plano:

```bash
./start.sh
```

El script crea `.runtime/content2video.pid`, guarda la salida en `.runtime/content2video.log` y evita iniciar una segunda instancia. Para detener el servidor y los editores que abriêÂ³:

```bash
./stop.sh
```

`stop.sh` valida que el PID pertenezca a este proyecto antes de enviar `SIGTERM`, espera hasta 10 segundos a que el proceso se cierre normalmente y usa `SIGKILL` solo si el proceso no responde. Los archivos de ejecuciêÂ³n en `.runtime/` no se versionan.

En la misma mêÂ¡quina, abre `http://127.0.0.1:3080`. En otra computadora, celular o tableta de la red local, usa la IP de la mêÂ¡quina que ejecuta Content2Video, por ejemplo:

```text
http://192.168.2.99:3080
http://192.168.1.172:3080
```

Lista las direcciones disponibles con `hostname -I`. La direcciêÂ³n `0.0.0.0` es solo la direcciêÂ³n de escucha del servidor y no debe escribirse en el navegador.

### OperaciêÂ³n y diagnêÂ³stico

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

`APP_PORT` sigue tomando su valor de `.env` (predeterminado `3080`). Es posible sobrescribir los parêÂ¡metros para una ejecuciêÂ³n especêÂ­fica:

```bash
APP_PORT=4080 ./start.sh
```

Para restringir la interfaz a una direcciêÂ³n especêÂ­fica, define `APP_HOST` y `PREVIEW_HOST` antes del comando o modifica `.env`. Los scripts dan prioridad a las variables indicadas en la terminal.

> Seguridad: la interfaz no tiene inicio de sesiêÂ³n. êÅ¡sala solo en redes confiables y limita el puerto `3080` a la LAN en el firewall. No redirijas este puerto en el router ni expongas el servicio directamente a internet.

TambiêÂ©n es posible ejecutarlo en primer plano, lo que resulta êÂºtil durante el desarrollo:

```bash
npm start
```

En la interfaz:

1. Pega el enlace de la pêÂ¡gina o el artêÂ­culo.
2. Si quieres orientar el enfoque, completa **Objetivo del video**. Esta instrucciêÂ³n complementa el enlace y define el pêÂºblico, el enfoque y el mensaje sin sustituir los datos de la fuente.
3. Elige **9:16 Vertical** (`1080 êâ 1920`) o **16:9 Horizontal** (`1920 êâ 1080`).
4. En el menêÂº desplegable **Forma de hablar**, elige **Popular y sencillo**, **ConversaciêÂ³n natural** o **TêÂ©cnico y detallado**. El estilo popular predeterminado usa frases cortas y palabras comunes, y explica los têÂ©rminos difêÂ­ciles con ejemplos.
5. En el menêÂº desplegable **Ritmo del habla**, elige **Tranquilo** (`-10%`), **Natural** (`+0%`) o **RêÂ¡pido** (`+12%`).
6. Deja marcada la opciêÂ³n **Agregar CTA ARCKHê AI al final** o desmêÂ¡rcala para crear el video sin el cierre.
7. Elige el **Preset visual**. El predeterminado **AutomêÂ¡tico ê¢â¬â el plan decide** analiza la fuente, el pêÂºblico y el formato para definir una direcciêÂ³n especêÂ­fica; los demêÂ¡s presets aplican lineamientos visuales definidos. Usa **Editar preset en otra pantalla** para ajustar la paleta, la tipografêÂ­a, la composiciêÂ³n, el movimiento y los medios.
8. Haz clic en **Crear direcciêÂ³n visual**. El sistema investiga la fuente y prepara solo el briefing, el storyboard y una escena piloto.
9. En la etapa de revisiêÂ³n visual, comprueba la imagen. Usa **Aprobar visual y producir**, **Editar preset** o **Actualizar escena piloto**. La voz y las escenas completas solo se generan despuêÂ©s de la aprobaciêÂ³n.
10. Durante la producciêÂ³n, el estado muestra la actividad actual y mantiene bloqueados el editor, la ediciêÂ³n con prompt, la copia y el render para evitar abrir o modificar una composiciêÂ³n incompleta.
11. Cuando la producciêÂ³n termine sin MP4, el estado mostrarêÂ¡ **En espera de revisiêÂ³n**: usa **Abrir editor** o **Editar con prompt**.
12. Usa **Crear copia** cuando quieras adaptar una versiêÂ³n sin tocar el proyecto original.
13. Haz clic en **Aprobar y renderizar** y descarga el MP4 desde la tarjeta del proyecto.
14. Cuando el estado cambie a **Listo para ver**, aparecerêÂ¡ el botêÂ³n de reproducciêÂ³n en la portada y abrirêÂ¡ el MP4 final.

Las dos opciones quedan registradas en `BRIEF.md` y `meta.json` como `conversation_style`, `speech_pace` y `voice_rate` antes de generar el audio. Las ediciones y regeneraciones conservan el estilo y el ritmo del proyecto.

### Fases, reanudaciêÂ³n y cancelaciêÂ³n

Cada trabajo muestra su tipo, formato, tiempo total, fase actual y cuêÂ¡nto tiempo se empleêÂ³ en cada etapa. La duraciêÂ³n de la etapa activa sigue contando; las etapas completadas conservan el tiempo final. La generaciêÂ³n, la copia, la ediciêÂ³n con prompt y el renderizado tienen flujos propios. Mientras el trabajo estêÂ© en cola o en ejecuciêÂ³n, el botêÂ³n **Cancelar** detiene los procesos de Codex, HyperFrames, el navegador y FFmpeg asociados al trabajo.

La interfaz usa la actividad mêÂ¡s reciente del generador para evitar anunciar la validaciêÂ³n mientras todavêÂ­a se construyen las escenas. Un trabajo solo se completa cuando `index.html` contiene una composiciêÂ³n armada; el archivo inicial vacêÂ­o no habilita el editor.

La cancelaciêÂ³n conserva los archivos generados hasta ese momento para inspeccionarlos o reanudar el trabajo. El historial de trabajos permanece en memoria durante la sesiêÂ³n actual del servidor; al reiniciar la aplicaciêÂ³n, se borra la lista de jobs, pero los proyectos y los archivos permanecen en `output/arckhe-content2video/`.

Cuando falla o se cancela un render, los archivos vêÂ¡lidos quedan como puntos de control en `.runtime/render-staging/`. Durante la misma sesiêÂ³n del servidor, la acciêÂ³n **Continuar desde donde quedêÂ³** reutiliza esos archivos y omite la validaciêÂ³n, el renderizado o el CTA que ya se hayan completado. Las fases omitidas aparecen como **reutilizada** y no reciben un nuevo tiempo.

Este es el comportamiento predeterminado: continuar aprovecha lo que ya estêÂ¡ listo. Usa **Rehacer render completo** solo cuando quieras descartar el punto de control de ese intento y volver a ejecutar todas las fases. Cuando el MP4 se guarda correctamente en `output/arckhe-content2video/<projeto>/renders/`, se eliminan los puntos de control temporales.

### Editar visualmente o con prompt

- El botêÂ³n de reproducciêÂ³n aparece en la portada solo cuando hay un MP4 listo y reproduce directamente el video final.
- **Abrir editor** abre HyperFrames Studio para revisar y editar directamente.
- **Editar con prompt** modifica el proyecto actual. Escribe lo que quieres cambiar y, de preferencia, lo que se debe conservar.
- Dentro de **Editar con prompt**, el acceso directo **Continuar desde donde quedêÂ³** completa el material incompleto, conserva lo que ya estêÂ¡ correcto, corrige la validaciêÂ³n y prepara capturas sin renderizar.
- **Crear copia** duplica el proyecto, elimina los renders antiguos de la copia y aplica la instrucciêÂ³n solo a la nueva carpeta. La copia recibe un nombre como `<projeto>-copia` o `<projeto>-copia-2`.

Ejemplo de instrucciêÂ³n:

```text
Quita la escena sobre los precios, conserva la voz y los colores actuales,
cambia el CTA final y haz que el ritmo sea mêÂ¡s directo.
```

Las ediciones y las copias permiten cambiar el formato y la opciêÂ³n de CTA desde el mismo panel. El agente actualiza la composiciêÂ³n, el briefing y los metadatos, conserva `pt-BR-FranciscaNeural` cuando la salida estêÂ¡ en portuguêÂ©s brasileêÂ±o y ejecuta la validaciêÂ³n antes de habilitar la revisiêÂ³n.

### Biblioteca de prompts para editar

Copia un bloque en **Objetivo del video** al crear una direcciêÂ³n o en **Editar con prompt** para un video existente. En el objetivo, orienta la nueva producciêÂ³n; en la ediciêÂ³n, modifica el proyecto actual.

**Cambiar solo la direcciêÂ³n visual**

```text
Cambia solo la direcciêÂ³n visual. Usa una estêÂ©tica editorial premium, con fondo oscuro,
tipografêÂ­a potente, una idea dominante por cuadro y movimiento breve. Conserva los datos,
el guion, la duraciêÂ³n, la voz y el CTA. Evita el neêÂ³n, el glassmorphism y el exceso de tarjetas.
```

**Mejorar la legibilidad sin rediseêÂ±ar**

```text
Conserva la identidad visual actual. Mejora el contraste, la jerarquêÂ­a y el espacio.
Divide los têÂ­tulos segêÂºn su sentido, mantenlos dentro del êÂ¡rea segura y dales tiempo real de lectura.
No cambies el guion, la narraciêÂ³n, las imêÂ¡genes ni la duraciêÂ³n sin necesidad.
```

**Editorial cientêÂ­fica**

```text
Usa una direcciêÂ³n editorial cientêÂ­fica: diagramas claros, datos con la fuente visible, una paleta sobria
y tipografêÂ­a precisa. Explica visualmente la relaciêÂ³n entre causa y efecto. Evita las imêÂ¡genes
decorativas, la jerga sin explicaciêÂ³n y el aspecto de una presentaciêÂ³n corporativa.
```

**TecnologêÂ­a sin neêÂ³n**

```text
Crea una estêÂ©tica de tecnologêÂ­a madura, con azul profundo, blanco y un solo acento.
Usa interfaces, flujos y detalles reales del producto. No uses neêÂ³n, cuadrêÂ­culas futuristas,
cêÂ³digos aleatorios, robots genêÂ©ricos ni brillo decorativo.
```

**Los datos como protagonistas**

```text
Transforma las cifras principales en una narrativa visual. Muestra el contexto, la comparaciêÂ³n
y la consecuencia; una mêÂ©trica por momento. Conserva la precisiêÂ³n y escribe la fuente en el cuadro.
Evita los grêÂ¡ficos 3D, los ejes engaêÂ±osos y los contadores sin referencia.
```

**Simplificar el movimiento**

```text
Reduce el movimiento a lo necesario para orientar la atenciêÂ³n. Usa entradas breves, pausas
para leer y transiciones motivadas por el contenido. Conserva el diseêÂ±o y la identidad.
Elimina la flotaciêÂ³n continua, el parallax decorativo y las animaciones simultêÂ¡neas.
```

**Reforzar el gancho inicial**

```text
Reescribe solo los primeros 5 segundos para abrir con la consecuencia mêÂ¡s concreta
del artêÂ­culo. Haz que la imagen demuestre la frase. Conserva los datos, la voz, el estilo y el resto del video.
No uses una pregunta genêÂ©rica ni una promesa sensacionalista.
```

**Auditar el êÂ¡rea segura**

```text
Valida todos los titulares al inicio, en el pico y al final de cada animaciêÂ³n, despuêÂ©s de que se carguen las fuentes.
En 9:16, mantêÂ©n un ancho mêÂ¡ximo del 85% y mêÂ¡rgenes laterales del 7,5%.
Divide segêÂºn el sentido antes de reducir la fuente. Corrige cualquier pêÂ­xel fuera del êÂ¡rea segura.
```

**Adaptar correctamente el formato**

```text
Adapta esta versiêÂ³n a 9:16. Recompon cada escena para el nuevo encuadre; no te limites a recortar
ni a escalar el diseêÂ±o horizontal. Conserva el guion, la voz, la identidad y el tiempo de lectura.
Reubica las imêÂ¡genes y los datos para aprovechar la lectura vertical.
```

**Reutilizar el estilo de otro proyecto**

```text
Usa como referencia visual el proyecto <nome-do-projeto>: paleta, tipografêÂ­a, densidad,
tratamiento de imagen y ritmo de movimiento. No copies el contenido ni la estructura de las escenas.
Conserva el guion y la voz de este video, y registra la referencia en el briefing.
```

### CTA automêÂ¡tico

La opciêÂ³n **Agregar CTA ARCKHê AI al final** viene marcada de forma predeterminada al crear un proyecto, editar con prompt y crear copias. La elecciêÂ³n se guarda como `include_cta` en el `meta.json` del proyecto y aparece en la tarjeta como **CTA al final** o **Sin CTA**.

Al hacer clic en **Aprobar y renderizar**, el sistema renderiza la composiciêÂ³n editable y, si la opciêÂ³n estêÂ¡ activa, adjunta un cierre de 5,5 segundos adecuado al formato elegido. El CTA no se inserta en las escenas editables: se une solo al MP4 final. AsêÂ­, se puede activar o desactivar en una ediciêÂ³n futura sin cambiar el contenido del video.

Los archivos reutilizados por el render estêÂ¡n en:

```text
output/arckhe-content2video/ARCKHê-club-cta/renders/ARCKHê-club-cta.mp4
output/arckhe-content2video/ARCKHê-club-cta/renders/ARCKHê-club-cta-16x9.mp4
```

Durante el render, la interfaz muestra por separado **Renderizando video** y **Agregando CTA**. Si el CTA estêÂ¡ desmarcado, se omite esta etapa.

El comando `npm run video:render -- <projeto>` tambiêÂ©n respeta `include_cta`. En cambio, el comando directo `npx hyperframes render` solo produce la composiciêÂ³n y no une el CTA automêÂ¡ticamente.

La interfaz no requiere un inicio de sesiêÂ³n propio. EstêÂ¡ diseêÂ±ada para usarse localmente o en una red privada; no la expongas directamente a internet sin agregar autenticaciêÂ³n y HTTPS.

## Usar sin interfaz, desde la terminal

Consulta los comandos disponibles:

```bash
npm run video -- --help
```

Crea un proyecto a partir de una URL. El êÂºltimo argumento, opcional, define el nombre de la carpeta:

```bash
npm run video:create -- https://www.ARCKHê AI/ ARCKHê-club-promo
```

El comando crea `output/arckhe-content2video/ARCKHê-club-promo/`, genera el material editable y valida la composiciêÂ³n, pero no la renderiza automêÂ¡ticamente. DespuêÂ©s:

```bash
npm run video:list
npm run video:check -- ARCKHê-club-promo
npm run video:preview -- ARCKHê-club-promo
npm run video:render -- ARCKHê-club-promo
```

El MP4 final queda en:

```text
output/arckhe-content2video/<nome-do-projeto>/renders/<nome-do-projeto>.mp4
```

TambiêÂ©n es posible ejecutar HyperFrames directamente dentro de cualquier video:

```bash
cd output/arckhe-content2video/ARCKHê-club-promo
npx --yes hyperframes@0.8.20 check
npx --yes hyperframes@0.8.20 preview
npx --yes hyperframes@0.8.20 render --quality high --output renders/ARCKHê-club-promo.mp4
```

## OAuth de la suscripciêÂ³n o API

De manera predeterminada, se reutiliza la sesiêÂ³n OAuth ya conectada en Codex CLI:

```dotenv
AI_PROVIDER=codex
```

AutentêÂ­cate una vez en la computadora:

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

Nunca envêÂ­es la clave a Git. `.gitignore` ya excluye `.env` y sus variantes locales.

Estas dos opciones controlan el agente que construye el proyecto. Ninguna de ellas activa la generaciêÂ³n de clips de video en la `v1.06.00`.

## Valores configurables

`.env.example` reêÂºne el idioma, la voz, la duraciêÂ³n, la tolerancia, la calificaciêÂ³n mêÂ­nima, el formato, la resoluciêÂ³n, los FPS, la calidad, las carpetas y las direcciones de la interfaz. Las reglas editoriales ejecutables tambiêÂ©n estêÂ¡n en `config/production-defaults.json` y `AGENTS.md`.

| ConfiguraciêÂ³n | Predeterminado |
|---|---|
| Idioma | `pt-BR` |
| Voz | `pt-BR-FranciscaNeural` vêÂ­a Edge TTS |
| DuraciêÂ³n | 60 s, rango aceptado de 42 a 78 s |
| Calidad mêÂ­nima | 8 |
| Formato | 9:16, 1080 êâ 1920, 30 fps |
| Formato alternativo | 16:9, 1920 êâ 1080, 30 fps |
| Render | MP4 en calidad alta, despuêÂ©s de la aprobaciêÂ³n |

## Proyectos de ejemplo

- `output/arckhe-content2video/ARCKHê-club-promo`: video de ARCKHê AI;
- `output/arckhe-content2video/zuckerberg-anti-dolly-parton`: artêÂ­culo en inglêÂ©s narrado con la misma voz brasileêÂ±a;
- `output/arckhe-content2video/mudancas-compostas`: MVP original de aproximadamente 1 minuto.

Para validar un ejemplo completo:

```bash
npm run video:check -- mudancas-compostas
ffprobe output/arckhe-content2video/mudancas-compostas/renders/mudancas-compostas.mp4
```

## Estructura

```text
app/                         interfaz y servidor local
config/                      valores predeterminados de producciêÂ³n
docs/                        plan e informe del MVP
scripts/video.mjs            comandos de terminal
start.sh                     inicia el servidor en segundo plano
stop.sh                      detiene de forma segura la instancia iniciada
output/arckhe-content2video/<projeto>/  fuentes editables, medios, capturas y renders
.runtime/                    PID y registro locales, ignorados por Git
.env.example                 configuraciêÂ³n de referencia segura
```

## Seguridad y publicaciêÂ³n

- no versiones `.env`, tokens, cookies ni credenciales;
- revisa los derechos de uso de los medios capturados de la pêÂ¡gina de origen;
- mantêÂ©n la interfaz restringida a una red confiable mientras no tenga inicio de sesiêÂ³n;
- comprueba los titulares en el êÂ¡rea segura y escucha la narraciêÂ³n antes del render final.

## Versionado

La versiêÂ³n mostrada sigue el formato `vMAJOR.RECURSO.CORRECCIêâN`:

- `v1.01.00`: se entrega una nueva funciêÂ³n; incrementa RECURSO y reinicia CORRECCIêâN en `00`;
- `v1.01.01`: correcciêÂ³n de un error sin una nueva funciêÂ³n; incrementa solo CORRECCIêâN;
- `v2.00.00`: cambio importante o incompatible; incrementa MAJOR y reinicia los demêÂ¡s campos.

Los campos RECURSO y CORRECCIêâN se muestran con dos dêÂ­gitos, pero son numêÂ©ricamente compatibles con `package.json` (`1.1.1`, por ejemplo).

## Licencia

Uso interno y educativo de ARCKHê. Verifica los derechos del contenido de origen y de los medios antes de distribuir cada video.
