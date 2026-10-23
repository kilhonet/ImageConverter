# ImageConverter

**Convertidor de imágenes gratuito para Windows: arrastre sus imágenes y conviértalas en JPG · PNG · GIF · WEBP · TIFF con un solo clic.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · Español · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> Este documento es una traducción. Si hay alguna diferencia, la [versión en coreano](README.ko.md) es la que prevalece.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(64--bit)-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/imageconverter?lang=es)

![Pantalla de ImageConverter](images/imageconverter-en.png)

## Descripción general

Una foto HEIC del iPhone que no se abre en el PC, un montón de fotos que reducir para el blog, un PDF que necesita como una imagen por página: ImageConverter se encarga.

Arrastre archivos o carpetas a la ventana y pulse el botón **Convertir a**. Eso es todo. El JPG se guarda más pequeño con MozJPEG y, si fija un tamaño, la imagen se ajusta a él conservando sus proporciones. También puede convertir directamente desde el Explorador de archivos con el botón derecho.

Los resultados se guardan siempre como **archivos nuevos**. ImageConverter nunca sobrescribe los originales ni ningún archivo existente.

## Funciones principales

- **Muchas a la vez** — Añada varios archivos o carpetas enteras (subcarpetas incluidas) y conviértalos de una vez.
- **5 formatos de salida** — JPG · PNG · GIF · WEBP · TIFF.
- **Amplia compatibilidad de entrada** — JPG, PNG, GIF, BMP, WEBP, TIFF, HEIC, AVIF, PSD, PDF, SVG, TGA, ICO y más.
- **JPG más pequeños** — MozJPEG guarda la misma calidad en menos bytes.
- **Cambio de tamaño proporcional** — Fije solo el ancho o el alto; el otro sigue la proporción.
- **PDF → imágenes** — Guarda cada página de un PDF de varias páginas como una imagen propia.
- **Reconoce archivos sin extensión** — El formato se lee del contenido del archivo, no de su nombre.
- **Originales protegidos** — Si el nombre ya existe, se guarda como `photo (1).jpg`.
- **Menú contextual del Explorador** — En Windows 10 y 11, incluido el menú predeterminado de Windows 11.
- **Arrastrar para convertir** — Mientras arrastra archivos en el Explorador, pulse `Alt`: aparece un menú de formatos alrededor del cursor y, al soltarlos sobre él, se convierten al instante.
- **22 idiomas** — Sigue el idioma de Windows, o elija uno usted mismo en Ajustes.
- **Tema oscuro** — Elija Sistema · Claro · Oscuro.

## Descarga / Instalación

