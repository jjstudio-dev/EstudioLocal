<p align="center"><img src="docs/portada.jpg" alt="EstudioLocal: fotos, vídeos y voz con IA en tu propio PC"></p>

<p align="center">
  <a href="https://github.com/jjstudio-dev/EstudioLocal/releases/latest"><b>Descargar para Windows</b></a> ·
  <a href="#instalar">Instalar</a> ·
  <a href="#qué-puedes-hacer">Qué puedes hacer</a> ·
  <a href="#qué-equipo-necesitas">Qué equipo necesitas</a>
</p>

EstudioLocal es una web que se abre en tu ordenador y maneja [ComfyUI](https://github.com/comfyanonymous/ComfyUI) por ti. Cada tarea es una **receta**: eliges una, escribes lo que quieres o subes tu foto y pulsas **Generar**. No hay que montar nodos ni pagar por imagen.

> **En constante mejora.** La instalación y la web están probadas en Windows. Linux y Mac van en **BETA**: se instalan y encienden ComfyUI, pero falta probar Linux con gráfica NVIDIA y crear fotos o vídeos en Mac. Las 147 recetas de la Colección están revisadas, pero todavía no se han estrenado en una gráfica. NeuTTS Mini está en **BETA**: se instala desde el Catálogo, pero falta probarlo con su modelo real. [¿Quieres ayudar?](#ayuda-a-mejorarlo)

## Para qué está pensado

Para crear fotos, vídeos y voces con IA en tu propio PC sin tener que dominar ComfyUI antes. Está hecho para creadores, pequeños negocios y cualquiera que prefiera tener sus archivos en casa.

## Qué puedes hacer

| | |
| --- | --- |
| <img src="docs/capturas/inicio.jpg" alt="Pantalla de inicio con las opciones Voz, Foto y Vídeo"> | <img src="docs/capturas/coleccion.jpg" alt="Lista de recetas con un resumen de cuántas van bien en el equipo"> |
| **Fotos y vídeos.** Crea, edita, amplía, quita el fondo o da movimiento a una foto. Escribes en español. | **147 recetas más.** Efectos, anuncios, retratos, producto… «Mi equipo» marca cuáles van bien en tu gráfica. |
| <img src="docs/capturas/voz.jpg" alt="Crear una voz eligiendo edad, timbre, ritmo, carácter y acento"> | <img src="docs/capturas/catalogo.jpg" alt="Catálogo con los programas, voces y modelos que se instalan con un botón"> |
| **Voz.** Inventa una voz, usa la tuya o convierte un PDF, Word o EPUB en audiolibro con capítulos. | **Todo con un botón.** El Catálogo baja ComfyUI, las voces y los modelos de su página oficial y los comprueba. |

También puedes:

- **Crear un avatar:** prepara sus fotos, entrena su LoRA y hazlo hablar a partir de un audio.
- **Hacer un vídeo largo:** por tramos que se unen al final.
- **Aprovechar un documento:** saca un resumen, un pódcast, una presentación o un guion.
- **Traer tus flujos de ComfyUI:** los importas y se convierten en un botón.
- **Manejarlo desde un asistente:** incluye un servidor MCP.

## Instalar

1. Descarga `Instalar_EstudioLocal-v0.24.3.exe` desde [Releases](https://github.com/jjstudio-dev/EstudioLocal/releases/latest) y ábrelo.
2. Elige una carpeta con ruta corta y espacio libre, por ejemplo `D:\EstudioLocal`.
3. Abre EstudioLocal desde el menú Inicio y ve a **Catálogo → Para empezar → Instalar todo**. Desmarca lo que no quieras: completo ocupa unos 95 GB.

El instalador no está firmado, así que Windows puede avisar de «editor desconocido». Puedes [comprobar la descarga](#comprobar-la-descarga) antes de abrirlo.

<details>
<summary><b>Linux y Mac (BETA), o Windows sin instalador</b></summary>

Descomprime el archivo de tu sistema y ábrelo:

- **Linux (BETA):** `EstudioLocal-v0.24.3-Linux-Mac-BETA.zip`. Abre un terminal en la carpeta y escribe `sh Abrir_Estudio.sh`.
- **Mac (BETA):** `EstudioLocal-v0.24.3-Linux-Mac-BETA.zip`. Doble clic en `Abrir_Estudio.command`. La primera vez el Mac lo bloquea: ve a Ajustes del Sistema → Privacidad y seguridad y pulsa «Abrir igualmente». El entrenador de avatares y «Avatar que habla» necesitan NVIDIA y no funcionan en Mac.
- **Windows sin instalador:** `EstudioLocal-v0.24.3-Windows.zip`. Abre `Estudio.exe`.

</details>

## Qué equipo necesitas

| Sistema | Estado |
| --- | --- |
| **Windows** 10 y 11 de 64 bits | ✅ Probado |
| **Linux** de 64 bits con NVIDIA | 🛠️ En desarrollo · **BETA** |
| **Mac** con chip M y macOS 15 | 🛠️ En desarrollo · **BETA** |

| Para | Hace falta |
| --- | --- |
| Voces rápidas | Un PC con Windows 10 u 11 de 64 bits. No usa la gráfica. |
| Clonar una voz sin gráfica (NeuTTS Mini, **BETA**) | Un procesador de 2015 o más nuevo y una cuenta gratis de Hugging Face. |
| Fotos, vídeos y entrenar avatares | Una gráfica NVIDIA. Se desarrolla con una RTX 3060 de 12 GB y 32 GB de RAM. |
| FLUX 3 y LTX 2.5 | Además, una cuenta gratis de Hugging Face. EstudioLocal te guía. |

## Privacidad

Tus fotos, voces y textos se procesan y se guardan en tu ordenador, y la web solo se abre desde él. Internet se usa para descargar programas y modelos.

Para resúmenes y guiones puedes elegir una IA de fuera (Gemini, Claude, OpenAI…) con tu propia clave. Solo entonces se le envía el texto. Viene desactivado.

## Comprobar la descarga

```powershell
Get-FileHash .\Instalar_EstudioLocal-v0.24.3.exe -Algorithm SHA256
```

El resultado tiene que coincidir con el archivo `.sha256` que está junto a la descarga.

## Cómo se creó

ComfyUI es muy potente, pero aprenderlo desde cero cuesta. Y cuando buscas resultados de alta calidad, los flujos de trabajo se vuelven muy densos: decenas de nodos, modelos y ajustes que hay que entender y afinar uno a uno.

EstudioLocal nació en JJ Studio para quitar esa barrera. Cada flujo se convierte en un botón con solo las opciones que importan, y así es más fácil probar, comparar y repetir con distintos modelos hasta dar con el resultado que buscas. Después llegaron las voces, los avatares, los documentos y un catálogo que lo instala todo.

## Ayuda a mejorarlo

EstudioLocal está en constante mejora. Si lo pruebas y tienes algo que aportar, eres libre de ayudar: cuenta un fallo, una idea o una receta que te funcione en [Issues](https://github.com/jjstudio-dev/EstudioLocal/issues). Si es un fallo, di qué sistema y qué gráfica tienes. No subas fotos ni datos privados: lo que escribas allí es público.

## Créditos y licencia

© 2026 JJ Studio. Todos los derechos reservados sobre EstudioLocal.

La Colección adapta recetas de [Freefield](https://github.com/neuregex/freefield) (MIT) y [Cheapsfield](https://github.com/dougliell/Cheapsfield) (Apache 2.0), que conservan su licencia. El detalle está en `CREDITOS.md`, dentro de la descarga. Cada modelo tiene sus propias condiciones, y algunos limitan el uso comercial: míralas antes de descargarlo.
