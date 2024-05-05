# Calibración de la cámara

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/fb2fb500-8859-4151-ade2-36798a0482bf" alt="rojo" width="500">
</p>
<p align="center">Plantilla de calibración.</p>

El primer paso es la calibración de la cámara en uso, con el fin de obtener las matrices de la cámara, de las que se harán uso posteriormente para la auto localización. Para ello se ha usado una *Checkerboard* común de 8x6, además de un conjunto de 100 imágenes en un recorrido de cúpula alrededor de la plantilla. Para llevar a cabo este paso se ha hecho uso de material previamente realizado en la asignatura de *Visión Tridimensional*.

Se detectan esquinas en un patrón de tablero de ajedrez en cada imagen y se refina su posición. Luego, se genera un conjunto de puntos tridimensionales en el espacio del tablero de ajedrez. Los datos de entrada se preparan para la calibración de la cámara, se calculan los parámetros intrínsecos y los coeficientes de distorsión, y finalmente se guardan en archivos de texto para su posterior uso.

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/8b13c2ff-6859-4769-a4a3-8d7405026804" alt="rojo" width="500">
</p>
<p align="center">Calibración completa.</p>

Tras llevar a cabo la calibración se puede observar la correcta detección de la plantilla, además de obtener un *rms* inferior a 1, indicando una calibración con un buen nivel de precisión.

# Detección de la baliza

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/bb60f2c7-3b3c-4105-9946-38373f53fe9d" alt="rojo" width="500">
</p>
<p align="center">Baliza de Aruco.</p>

Para llevar a cabo la detección de las balizas se ha usado la librería *Aruco*. La baliza se ha obtenido mediante un [generador de balizas](https://chev.me/arucogen/). Primero, se crea una instancia del detector y, posteriormente, se hace uso de la función `detectMarkers()` con una imagen de grises para obtener los puntos de la baliza. Estos puntos se usarán posteriormente par llevar a cabo la estimación de la posición de la cámara.

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/61acf147-f9d9-4a83-8b44-ee2289901a1a" alt="rojo" width="500">
</p>
<p align="center">Detección.</p>

# Auto localización de la cámara

Para abordar el problema de la localización automática de la cámara, se utilizó el método de *Perspective-N-Points*. En cada iteración del bucle principal, se procesa un nuevo *frame* del video. Se convierte dicho *frame* a escala de grises y se detectan los marcadores *ArUco* en él. Para cada marcador encontrado, se estima su posición en relación con la cámara utilizando `solvePnP()`, lo que proporciona la rotación y la traslación de la cámara. Luego, se proyectan los ejes del sistema de coordenadas basados en la posición estimada y se dibujan en un gráfico 3D. Posteriormente, se calcula el centro de la cámara y se almacena en una lista junto con los puntos anteriores, visualizando estos puntos en el gráfico 3D, con los puntos más antiguos en azul y el punto más reciente en rojo. Finalmente, se actualiza la visualización del gráfico en cada iteración para mostrar los cambios en la posición de la cámara a lo largo del video.

# Resultados

En el siguiente [link](https://urjc-my.sharepoint.com/:f:/g/personal/h_gilp_alumnos_urjc_es/EvohX8wHgaFKhHDjSk8r5SMBosMonmegmUpY-D1Y6hKBxQ?e=8Lyp9w) se puede observar los resultados obtenidos.