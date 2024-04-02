# Preprocesamiento

Inicialmente se preparan ambas imágenes para su análisis y extracción de características relevantes. Primero, se convierten a _HSV_ y posteriormente, se aplica un filtro bilateral a la imagen resultante. Este filtro es útil para suavizar la imagen y reducir el ruido, manteniendo al mismo tiempo los bordes importantes en la imagen. Finalmente, se utiliza el algoritmo de detección de bordes _Canny_ para identificar los bordes en la imagen. El resultado final de la función es una imagen con los bordes detectados resaltados, lista para su análisis adicional.

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/2a6c6631-20c7-479c-845b-c83e6ceea55a" alt="rojo" width="700">
</p>
<p align="center">Imágenes preprocesadas</p>

# Extracción de los puntos característicos

En este paso se exploran los píxeles de la imagen izquierda procesada y se seleccionan todos aquellos que son bordes. Para simplificar el proceso, se elige tomar solo un subconjunto aleatorio de un tamaño concreto de estos puntos de interés en lugar de todos, con el objetivo de reducir la carga computacional y mejorar la eficiencia del algoritmo, pero a costa de precisión.


# Línea epipolar
Dado un punto 3D proyectado en la imagen izquierda y la cámara izquierda, se calcula la proyección de ambos en la imagen derecha y se calcula la recta que pasa por ambos puntos, teniendo así la línea epipolar que se usará para encontrar el punto homólogo.

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/4f8911df-0a14-4a5c-945a-f799e5247848" alt="rojo" width="700">
</p>
<p align="center">Recta epipolar del punto verde.</p>

# Punto homólogo
Para calcular el punto homólogo al original, primero se calcula la línea que une los dos puntos de referencia en la imagen derecha, y luego busca a lo largo de esta línea en la imagen derecha mediante una ventana deslizante. 

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/62af78bb-6ecb-4a27-b0b7-5ad892d751b7" alt="rojo" width="700">
</p>
<p align="center">Recorrido de la línea epipolar.</p>

También hay que tener en cuenta la restricción atentativa, por lo que solo tendrá en cuenta aquellas ventanas que tengan algún pixel borde.

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/dc5ade8d-d6b9-4f47-b08a-a8bf6151e9bb" alt="rojo" width="700">
</p>
<p align="center">Restricción atentativa en los puntos blancos.</p>

En cada posición a lo largo de la línea, compara la región de la ventana en la imagen izquierda con la región correspondiente en la imagen derecha utilizando `matchTemplate()`. El punto de correlación óptimo es aquel que maximiza la correlación entre las dos regiones. Este proceso se repite iterativamente a lo largo de la línea para encontrar el mejor punto de correlación, el cual se devuelve como resultado.

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/0f4d6c96-5385-4645-b923-83da25b0e593" alt="rojo" width="700">
</p>
<p align="center">Punto homólogo en el punto verde sobre la recta epipolar.</p>

En un inicio, el calculo de similitud se realizaba mediante _Suma de Diferencias Absolutas_(SAD), pero tras varias pruebas, se decidió dejar de usar este ya que `matchTemplate()` proporcionaba mejores resultados.

# Triangulación

Para llevar a cabo la triangulación primero se calculan los vectores del punto original y el homólogo con sus respectivos centros de cámara. Utilizando estos datos, así como la distancia entre las cámaras, se calcula la posición tridimensional del punto mediante el método de triangulación. Esto implica resolver un sistema _Ax = t_ para determinar las coordenadas tridimensionales del punto en el espacio. El resultado de este proceso es la posición tridimensional estimada del punto en la escena.

# Resultados
El resultado se puede observar en el siguiente 
[link](https://urjc-my.sharepoint.com/:f:/g/personal/h_gilp_alumnos_urjc_es/EqESxWesfxlDi4bAn_9V5zUBDtKEAgTUClD1S5w1m61gJg?e=4cU5uY).

Como se puede observar, mientras menos puntos se seleccionen para la reconstrucción, peor será la precisión de la representación, pero será más eficiente computacionalmente.