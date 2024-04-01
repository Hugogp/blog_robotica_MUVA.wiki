# Preprocesamiento

Inicialmente se preparan ambas imágenes para su análisis y extracción de características relevantes. Primero, se convierten a HSV y posteriormente, se aplica un filtro bilateral a la imagen resultante. Este filtro es útil para suavizar la imagen y reducir el ruido, manteniendo al mismo tiempo los bordes importantes en la imagen. Finalmente, se utiliza el algoritmo de detección de bordes Canny para identificar los bordes en la imagen. El resultado final de la función es una imagen con los bordes detectados resaltados, lista para su análisis adicional.

# Extracción de los puntos característicos

En este paso se exploran los píxeles de la imagen izquierda procesada y se selecciona un subconjunto de puntos relevantes como puntos de interés. Para simplificar el proceso, se elige tomar solo un subconjunto de estos puntos de interés, en lugar de todos, con el objetivo de reducir la carga computacional y mejorar la eficiencia del algoritmo. Estos puntos de interés son seleccionados de manera regular a lo largo de la imagen, asegurando una distribución uniforme y cada punto de interés seleccionado se proyecta en el espacio tridimensional.


<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/2a6c6631-20c7-479c-845b-c83e6ceea55a" alt="rojo" width="700">
</p>
<p align="center">Imágenes preprocesadas</p>

# Línea epipolar

![Epipolar](https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/4f8911df-0a14-4a5c-945a-f799e5247848)

![homologo](https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/0f4d6c96-5385-4645-b923-83da25b0e593)

![Recorrido_epipolar](https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/62af78bb-6ecb-4a27-b0b7-5ad892d751b7)

![Restriccion_atentativa](https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/dc5ade8d-d6b9-4f47-b08a-a8bf6151e9bb)
