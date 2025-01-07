Este ejercicio tiene como propósito calcular la pose de un robot, es decir, su posición y orientación en un espacio bidimensional. Para ello, se utiliza visión por computadora para localizar marcadores visuales como los AprilTags en el entorno del robot, y se aplican métodos matemáticos para obtener su pose relativa en función de los marcadores identificados.

### 1. Carga y configuración de marcadores

![image](https://github.com/user-attachments/assets/170b05a7-ef43-498d-bdda-12f6147e4ae6)

El sistema comienza con la definición de las posiciones y orientaciones relativas de los marcadores (AprilTags) en el espacio. Esta información se guarda en un archivo de configuración que especifica las coordenadas de cada marcador junto con su identificador. Al cargar esta configuración, el robot puede localizar los marcadores en el entorno y utilizarlos como puntos de referencia para calcular su propia pose.

### 2. Modelo de cámara

![image](https://github.com/user-attachments/assets/5584568f-8b4c-4150-84c1-68220ef3c608)

La calibración de la cámara es un paso fundamental para garantizar la precisión del sistema. A partir de las dimensiones de la imagen capturada, se define una matriz de cámara que incluye información sobre la distancia focal y el centro óptico. Además, se considera la ausencia de distorsión en este caso para simplificar los cálculos.

### 3. Transformación del marco de referencia

Para relacionar las coordenadas de los marcadores con las del robot, utilizamos matrices de transformación. Estas matrices nos permiten pasar de un marco de referencia al otro, considerando la posición y orientación de los marcadores en el mundo real. Este proceso incluye la definición de rotaciones y translaciones en el espacio tridimensional.

### 4. Detección de AprilTags

![image](https://github.com/user-attachments/assets/0b1944ab-b264-4038-88db-5c1d00a1f1e6)

La detección de los marcadores se realiza utilizando una biblioteca especializada en el procesamiento de AprilTags. Al capturar una imagen, el sistema la convierte a escala de grises y detecta las esquinas de los marcadores. Esto nos permite identificar los marcadores presentes y extraer su información clave, como el identificador y las coordenadas de sus esquinas.

### 5. Cálculo de la pose relativa

Una vez detectado un marcador, se emplea un algoritmo para estimar su pose relativa con respecto a la cámara del robot. Este algoritmo utiliza los puntos detectados en la imagen y los compara con las coordenadas reales del marcador, calculando así las matrices de rotación y translación necesarias para obtener la ubicación del marcador en el espacio tridimensional.

### 6. Integración de datos y estimación final

Cuando se detectan varios marcadores, se combinan las poses relativas calculadas para obtener una estimación única y precisa de la posición del robot. Este proceso considera factores como las distancias relativas y el peso de cada marcador en la estimación final. Además, se realizan ajustes para evitar inconsistencias en la orientación.

En caso de que no se hayan encontrado marcadores se usa la odometría del robot para estimar su posición con ruido.

### 7. Representación y control del robot

El robot visualiza los marcadores y su pose estimada en una interfaz gráfica en tiempo real, permitiendo al usuario monitorear su ubicación en el entorno. Basado en la información obtenida, el robot ajusta su movimiento, desplazándose hacia adelante o realizando giros controlados si ya no está viendo ningún marcador.

## Observaciones

Como se verá ahora en los vídeos, cuanto mas lejos ve nuestro robot el marcador, peor funciona nuestro código a la hora de determinar la pose. Esto tiene mucha lógica pues como vimos en clase, a partir de los 4 metros de distancia este sistema tiende a empeorar mucho su rendimiento.

## Videos demostrativos

[Screencast from 01-07-2025 10:56:37 AM.webm](https://github.com/user-attachments/assets/13f7350b-9eb1-4c32-afd5-56bd9cd1620b)