| Tipo | Enlace |
|---|---|
| Instalador | [Descargar](https://down.kilho.net/imageconverter?lang=es) |
| Portable (ZIP) | [Descargar](https://down.kilho.net/imageconverter?lang=es&nosetup) |

Con el instalador, ImageConverter se abre en cuanto termina la instalación y se añaden la entrada del menú Inicio y el menú contextual del Explorador; además, al iniciar Windows se coloca un icono en el área de notificación para que arrastrar para convertir esté listo. Para la versión portable, descomprima el ZIP y ejecute `ImageConverter.exe`; mantenga la carpeta `vendor` junto al ejecutable. **El menú contextual del Explorador y arrastrar para convertir vienen con el instalador.**

## Uso

### Primeros pasos

1. Inicie ImageConverter. Aparece una lista de archivos vacía.
2. Arrastre a la lista las imágenes o carpetas que quiere convertir. Solo se añaden los archivos cuyo formato se reconoce; la columna **Tipo** muestra el formato de origen y **Estado** muestra `Listo`.
3. En la casilla de tamaño, abajo a la izquierda, elija **Original**, **Ancho** o **Alto**. Con Ancho o Alto aparece al lado una casilla de tamaño (px).
4. Compruebe el formato de salida. El botón de abajo a la derecha lo indica, por ejemplo **Convertir a JPG**. Para cambiarlo, haga **clic derecho** en el botón y elija JPG · PNG · GIF · WEBP · TIFF.
5. Pulse el botón. Aparece una barra de progreso y el estado de cada archivo pasa de `Convirtiendo` a `Correcto`.
6. Por defecto, los archivos convertidos se guardan en la **misma carpeta que el original**, con el mismo nombre y la nueva extensión.

### Distribución de la pantalla

**Ventana principal**

| Elemento | Qué hace |
|---|---|
| Lista de archivos | **Nombre de archivo** · **Tipo** (formato de origen detectado) · **Estado** (`Listo` / `Convirtiendo` / `Correcto` / `Error`) |
| Clic derecho en la lista | **Quitar** · **Quitar todo** |
| Elección de tamaño | **Original** · **Ancho** · **Alto** |
| Casilla de tamaño | Escriba un número o elija un tamaño habitual con el botón `▾` (solo visible con Ancho o Alto) |
| Botón **Convertir a JPG** | Púlselo para empezar. Clic derecho para elegir el formato de salida |
| Botón de engranaje | A la derecha de la barra de título (a la izquierda de Minimizar). Abre la ventana **Ajustes** |

**Ajustes → General**

| Elemento | Qué hace |
|---|---|
| **Ruta de salida** | **Carpeta del archivo original** o una carpeta elegida (por defecto `Escritorio\ImageConverter`). Elija **Seleccionar carpeta…** para cambiarla |
| **Formato** | JPG · PNG · GIF · WEBP · TIFF (el mismo ajuste que el menú del clic derecho del botón). Con JPG · WEBP aparece al lado una casilla de calidad (40 a 100, 75 por defecto); la calidad se recuerda para cada formato |
| **Tema** | **Sistema** · **Claro** · **Oscuro** |
| **Idioma** | **Sistema** (idioma de Windows) o uno de los 22 idiomas |
| **Mantener y arrastrar** | Empezar a arrastrar con esta tecla pulsada abre el menú de arrastrar para convertir — **Desactivado** (por defecto) · Ctrl · Shift · Alt |
| **Pulsar al arrastrar** | Pulsar esta tecla durante el arrastre abre el menú de arrastrar para convertir — Alt por defecto |

Los cambios se guardan al momento; pulse `Esc` para cerrar la ventana. **Acerca de** muestra la versión, el autor, el sitio web y la licencia.

### Qué hacer cuando…

**Convertir fotos del iPhone (HEIC) a JPG**
Arrastre los archivos HEIC, o la carpeta que los contiene, a la lista, deje el formato en **JPG** y pulse. Las fotos se guardan **derechas** según la rotación registrada por el teléfono, así que no hace falta girar a mano las que salieron de lado.

**Ajustar el tamaño de fotos para un blog o una tienda en línea**
Elija **Ancho** en la casilla de tamaño y seleccione el ancho que quiera, por ejemplo `1280`. El alto sigue la proporción, así que nada se deforma. Para un valor que no esté en la lista, escriba el número (1 a 30000). Las fotos más estrechas que ese ancho también se llevan a él.

**Dar a todas las imágenes la misma altura, como miniaturas**
Elija **Alto**: todos los resultados tienen la misma altura y cada ancho sigue su propia proporción. Útil para alinear en una fila fotos horizontales y verticales mezcladas.

**Reducir archivos para enviarlos por correo o mensajería**
Con **JPG**, MozJPEG guarda la misma calidad en un archivo más pequeño. Para reducir más, baje la casilla de calidad junto a **Ajustes → Formato** a unos 60 y reduzca también el tamaño con **Ancho**. Guardar en **WEBP** suele dar un archivo más pequeño que JPG.

**Conservar un fondo transparente**
Los PNG, SVG y otras imágenes con transparencia la conservan al guardarse en **PNG** o **WEBP**. JPG no admite transparencia, así que elija PNG o WEBP para logotipos e iconos.

**Exportar un logotipo SVG como PNG al tamaño necesario**
Añada el SVG, fije **Ancho** en algo como `512` y convierta a **PNG**. En lugar de ampliar una imagen pequeña, **la dibuja de nuevo a ese tamaño**, así que queda nítida aunque sea grande.

**Convertir un PDF en una imagen por página**
Añada un PDF y convierta: cada página se guarda en un archivo numerado — `document-001.jpg`, `document-002.jpg` … Con **Original**, las páginas salen al tamaño de pantalla; con **Ancho**, se dibujan nítidas a ese ancho. El fondo es blanco. El estado muestra `Correcto` cuando todas las páginas se han guardado.

**Pasar un GIF animado a WEBP**
Cuando el formato de salida es **GIF** o **WEBP**, se conservan todos los fotogramas de la animación. Convertir un GIF animado a WEBP mantiene el movimiento y reduce el tamaño. Al guardar en JPG · PNG · TIFF se guarda el primer fotograma.

**Guardar en WEBP sin perder calidad**
Ponga **Ajustes → Formato** en **WEBP** y suba la casilla de calidad de al lado a **100**: se guarda sin pérdida. Sirve para conservar una copia idéntica píxel a píxel y más pequeña que un PNG.

**Convertir todas las imágenes de una carpeta**
Arrastre una carpeta entera: se recorren todas sus subcarpetas y solo se añaden las imágenes. Los demás archivos, como documentos o vídeos, quedan fuera automáticamente, y el mismo archivo nunca se añade dos veces.

**Archivos sin extensión o con una equivocada**
ImageConverter lee el formato del **contenido del archivo**, no de su nombre. Los archivos sin extensión, o un `.jpg` que en realidad es un PNG, se reconocen correctamente, y el resultado recibe la extensión adecuada.

**Reunir los resultados en una sola carpeta**
En **Ajustes → Ruta de salida**, elija la opción de carpeta y todos los resultados irán allí. Por defecto es `Escritorio\ImageConverter`, y se crea al convertir si todavía no existe. Elija **Seleccionar carpeta…** para usar otra carpeta. Para dejar los resultados junto a los originales, elija **Carpeta del archivo original**.

**Ya existe un archivo con el mismo nombre**
No se sobrescribe nada. Si existe `photo.jpg`, el resultado se guarda como `photo (1).jpg`, `photo (2).jpg`, etc. Aunque reduzca un JPG a JPG, el original queda intacto.

**Convertir directamente desde el Explorador de archivos**
Seleccione una o varias imágenes en el Explorador, clic derecho → **Conversión de imagen** → **Convertir a WebP**, **Convertir a PNG** o **Convertir a JPG**. Se abre una ventana con esos archivos; elija un tamaño y pulse el botón.
- Los resultados se guardan en la **misma carpeta que los originales**, y la ventana se cierra sola al terminar.
- Haga clic derecho en otros archivos y vuelva a convertir: cada uno abre su propia ventana, así que pueden ir a la vez.
- El menú aparece al seleccionar archivos JPG · PNG · GIF · BMP · WEBP · TIFF · HEIC · AVIF · PSD · PDF · SVG · TGA.

**Convertir arrastrando, sin abrir la ventana**
Mientras arrastra imágenes o carpetas en el Explorador, pulse `Alt` una vez: aparece alrededor del cursor un menú redondo con cinco casillas — JPG · PNG · GIF · WEBP · TIFF. Suelte el botón del ratón sobre la que quiera y la conversión empieza al instante.
- Los resultados se guardan en la **misma carpeta que los originales**, con el tamaño y la calidad guardados en ImageConverter.
- El menú se reduce a un anillo de progreso mientras trabaja y deja una ✓ al terminar.
- Soltar en el centro del menú no hace nada. Durante una conversión, haga clic en el anillo o pulse `Esc` para detenerla.
- Las teclas se cambian en **Ajustes**. **Pulsar al arrastrar** (Alt por defecto) es la tecla que se pulsa a mitad del arrastre; **Mantener y arrastrar** (**Desactivado** por defecto) es la que se mantiene pulsada antes de empezar a arrastrar. Cada una puede ser Ctrl · Shift · Alt, o **Desactivado**.

**Abrirlo rápido desde el área de notificación**
La versión instalada coloca un icono de ImageConverter en el área de notificación al iniciar Windows. Haga clic en él para abrir ImageConverter o, si ya está abierto, traer su ventana al frente. Haga clic derecho en el icono y elija **Salir** para cerrarlo; arrastrar para convertir queda en pausa hasta que vuelva.

**Usar una pantalla oscura**
Elija **Oscuro** en **Ajustes → Tema**. Con **Sistema**, sigue el modo claro · oscuro de Windows.

**Ver la pantalla en otro idioma**
Elija un idioma en **Ajustes → Idioma** y la pantalla cambia a él al momento. Con **Sistema**, sigue el idioma de Windows.

**Obtener las mismas fotos en varios formatos**
La lista se mantiene después de convertir. Haga clic derecho en el botón, cambie el formato y pulse de nuevo para obtener los mismos archivos en otro formato.

**Ordenar la lista**
Seleccione las filas que quiere quitar (`Ctrl` · `Shift` para varias), haga clic derecho en la lista y elija **Quitar**. Para vaciarla, elija **Quitar todo**. Las filas solo se quitan de la lista; los archivos reales no se borran.

**Detener una conversión a medias**
Cierre la ventana y se le preguntará **¿Detener la conversión y salir?** Pulse **Sí**: termina el archivo en curso y luego se cierra. Los resultados ya guardados se quedan donde están.

## Configuración

Los cambios hechos en **Ajustes** y la elección de tamaño en la ventana principal se recuerdan automáticamente para la próxima vez.

| Elemento | Valor por defecto |
|---|---|
| Formato | JPG |
| Tamaño | Original (Ancho 640 / Alto 540) |
| Calidad | 75 (JPG · WEBP por separado) |
| Ruta de salida | Carpeta del archivo original (carpeta elegida por defecto: `Escritorio\ImageConverter`) |
| Tema | Sistema |
| Idioma | Sistema — idioma de Windows (inglés si no es compatible) |
| Mantener y arrastrar | Desactivado |
| Pulsar al arrastrar | Alt |

## Requisitos

- Windows 10 · Windows 11 (64 bits)
- Todo lo necesario para convertir está incluido; no hay nada más que instalar. No requiere permisos de administrador para ejecutar el programa.
- La conexión a Internet solo se usa para los avisos de nueva versión. Todas las conversiones se hacen en su PC.

## Actualizaciones

ImageConverter **no** se actualiza solo. Al iniciarse (y, en la versión instalada, también al iniciar Windows) comprueba si hay una versión nueva y muestra un aviso; al pulsar **Sí** se abre la página de descarga y el programa se cierra. Las nuevas versiones se publican manualmente tras una verificación interna y se anuncian en la [página de ImageConverter](https://kilho.net/imageconverter). Consulte el [aviso sobre la política de actualizaciones](https://en.kilho.net/archives/notice/2940).

## Licencia

ImageConverter es **freeware**. Puede usarlo gratis y sin restricciones en cualquier lugar — empresa, casa, organismos públicos, escuela — y redistribuirlo libremente.

## Enlaces

- Sitio web: <https://kilho.net/imageconverter>
- Foro: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
