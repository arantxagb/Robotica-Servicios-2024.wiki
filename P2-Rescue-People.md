# Implementación de un Dron para la Detección de Caras y Localización

## Localización

El primer paso era conocer con precisión dónde se encontraba la base, cuál era la última ubicación conocida de las personas a rescatar y cómo navegar entre estos puntos. Las ubicaciones iniciales se proporcionaron en formato GPS:

![image](https://github.com/user-attachments/assets/217e0344-80aa-461a-873a-ac03bb2c87a3)

Para facilitar el cálculo de distancias, optamos por convertir las coordenadas GPS a UTM (Universal Transverse Mercator), ya que este sistema usa metros como unidad, lo que simplifica enormemente los cálculos de desplazamiento del dron. Para ello, utilizamos un convertidor de unidades geográficas:

![image](https://github.com/user-attachments/assets/1d6284b5-e076-4e49-a1f9-8c559a7cbdb3)

Con las coordenadas UTM tanto del punto de inicio como del lugar donde se vieron por última vez a las personas, pudimos calcular la distancia que el dron debía recorrer. Al considerar el punto de partida del dron como la coordenada (0, 0), simplemente restamos las coordenadas de destino y origen para obtener cuántos metros debía desplazarse el dron en cada dirección.

![image](https://github.com/user-attachments/assets/81935f87-1fc0-4cb0-8c10-c6a8c24ff42a)

## Máquina de Estados

Para gestionar las acciones del dron de manera ordenada y predecible, implementé una máquina de estados que controla cada fase de su operación. Los estados son los siguientes:

- `rescuer.STATE = "TAKING_OFF"`: El dron está despegando.
- `rescuer.STATE = "GOING_TO_PEOPLE"`: El dron se dirige a la última ubicación conocida de las personas.
- `rescuer.STATE = "CREATING_PATH"`: Se genera la trayectoria que el dron seguirá para buscar a las personas.
- `rescuer.STATE = "SEARCHING"`: El dron está buscando caras dentro de la zona designada.
- `rescuer.STATE = "COMING_BACK"`: El dron vuelve a la base.
- `rescuer.STATE = "LANDING"`: El dron comienza el proceso de aterrizaje.
- `rescuer.STATE = "LANDED"`: El dron ha aterrizado y no realiza más acciones.

Inicialmente, tuve un problema porque combiné los estados de `SEARCHING` y `CREATING_PATH`, lo que hacía que el dron generara una nueva ruta en cada movimiento y solo se desplazara en línea recta. Separar estos dos estados resolvió este inconveniente. El estado final, `LANDED`, no realiza ninguna acción, pero es necesario para finalizar el bucle de operaciones del dron de manera adecuada.

## Ida al objetivo

Aquí solo tenemos que pedirle al dron que despegue a la altura que hemos decidido que es segura y mandarle la dirección de los metros que hemos calculado que debemos movernos hasta las personas. Lo podemos ver en el siguiente video:

[video1_p2_cortado.webm](https://github.com/user-attachments/assets/38786bc9-95e3-4041-88a1-a20ae4b31440)

## Creación del Path

Para crear la trayectoria que sigue el dron durante la búsqueda, implementé un patrón de espirales cuadradas. Este enfoque permite cubrir el área de manera sistemática, asegurando que el dron pase por cada sector de la zona de búsqueda. Dado que lo importante es detectar a todas las personas, preferí hacer espirales pequeñas, lo que aumenta la probabilidad de que el dron pase por una misma persona más de una vez en caso de que no la detecte en el primer intento.

## Detección de Caras

Para la detección de caras, utilizamos Haar Cascades, una técnica de detección de objetos que evalúa rápidamente diferentes regiones de la imagen mediante el uso de rectángulos que resaltan características clave, como bordes y cambios de textura. Sin embargo, enfrentamos un problema inicial: las caras solo se detectaban correctamente si estaban en una posición muy específica. Para mejorar los resultados, primero convertimos la imagen a escala de grises, lo que facilita el procesamiento, y luego rotamos la imagen 10 veces en incrementos de 36 grados. Esto nos permitió detectar caras en diferentes ángulos de manera efectiva.

Aún así, para evitar detectar la misma cara dos veces, implementé dos mecanismos de seguridad. Primero, cada vez que se detecta una cara, el dron verifica que no haya otra cara ya guardada dentro de un radio específico, lo que asegura que las detecciones estén suficientemente separadas entre sí. Además, añadí un temporizador que obliga al sistema a esperar 2 segundos antes de permitir que el dron guarde una nueva detección, en caso de que una cara ya registrada vuelva a aparecer.

En el siguiente video podemos ver como detecta las caras. Se puede ver como a veces falla, pero a la segunda pasada siempre las detecta:

[video_caras.webm](https://github.com/user-attachments/assets/19c0e5d3-6de7-4a0e-8a19-520bb00f2225)

## Movimiento del Dron

Una vez que se ha creado el path de búsqueda, el dron sigue los puntos del recorrido ya definido. Durante todo este proceso, se monitorean constantemente la cámara y el nivel de batería. De esta forma, si se detecta una cara o el nivel de batería es bajo, el dron puede reaccionar de inmediato, ya sea para registrar la detección o para regresar a la base de manera segura.

Aquí podemos ver bien las espirales cuadradas que hace el dron:

[video3_p2_bueno.webm](https://github.com/user-attachments/assets/208793db-791d-413c-9561-977b040d1fc9)

## Impresión de Direcciones

Para imprimir las direcciones de las personas detectadas, creé una fórmula sencilla:

![image](https://github.com/user-attachments/assets/69aaa23c-a6ed-46a2-bed1-8fac9cad3ef2)

Esta fórmula convierte las direcciones a coordenadas UTM, lo que luego nos permite utilizar la librería de UTM para obtener las coordenadas de latitud y longitud exactas de las personas detectadas:

![image](https://github.com/user-attachments/assets/30d5b1fd-1386-46b2-99e3-2aa882f26ab4)

## Aterrizaje

Aquí podemos ver un video del aterrizaje tras acabársele la batería al dron:

[aterrizaje.webm](https://github.com/user-attachments/assets/6498accf-6868-4ee5-83d0-78f9a5a6cd3e)

# Direcciones finales de las personas

![Screenshot from 2024-10-24 17-27-42](https://github.com/user-attachments/assets/289f1e35-13de-4254-8d84-e8ad62a23192)

¡Muchas gracias por leer hasta aquí! ;D


