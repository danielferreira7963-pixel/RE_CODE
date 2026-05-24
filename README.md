RE_CODE es un videojuego de terror psicológico y supervivencia en primera persona desarrollado íntegramente en Unreal Engine 5. Este software ha sido creado por Daniel Ferreira como Proyecto Fin de Ciclo (PFC) para el Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Multiplataforma (DAM) durante el curso 2025-26.

El proyecto sumerge al jugador en una experiencia inmersiva de agobio constante dentro del hospital psiquiátrico abandonado Noemí Maestre Asylum, donde la exploración y la gestión de recursos limitados son la única vía para escapar con vida.

📋 Características Principales
Inmersión en Primera Persona: Perspectiva directa con controles fluidos adaptados a teclado y ratón para Windows (PC).

Mecánica de Visión Nocturna: El mapa se encuentra sumergido en una gran parte de oscuridad. Dependerás de una videocámara con filtro de visión nocturna condicionado por un ciclo de consumo de batería.

Inteligencia Artificial Orgánica: El enemigo principal patrulla los pasillos de manera autónoma utilizando un sistema avanzado de percepción visual, reaccionando dinámicamente a los descuidos del jugador.

Narrativa Ambiental: La historia del asilo se descubre de forma fragmentada mediante el estado del entorno clínico deteriorado y la lectura de notas físicas interactivas en 3D.

Puzles Clásicos y Exploración: Desbloqueo de accesos mediante cerraduras condicionales que requieren la búsqueda y validación de llaves físicas por el entorno.

Sistema de Audio Dinámico: Mezcla acústica en tiempo real que atenúa el sonido ambiental y eleva la música de tensión durante los momentos de peligro y persecución.

🛠️ Stack Tecnológico
Motor Gráfico: Unreal Engine 5 (Utilizando el sistema de iluminación global y reflejos dinámicos Lumen).

Lógica de Programación: Blueprints Visual Scripting (Programación orientada a objetos basada en nodos).

Control de Versiones: Git y GitHub, optimizado con Git LFS (Large File Storage) para la gestión de recursos pesados (.uasset y .umap).

Diseño de Interfaz: Hecho manualmente mediante Widget Blueprints nativos del motor.

Recursos Sonoros: Efectos mecánicos y pistas de audio de baja frecuencia procedentes de Pixabay (Licencia Libre).

Plataforma Destino: Windows (PC) compilado en modo Shipping ejecutable independiente (.exe).

🏗️ Arquitectura Técnica Destacada
1. Sistema de Interacción Cercana (Hitbox)
Para determinar con precisión qué objeto mira el avatar, el motor realiza un ciclo continuo de Line Trace by Channel (trazas de colisión por línea) con un alcance máximo de 2 metros desde el centro de la cámara. Si detecta un Tag interactivo válido, se activa el indicador en la UI.

2. Animación Optimizada mediante Timelines
Las interacciones con puertas metálicas y cerrojos no sobrecargan el procesador. Se utiliza un componente Timeline acoplado a un nodo Lerp para calcular matemáticamente la interpolación de rotación del marco en cada fotograma, permitiendo movimientos fluidos y aperturas reversibles.

3. Examen Visual Adaptativo (Objetos 3D)
Al examinar documentos o notas, el juego no congela la pantalla en un menú 2D plano. Utiliza un algoritmo de interpolación espacial (Lerp) para trasladar la nota suavemente desde el escenario (Punto A) hasta el campo de visión del jugador (Punto B). Al soltarla, ejecuta el proceso en reversa (Reverse) restaurando las colisiones físicas de la escena.

4. Ciclo de Vida y Mitigación de Daño
Se descartan las barras de salud tradicionales por una abstracción de 3 impactos directos ("golpes de vida"). Cada colisión con la criatura reduce el contador y otorga un breve periodo de invulnerabilidad para mitigar muertes instantáneas. Al llegar a cero, se bloquean las entradas del teclado y se invoca la pantalla de You Died.

🚀 Instalación y Despliegue
El videojuego está optimizado para ejecutarse en equipos Windows estándar sin necesidad de programas adicionales o instaladores complejos.

Descarga el archivo comprimido desde la plataforma de distribución.

Descomprime el contenido en una carpeta local.

Ejecuta el archivo de aplicación independiente RE_Code.exe.

📌 Controles de juego básicos:

W, A, S, D — Movimiento del personaje.

Ratón — Orientación de la cámara y haz de la linterna.

E — Interactuar / Recoger llave / Leer nota.

Esc — Pausar partida (libera automáticamente el foco del cursor en la interfaz).

📈 Futuras Expansiones del Software
Dada la naturaleza modular con la que se estructuraron los Blueprints, se han planificado las siguientes evoluciones para futuras versiones comerciales:

Diseño Procedimental: Sustituir el mapa estático por un algoritmo de generación aleatoria de habitaciones y pasillos al estilo Backrooms.

Refactorización del Sistema de Salud: Implementar postprocesado de daño dinámico (pérdida de saturación y viñeteado de sangre en los bordes) y mecánicas de curación física con vendajes en tiempo real.

Niebla Volumétrica: Integración de Volumetric Fog para interactuar dinámicamente con los haces de luz en la penumbra.

Selector de Dificultad: Parametrización matemática de la densidad de recursos (baterías/llaves) y el rango de detección del componente AI Perception.

🔗 Enlaces de Interés
Repositorio de GitHub: danielferreira7963-pixel/RE_Code

Plataforma de Distribución: Descargar en Itch.io

Proyecto de carácter académico y altruista desarrollado bajo los estándares del Ciclo Formativo DAM.
