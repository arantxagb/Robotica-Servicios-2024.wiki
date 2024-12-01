# Navegación Autónoma para un Robot Holonómico en Robótica de Servicios

En esta práctica, hemos trabajado con un robot holonómico equipado con la capacidad de levantar estanterías, enfocado en resolver un problema esencial en entornos logísticos: la navegación autónoma para recoger y transportar cargas. El objetivo principal ha sido que el robot navegue desde un punto inicial hacia una estantería específica, la recoja y la regrese al punto de partida. Para alcanzar este objetivo, dividimos el problema en pasos clave que abordan desde la representación del entorno hasta la planificación y ejecución del movimiento. A continuación, explicamos en detalle las fases de este proyecto.

---

## Del Mapa al Mundo: Relación Map–World

El primer reto que enfrentamos fue alinear las coordenadas del mapa (extraídas de un archivo PNG) con las del mundo real, las cuales están en el marco de referencia del robot. Esto es fundamental, ya que cualquier decisión de movimiento debe estar basada en coordenadas consistentes.

Afortunadamente, aprovechamos el trabajo de una práctica anterior donde desarrollamos las matrices de transformación necesarias: **rotación**, **traslación** y **escalado**. Estas matrices permiten convertir las coordenadas del mapa en medidas reales compatibles con las que el robot utiliza para calcular sus posiciones y trayectorias. Esta base fue esencial para garantizar que cualquier posición generada en el mapa fuera alcanzable físicamente por el robot en el mundo real.

---

## Planificación del Movimiento

### Open Motion Planning Library (OMPL)

Para la planificación de las trayectorias, hemos utilizado la [Open Motion Planning Library (OMPL)](https://ompl.kavrakilab.org/), una herramienta versátil que nos permitió generar caminos eficientes desde el punto de inicio hasta las estanterías. OMPL se adaptó perfectamente a nuestras necesidades, ya que maneja múltiples algoritmos de planificación y validación de estados. Nosotros decidimos utilizar el planificador RRTstar.

### Fase 1: Simplificación Inicial

En la primera fase, optamos por una simplificación del problema: **engordar el mapa**. Este enfoque implica aumentar el tamaño de los obstáculos en el mapa para que el robot pueda considerarse como un punto sin colisionar con los objetos circundantes. 

- **State Validator**: Diseñamos un validador que verifica el color del píxel en el que se encuentra el robot. Si el píxel es válido (libre de obstáculos), el robot puede continuar con su trayectoria.
- **Limitación**: Aunque este método nos permitió movernos con facilidad hasta las estanterías y posicionarnos justo debajo de ellas, resultó insuficiente para manejar situaciones más complejas, como la orientación del robot o el transporte de la estantería. Esto nos llevó rápidamente a la siguiente fase.

### Fase 2: Validación Avanzada

En la segunda fase, abandonamos la simplificación del mapa engordado y avanzamos hacia un enfoque más realista:

- **State Validator Mejorado**: El nuevo validador evalúa todos los píxeles que ocupa el robot, considerando tanto su tamaño como su orientación. Esto requirió implementar una nueva **matriz de rotación** para calcular la posición exacta de cada píxel ocupado por el robot y por la estantería.
- **Resolución de Bloqueos**: Un problema crítico fue que, al recoger la estantería, el robot quedaba bloqueado al considerar la estantería como un obstáculo. Para resolver esto, implementamos una lógica que **pinta de blanco la zona ocupada por la estantería** una vez que el robot la recoge, permitiéndole continuar su trayectoria sin restricciones.

Este enfoque nos permitió gestionar escenarios más complejos, asegurando una navegación fluida desde el punto de recogida hasta el punto de entrega.

---

## Control del Movimiento

Diseñamos un controlador sencillo pero eficiente para la ejecución del movimiento del robot. El controlador trabaja en dos etapas:

1. **Cálculo del Ángulo y la Distancia**:
   - El robot calcula la distancia lineal hacia el objetivo y el ángulo necesario para orientarse hacia este.
   - Gira sobre su eje hasta que su orientación esté alineada con el destino.

2. **Movimiento en Línea Recta**:
   - Una vez alineado, el robot avanza en línea recta hacia el objetivo. Si encuentra un obstáculo en el camino, se detiene y solicita una nueva trayectoria a la OMPL.

Este controlador proporciona un comportamiento predecible y controlado, crucial para garantizar que el robot llegue a sus objetivos de forma segura y eficiente.

---

## Máquina de Estados: Orquestando el Proceso Completo

Para integrar y coordinar todos los pasos de este proyecto, diseñamos una **máquina de estados** que encapsula de manera clara y estructurada todo el flujo de trabajo del robot. Esta arquitectura permite gestionar las distintas etapas del recorrido hacia la estantería y el retorno al punto inicial de manera eficiente y modular.

![image](https://github.com/user-attachments/assets/44032000-7aab-4dfa-a0ff-c96db8478f0f)

### Diseño de la Máquina de Estados

La máquina de estados consta de varios estados principales, cada uno representando una fase específica del proceso:

1. **Innit**: El robot comienza en su posición inicial, preparado para recibir instrucciones.
2. **Planning**: Utilizando OMPL, se calcula el camino óptimo desde el punto inicial hasta la estantería seleccionada.
3. **To the point**: El robot ejecuta el plan generado, avanzando hacia la estantería mientras verifica constantemente su posición y evitando obstáculos.
4. **Turn and lift**: Una vez alcanzada la estantería, el robot activa su mecanismo de carga para recogerla. Durante esta etapa, el mapa se actualiza para reflejar el nuevo estado (eliminando la estantería como obstáculo).
5. **Plan to home**: Se genera un nuevo plan desde la posición actual del robot hasta el punto inicial.
6. **Move to home**: El robot sigue el camino planeado, asegurándose de que la estantería permanece estable durante el trayecto.
7. **Putdown**: Al llegar al punto inicial, el robot deposita la estantería y termina el programa.

---

## Problemas encontrados

1. **Cálculo de la ruta**:
    - El planificador que utilizamos no siempre encuentra una ruta válida, y pasado un tiempo si no la ha encontrado devuelve la que estuviera probando en ese momento. Por lo tanto, ha sido necesario comprobar que la ruta que devuelve el planificador acaba en nuestro objetivo para darla por buena.

2. **Precisión a la hora de elegir el tamaño del robot**:
    - Tuve que decir que el robot era un poco más grande de lo que realmente era porque sino ajustaba mucho creando las rutas y tenía fallos como el del siguiente video:

[error_1_short.webm](https://github.com/user-attachments/assets/03887ac0-3407-46f2-b833-4a3cd5525d8b)

---

## Videos demostración

### Shelve 1
[shelve_1_short.webm](https://github.com/user-attachments/assets/42d115f2-e4d3-4376-87f2-5db816c520de)

### Shelve 3
[shelve_3_short.webm](https://github.com/user-attachments/assets/d9ce7394-6307-4b8a-9fa4-4d5174e7e5fb)

### Shelve 4
[shelve_4_short.webm](https://github.com/user-attachments/assets/5c0a13d2-01eb-4d74-9a2f-91513aba9168)

### Shelve 5
[shelve_5_short.webm](https://github.com/user-attachments/assets/11677945-e6fb-46f5-a043-c739ad3573d2)

### Shelve 6
[shelve_6.webm](https://github.com/user-attachments/assets/a2344700-c8d9-4e28-ad97-338cbd3daf34)

