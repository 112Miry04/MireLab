# MireLab

**MireLab** es una plataforma web educativa para crear árboles de decisión visuales y convertirlos automáticamente en proyectos Scratch (`.sb3`) funcionales. Diseñada para estudiantes de 10 a 16 años, combina un editor visual de árboles con un **mini Scratch integrado** (editor de bloques con drag & drop) y generación bidireccional entre árbol y bloques.

## Demo

https://112Miry04.github.io/MireLab/

## Características principales

- **Editor visual de árboles**: nodos arrastrables, conexiones curvas, zoom y auto-organización.
- **Cuatro tipos de nodo**: Inicio, Pregunta, Condición y Resultado.
- **Mini Scratch integrado**: paleta completa de bloques con drag & drop, inputs editables y sub-stacks anidados.
- **Sincronización bidireccional**:
  - Árbol → Bloques: convierte el árbol actual en bloques.
  - Bloques → Árbol: genera el árbol de decisión desde los bloques.
- **Modo chatbot**: ejecuta el árbol como un chatbot interactivo antes de exportarlo.
- **Validaciones**: detecta nodos desconectados, ramas sin salida, ciclos y respuestas vacías.
- **Exportación**:
  - `.json` (proyecto)
  - `.png` / `.pdf` (árbol)
  - `.txt` (lógica)
  - `.sb3` (proyecto Scratch funcional)
- **Persistencia**: guardado automático en `localStorage`.
- **Importación**: carga proyectos desde `.json`.
- **Diseño tipo videojuego**: tema oscuro con acentos neón, animaciones y tipografía sci-fi.

## Paleta de bloques del Mini Scratch

El editor incluye **8 categorías** con más de 60 bloques:

| Categoría | Bloques |
|-----------|---------|
| **Eventos** | `al presionar bandera verde`, `al presionar tecla`, `al hacer clic en este objeto`, `al recibir mensaje` |
| **Control** | `esperar`, `repetir`, `por siempre`, `si... entonces`, `si... entonces/si no`, `esperar hasta`, `detener`, `crear clon` |
| **Movimiento** | `mover`, `girar`, `ir a x/y`, `apuntar en dirección`, `cambiar x/y`, `rebotar` + reporteros de posición |
| **Apariencia** | `decir`, `decir por segundos`, `pensar`, `pensar por segundos`, `mostrar`, `esconder`, `cambiar disfraz`, `fijar tamaño`, `efectos` |
| **Sonido** | `tocar sonido`, `tocar hasta que termine`, `detener sonidos`, `cambiar volumen`, `fijar volumen` |
| **Sensores** | `preguntar y esperar`, `respuesta`, `¿tecla presionada?`, `¿ratón presionado?`, `temporizador`, `¿tocando?` |
| **Operadores** | `+`, `-`, `*`, `/`, `aleatorio`, `>`, `<`, `=`, `y`, `o`, `no`, `unir`, `letra de`, `longitud`, `contiene`, `módulo`, `redondear`, `raíz`, `sen`, `cos` |
| **Variables** | `fijar variable`, `cambiar variable`, `mostrar variable`, `esconder variable` |

## Cómo usar

1. Abre `index.html` en un navegador moderno (Chrome, Firefox, Edge o Safari).
2. Pulsa **+ Crear nuevo árbol**.
3. Añade nodos desde la barra lateral y conéctalos arrastrando los círculos inferiores.
4. Haz clic en un nodo para editar su texto y respuestas.
5. Cambia a la pestaña **Bloques Scratch** para editar visualmente con drag & drop.
6. Prueba el árbol en la pestaña **Probar mi árbol**.
7. Exporta a `.sb3` y cárgalo en [scratch.mit.edu](https://scratch.mit.edu) → Crear → Archivo → Cargar desde tu computadora.

### Flujo de trabajo sugerido
1. Crea el árbol visualmente (nodos + conexiones)
2. Pulsa "Cargar desde mi árbol" → los bloques aparecen en el editor
3. Ajusta los bloques visualmente (añade "decir", "pensar", etc.)
4. Pulsa "Generar árbol desde bloques" → el árbol se actualiza
5. Prueba el resultado en modo chatbot
6. Exporta a .sb3


## Tecnologías

- **HTML5** + **CSS3** (diseño responsive, gradientes, animaciones)
- **JavaScript** (sin frameworks)
- **JSZip** — generación de archivos `.sb3`
- **jsPDF** — exportación a PDF
- **Google Fonts** — Orbitron, Rajdhani y JetBrains Mono


## Cómo funciona la exportación a Scratch

Cada pregunta se convierte en:

1. Un bloque `sensing_askandwait` con un menú numerado.
2. Un bucle `control_repeat_until` que valida la respuesta.
3. Un bloque `control_if` por cada opción que ejecuta la rama correspondiente.
4. Cada resultado termina con `control_stop` para evitar que se ejecuten ramas hermanas.

El archivo `.sb3` resultante se puede cargar directamente en Scratch y funciona sin modificaciones.

## Valor educativo

MireLab ayuda a los estudiantes a:

- Comprender la lógica de árboles de decisión.
- Practicar condicionales (`si... entonces`) y bucles (`repetir hasta`).
- Conectar el diseño visual con la programación real.
- Explorar bloques de Scratch (movimiento, apariencia, sonido, variables) sin salir de la plataforma.
- Probar su lógica antes de programarla.

## Autor

Creado por **Mire** ([@112Miry04](https://github.com/112Miry04)).

## Agradecimientos

- Inspirado en la pedagogía de [Scratch](https://scratch.mit.edu) (MIT Media Lab).
- Diseño basado en la estética de videojuegos educativos modernos.
