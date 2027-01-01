# Editum

**Editor de vídeo de escritorio portable para Windows, 100 % local y sin nube.**

Este repositorio contiene **solo los instaladores publicados** (en la sección
[Releases](https://github.com/josepin2/Editum/releases)) y la **página web oficial**
publicada con GitHub Pages. El código fuente no se distribuye.

- 🌐 **Página web:** https://josepin2.github.io/Editum/
- ⬇ **Descargar la última versión:** https://github.com/josepin2/Editum/releases/latest
- 📦 **Instalador 0.9.2:** [Editum_0.9.2_x64-setup.exe](https://github.com/josepin2/Editum/releases/latest/download/Editum_0.9.2_x64-setup.exe)

![Editum](docs/assets/editor.png)

![Plantillas de títulos](docs/assets/plantillas.png)

![Novedades al actualizar](docs/assets/whats-new.png)

## Qué es Editum

Un editor de vídeo completo para Windows 10/11 (64 bits) que funciona íntegramente en tu
equipo: tus archivos nunca salen de él. El instalador incluye todo lo necesario (motor de
procesamiento, FFmpeg y WebView2), por lo que no requiere instalar nada más ni conexión a
Internet para editar.

### Características principales

- **Previsualización de medios en la biblioteca (0.9.2)**: botón ▶ en las miniaturas de vídeo y audio y opción «Previsualizar vídeo/audio» en el menú contextual, con reproductor propio y pausa de la línea de tiempo mientras está abierto.
- **Volumen en la línea de tiempo y cabeceras de pista (0.9.2)**: cada clip con audio dibuja una línea de volumen arrastrable (Shift para ajuste fino, doble clic al 100 %), con indicador ♪ N % y deshacer en un solo paso. Las cabeceras de pista tienen botones M y S clicables en dos filas, altura mínima de 48 px y la línea de tiempo incorpora barra de desplazamiento horizontal.
- **Exportación fiable en proyectos largos y audio sin cortes (0.9.2)**: el filtergraph se pasa a FFmpeg desde un archivo (-/filter_complex o -filter_complex_script), evitando el error 206 de Windows en proyectos con muchos clips. El audio de cada clip se extrae con medio segundo de pre-roll y `atrim` (sin silencios ni desfases en las uniones de música MP3 troceada) y se coloca con `adelay` en muestras a 48 kHz. En una exportación de prueba de 353 s: 0 huecos (antes 4 huecos y 4 caídas).
- **Separar audio y cortes más estables (0.9.2)**: al separar el audio de un vídeo se coloca en la primera pista inferior con hueco libre en ese tramo, sin mover las pistas existentes. El clip entrante espera en su primer fotograma durante la precarga, el saliente se conserva hasta completar el corte y el reloj sigue al AudioContext real para no reiniciar el audio si la ventana queda tapada o minimizada. El mezclador muestra solo la tira de cada pista, sin lista duplicada de clips.
- **Curvas de fundido para audio y vídeo (0.9.1)**: cada fundido manual (entrada y salida por separado) permite elegir su curva en Propiedades, con una miniatura: **Lineal** (velocidad constante), **Suave** (curva en S) o **Exponencial** (empieza muy despacio y acelera al final). Se aplica a la opacidad y al volumen con las mismas fórmulas que FFmpeg (`tri`, `hsin` y `exp`) en la vista previa y en la exportación, y la línea de tiempo dibuja la forma real de la rampa en el clip.
- **Indicadores de saturación CLIP y avisos (0.9.1)**: todos los vúmetros de la Consola de sonido se encienden en rojo cuando el pico supera 0 dBFS, permanecen encendidos unos segundos y se reinician con un clic; el vúmetro máster mide la mezcla final. Si un clip satura durante la reproducción aparece un aviso flotante con su nombre y el pico alcanzado (p. ej. «+1,6 dBFS») y su fila queda marcada en rojo en la consola. Al exportar, la mezcla final se mide con `astats` y, si supera 0 dBFS, la ventana muestra «Exportación completada, pero la mezcla satura» con el pico alcanzado.
- **Pestañas de proyecto (0.9.0)**: trabaja con varios proyectos a la vez en la misma instancia de Editum, como pestañas de un navegador. Cada pestaña conserva su proyecto, ruta, historial de deshacer/rehacer, selección, miniaturas, proxies y posición de reproducción. Cerrar una pestaña siempre pide confirmación. Arrastra una pista a otra pestaña para moverla de proyecto o copia clips (vídeo, música, imágenes, textos y formas) entre pestañas eligiendo la pista de destino, sin borrar el original.
- **Arrastrar archivos y carpetas desde el PC (0.9.0)**: suéltalos desde el Explorador de Windows sobre la biblioteca de medios para importarlos (sin duplicados) o sobre una pista de la línea de tiempo para importarlos y colocarlos como clips en ese instante; si son varios archivos o una carpeta se colocan en secuencia, y sobre el resto de la línea de tiempo se añaden al final. Las pistas bloqueadas lo impiden con un aviso.
- **Efectos de audio con calidad (0.9.0)**: puerta de ruido (umbral, reducción, ataque y liberación), filtros paso alto y paso bajo (12 dB/octava), delay con realimentación y reverb por convolución (cola de 0,3 a 6 s, pre-retardo y mezcla), en cadena con el compresor y con el mismo resultado en la vista previa y al exportar.
- **Exportar solo un rango (0.9.0)**: en Exportar vídeo elige «Solo un rango», usa las marcas In/Out o el cabezal como inicio y fin, o pulsa «Exportar rango» junto a los controles In/Out. El MP4 contiene exactamente ese tramo con todos sus efectos, animaciones, transiciones y audio.
- **Control de zoom de la línea de tiempo (0.9.0)**: barras de zoom estirables y sincronizadas (barra de herramientas y barra inferior fina dorada) que acortan o alargan los clips en la pista en tiempo real, con zoom anclado al cabezal, hasta 2400 px/s (80 px por fotograma a 30 fps) con marcas de fotograma en la regla y hasta 0,01 px/s sin tope por la derecha; «Ver todo» encaja el proyecto completo y la vista se desplaza con el botón central del ratón o Shift+rueda.
- **Pluma de máscaras en el monitor (0.8.0)**: botón de la pluma en la barra superior del monitor y
  opción «Dibujar con la pluma en el monitor» en Efectos → Máscara. Cada clic añade un vértice (hasta
  48) con línea elástica; desde 3 vértices la zona marcada se recorta en directo y deja ver la capa de
  abajo (por ejemplo, una foto debajo de un vídeo). Se cierra con clic en el primer vértice, doble clic
  o Enter; Esc cancela y Retroceso/Supr o clic derecho quitan el último vértice. Funciona en vídeo,
  imagen, forma y texto.
- **Suavizado (pluma) en % y barra de máscara (0.8.0)**: al cerrar la forma la barra no desaparece;
  permite ajustar el calado del borde de 0 a 25 % en pasos de 0,5 % (mostrado en % y píxeles), cambiar
  entre «Recortar» y «Solo dentro», Redibujar con la pluma, Quitar u Ocultar. También en Efectos del
  clip → Máscara. Las máscaras se exportan rasterizadas con el suavizado ya aplicado, de forma rápida
  y fiel incluso con polígonos de 48 vértices y capas animadas.
- **Guardar fotograma en PNG (0.8.0)**: en el menú contextual de un clip de vídeo, «Guardar fotograma
  en PNG…» pregunta dónde guardarlo y genera el fotograma del cabezal sin pérdida a la resolución
  original del vídeo (misma calidad y nitidez, aunque el proyecto tenga otra resolución), con sus
  propiedades aplicadas (efectos, color, máscara, posición, escala, animaciones, fundidos,
  estabilización).
- **Barra del monitor arriba (0.8.0)**: zoom, Ajustar, Mover, Pluma, Guías, PROXY y pantalla completa
  están en la fila superior de la aplicación, a la altura del botón Mezclador y centrados sobre el
  panel del vídeo, para no tapar el reproductor; las barras de pluma y máscara también se muestran ahí
  mientras se dibuja o ajusta (en pantalla completa vuelven al monitor).
- **Estabilización de vídeo (0.7.5)**: corrige los temblores de la cámara con dos pasadas de FFmpeg
  (`vidstabdetect` + `vidstabtransform`). Botón nuevo en la tarjeta de herramientas junto al monitor y
  opciones «Estabilizar vídeo…» en el menú contextual de los clips de vídeo y «Estabilizar vídeo de la
  pista…» en el de la pista. Preajustes Suave, Media (recomendada) y Fuerte y ajustes finos de temblor
  (1–10), suavizado (1–60 fotogramas), zoom extra de recorte (0–20 %) y zoom óptimo automático. La copia
  estabilizada se guarda en la caché de Editum, se ve en la vista previa y se usa al exportar (se genera
  si falta); el archivo original nunca se modifica y se deshace en un solo paso.
- **Preajustes de exportación guardados (0.7.5)**: selector en la ventana «Exportar vídeo» con
  «Como el proyecto», YouTube 1080p, YouTube 4K, Vertical 4K y Vertical Full HD (Shorts / Reels /
  TikTok), Cuadrado Full HD (Instagram), Archivo de máxima calidad y HD 720p (archivo ligero). Ajustan
  resolución, fps y calidad de una vez; con «Guardar preajuste…» se guardan los ajustes actuales con un
  nombre propio (se actualizan si repites nombre), se eliminan con «Eliminar» y se recuerdan entre
  sesiones.
- **Exportación nítida en pantallas grandes (0.7.5)**: el texto y las formas ampliados con animación de
  escala (Rebote, Zoom, Giro, Pulso, fotogramas clave) se dibujan a su escala máxima y se reducen por
  fotograma, y los vídeos e imágenes con más resolución que el lienzo (4K en un proyecto Full HD, zoom
  digital, escala mayor que 1…) se encajan a la resolución real de la fuente (hasta 4K UHD) antes de
  reducirse al tamaño final. Se acabó el texto y las formas pixelados o borrosos en Full HD, 2K y 4K.
- **Textos de ayuda de la tarjeta de herramientas (0.7.5)**: al pasar el ratón por los botones junto al
  monitor, la descripción de cada uno aparece a la derecha de toda la tarjeta, por encima del resto y
  partida en varias líneas si es larga.
- **Actualización en un solo clic corregida (0.7.4)**: al pulsar «Instalar ahora», el instalador se
  abre fuera del proceso de Editum (a través del Explorador) y Editum se cierra automáticamente justo
  después, de modo que la instalación continúa sin el aviso «Editum está abierto» y sin que se cierre
  el instalador. El instalador 0.7.4 también se relanza a sí mismo fuera del proceso de la app si lo
  lanza una versión antigua (0.7.3 o anterior).
- **Buscador, filtros y orden en la biblioteca de medios (0.7.3)**: busca archivos por nombre o por
  tipo (vídeo, imagen, audio, texto, forma…), sin distinguir mayúsculas ni acentos; filtra por tipo
  (Todo, Vídeos, Imágenes, Audios, Textos y Formas) y ordena por orden de importación, nombre
  (A→Z / Z→A, con orden numérico natural), fecha de modificación del archivo o duración, con botón
  ↑/↓ para invertir. El criterio y la dirección se recuerdan entre sesiones.
- **Nueva pantalla de carga (0.7.3)**: logo grande de Editum (el mismo de «Acerca de Editum») con
  halo dorado, la palabra Editum en degradado dorado con brillo, línea divisoria dorada e indicador
  de carga.
- **Nuevo icono y diseño dorado (0.7.1)**: icono propio de Editum (marco dorado, tira de película y
  triángulo de reproducción dorado) en el ejecutable, el instalador y el desinstalador de Windows, la
  barra de tareas, los accesos directos y la ventana «Acerca de Editum». El título de la barra
  superior, los botones, la tarjeta de herramientas, el reproductor y los estados activos de
  diálogos y paneles siguen la paleta dorada del icono.
- **Proxies y calidad de previsualización (0.7.0)**: copias ligeras (1080p, 720p o 540p) de los
  vídeos 2K/4K para editar con fluidez, generadas en segundo plano, con progreso y cancelación, y
  reutilizadas entre sesiones; la exportación siempre usa los archivos originales.
- **Importar carpetas y detectar duplicados (0.7.0)**: importación recursiva de carpetas, omisión de
  duplicados por contenido (huella SHA-256) aunque tengan otro nombre e informe de importación con
  lo importado, los duplicados y los errores.
- **Actualizaciones en un solo clic desde la app (0.7.2)**: el botón «Actualizar» / «Descargar»
  baja el instalador dentro de Editum, con progreso y verificación SHA-256; al terminar, el botón
  «Instalar ahora» ejecuta directamente el instalador descargado, sin abrir el navegador, sin
  iniciar sesión en GitHub (sin líos de 2FA) y sin buscar el archivo en Descargas. El botón de
  carpeta queda como opción secundaria.
- **Barra de menús clásica**: Archivo, Edición, Ver y Programa con todas las acciones organizadas
  (con iconos y atajos actuales) y Mezclador siempre a un clic a la derecha; «Acerca de Editum»
  está en Programa.
- **Reproducción en bucle In / Out**: marca el inicio y el fin en el cabezal (botones In/Out o
  teclas I/O), activa ↻ Bucle (L) y la reproducción vuelve a In sin detenerse; marcadores IN/OUT
  arrastrables y ajustados al fotograma para ajustar efectos con precisión.
- **Vista previa a pantalla completa y zoom/encuadre del monitor**: F11 o botón de pantalla
  completa (Esc sale), zoom del 25 % al 400 % con Ajustar, herramienta Mover, botón central del
  ratón y Ctrl + rueda, manteniendo siempre la proporción del proyecto.
- **Guías y zonas seguras**: regla de tercios, rejilla 4×4, zonas seguras de acción (90 %) y
  título (80 %), ejes centrales, y guías inteligentes de alineación al arrastrar capas en el
  monitor (bordes y centros del lienzo y de otras capas; Alt las desactiva).
- **Atajos de teclado personalizables y chuleta integrada**: Programa → Atajos de teclado… (o F1)
  permite consultar todos los atajos y cambiarlos, añadir alternativos, quitar, restablecer y
  resolver conflictos; se guardan por equipo.
- **Modo enfoque y paneles ocultables**: oculta Biblioteca, Inspector, tarjeta de herramientas y
  línea de tiempo desde Ver, o activa Modo enfoque (F10; Esc sale) para dejar monitor y línea de
  tiempo con el máximo espacio.
- **Línea de tiempo multipista universal**: vídeo, imagen, audio y texto en cualquier pista;
  mover, recortar, dividir, imán, auto huecos, selección múltiple, copiar/cortar/pegar e
  historial visual de deshacer/rehacer.
- **Proyectos horizontales, verticales o cuadrados**: 16:9, 9:16 y 1:1 en HD, Full HD, 2K y
  4K, con 24–60 fps. Ventana inicial para configurar nombre, orientación, calidad y fps.
- **Efectos de color completos**: brillo, contraste, saturación, temperatura, tinte,
  luces/sombras, nitidez, viñeta, desenfoque, B/N, sepia, invertir y desenfoque.
- **Modos de fusión de capas**: Normal, Multiplicar, Trama, Superponer, Oscurecer, Aclarar,
  Sobreexponer color, Subexponer color, Luz fuerte, Luz suave, Diferencia y Exclusión, con
  vista previa en tiempo real y exportación equivalente.
- **Fotogramas clave ampliados**: además de posición, escala y opacidad, anima Volumen,
  Paneo, Rotación (formas), Brillo, Contraste, Saturación y Desenfoque con auto-key desde
  Propiedades, la Consola de sonido y Efectos.
- **Inspector lateral acoplado y redimensionable**: Propiedades, Efectos y Transiciones se
  integran en un panel a la derecha del monitor con pestañas propias, sin tapar la biblioteca,
  el monitor ni la línea de tiempo; su ancho y alto se ajustan arrastrando los bordes.
- **Sombra, resplandor (glow) y borde** para imágenes, vídeos y formas, con color, grosor,
  radio, opacidad y desplazamiento.
- **Mis preajustes**: guarda cualquier combinación de efectos y reutilízala en otros clips
  o proyectos.
- **Texto, formas y emojis**: rótulos multilínea con estilos, rectángulos, círculos,
  estrellas, flechas, degradados y más de 300 emojis como capas gráficas.
- **Plantillas de títulos**: 12 estilos de rótulo con un clic (título grande, rótulo inferior
  para entrevistas, cita, crédito, máquina de escribir, letras una a una, pulso, giro…). Se
  insertan en la pista «Texto» en la posición del cabezal o se aplican a un texto seleccionado
  conservando su contenido y duración.
- **Animaciones de texto**: entrada y salida «Máquina de escribir» (las letras aparecen una
  tras otra sin moverse de su sitio), «Letras una a una» (fundido y leve ascenso por letra) y
  «Giro»; además, pulso/zoom continuo y rotación continua con intensidad, periodo y velocidad
  configurables.
- **Seguimiento de texto a una capa**: un rótulo sigue el movimiento de otra capa (vídeo,
  imagen, forma u otro texto), incluidos sus fotogramas clave, zona visible y entrada/salida,
  con un desfase X/Y ajustable arrastrando el texto en el monitor.
- **Entrada/salida, transiciones y animaciones**: fundidos, deslizamientos, zoom, rebote,
  fotogramas clave, zoom digital, rampas de velocidad, congelar e invertir. Los fotogramas
  clave de Brillo, Contraste, Saturación y Desenfoque se editan directamente en Efectos.
- **Máscaras, 3D y pantalla dividida**: máscaras con formas y pluma, deformación 3D libre,
  zona visible/pantalla dividida y formato anamórfico 2.39:1 por pista.
- **Audio y mezclador**: volumen y paneo por clip y pista, mute/solo, vúmetros con
  indicadores CLIP, curvas de fundido (lineal, suave y exponencial), modo mono/estéreo
  y compresor por clip.
- **Voz en off y Voz IA**: grabación con micrófono en WAV sin pérdida y generación de
  locuciones en español con voces de Microsoft Edge.
- **Exportación MP4 H.264 + AAC** con aceleración por hardware (NVIDIA NVENC, Intel Quick
  Sync, AMD AMF), reintento automático en CPU y aviso si la mezcla satura (pico en dBFS).
- **Actualizaciones integradas sin navegador**: la aplicación comprueba si hay una versión nueva
  publicada en este repositorio, descarga el instalador dentro de la propia app (con progreso,
  porcentaje, tamaño y verificación SHA-256) y, al terminar, «Instalar ahora» lo ejecuta
  directamente: el instalador se abre fuera del proceso de Editum y la app se cierra sola para
  instalar (0.7.4). Por seguridad, el instalador solo se ejecuta si está en la carpeta Descargas (o
  en %APPDATA%\Editum\updates) y su huella SHA-256 coincide con la descargada. Disponible desde el
  aviso flotante, el menú Programa y Ajustes.
- **Novedades e historial de versiones**: al abrir por primera vez una versión nueva se
  muestra una ventana con las funciones y mejoras incluidas desde la versión anterior (o
  de todas las versiones intermedias si se saltó alguna). El historial completo queda
  disponible en Ajustes → Programa · Novedades, también sin conexión.

## Requisitos

- Windows 10 u 11 de 64 bits.
- No requiere Python, FFmpeg, Node ni conexión a Internet: todo va incluido en el instalador.

## Créditos

**Creado por José M.C — [Josepin2 (GitHub)](https://github.com/josepin2)**

Derechos del autor del software. 2027.

Contacto: [josetubicenter@gmail.com](mailto:josetubicenter@gmail.com)
