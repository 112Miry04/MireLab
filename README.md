# MireLab

**MireLab** es una plataforma web educativa para crear árboles de decisión visuales y convertirlos automáticamente en proyectos Scratch (`.sb3`) funcionales. Diseñada para estudiantes de 10 a 16 años, combina un editor visual con generación automática de código y un editor de código Scratch bidireccional.

## Demo

https://112Miry04.github.io/MireLogic/

## Características

- **Editor visual de árboles**: nodos arrastrables, conexiones curvas, zoom y auto-organización.
- **Cuatro tipos de nodo**: Inicio, Pregunta, Condición y Resultado.
- **Editor de código Scratch**: sintaxis propia que permite escribir el flujo y generar el árbol automáticamente (y viceversa).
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

## Cómo usar

1. Abre `index.html` en un navegador moderno (Chrome, Firefox, Edge o Safari).
2. Pulsa **+ Crear nuevo árbol**.
3. Añade nodos desde la barra lateral y conéctalos arrastrando los círculos inferiores.
4. Haz clic en un nodo para editar su texto y respuestas.
5. Prueba el árbol en la pestaña **Probar mi árbol**.
6. Exporta a `.sb3` y cárgalo en [scratch.mit.edu](https://scratch.mit.edu) → Crear → Archivo → Cargar desde tu computadora.

### Sintaxis del editor de código

INICIO
PREGUNTA: ¿Qué género de película prefieres? | Animación | Acción | Comedia
→ Animación: RESULTADO: Zootopia
→ Acción: RESULTADO: Los Vengadores
→ Comedia: RESULTADO: Mi pobre angelito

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
- Probar su lógica antes de programarla.

## Autor

Creado por **Mire** ([@112Miry04](https://github.com/112Miry04)).

## Agradecimientos

- Inspirado en la pedagogía de [Scratch](https://scratch.mit.edu) (MIT Media Lab).
- Diseño basado en la estética de videojuegos educativos modernos.
