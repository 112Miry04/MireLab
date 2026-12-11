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
