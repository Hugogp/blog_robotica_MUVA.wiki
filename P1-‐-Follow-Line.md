# Preprocesamiento

Para poder llevar a cabo el ejercicio inicialmente llevo a cabo un sencillo preprocesamiento de la imagen capturada por el coche. Primero, se lleva a cabo la detección de la línea roja y posteriormente el centroide que se usara para calcular el error.

## Detección de la línea roja

Para detectar la línea, se ha implementado un proceso que consta de varios pasos. En primer lugar, se convierte la imagen a HSV para aumentar la robustez frente a cambios de iluminación. Posteriormente, se filtra el color rojo de la imagen para generar una máscara binaria que resalte la línea buscada. Debido a que el rojo está en los extremos del espacio de color HSV, se necesitan dos máscaras para cubrir todo el rango de rojos. Finalmente, se busca el contorno de mayor área en la máscara resultante, identificando así el contorno que delinea con mayor precisión la línea roja deseada, como se puede ver en la imagen a continuación.

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/18e963b7-5fd0-439d-b5d8-5f53c2f35f88" alt="rojo" width="700">
</p>
<p align="center">Detección de la línea roja</p>

## Detección del centroide

Para obtener el centroide, se extrae el centro de masas de la línea detectada. Sin embargo, surgieron problemas al usar el centroide sin ningún añadido, ya que, se encuentraba muy cerca del coche, teniendo poco tiempo de reacción al detectar cambios por lo que se deseaba que éste se encontrase a una distancia suficientemente alejada del coche. Para ello, se establece a blanco parte de la mitad inferior de la imagen, descartando información y obteniendo un centroide más alejado del coche.

El resultado se puede ver en la siguiente imagen.
<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/dc00ecb9-831f-4c67-8752-80da9712896c" alt="Centroide_desplazado" width="700">
</p>
<p align="center">Detección del centroide ya desplazado</p>

## Calculo del error

Una vez obtenido el cálculo del centroide, se toma el centro del primer frame como referencia para el punto ideal en el que se debería encontrar en el centroide de la línea roja en los frames detectados. Tras esto, simplemente se toma la diferencia del centroide detectado en el frame con el punto ideal, obteniendo el error.

# Prototipo

Inicialmente, se llevo a cabo la implementación de una solución reactiva, ajustando los valores de ambas velocidades según unos márgenes de error planteados. Sin embargo, esta implementación se dejo de lado debido a que, aunque conseguía recorrer parte del circuito, no lo hacía de una manera óptima y robusta en comparación con otras posibles implementaciones.

# 1º Versión

En esta primera versión se lleva a cabo la implementación de un PD para la regulación de la velocidad angular, manteniendo una velocidad lineal constante durante todo el recorrido. Tras múltiples ajustes a las variables Kp y Kd se consiguió completar el circuito sin problemas, aunque a una velocidad baja de 2. Este primer acercamiento a la solución es prometedor pero no óptimo. 

Se identificó un error donde la salida del PD mostraba un comportamiento contrario al esperado. Específicamente, al detectar un error hacia la izquierda, el sistema giraba hacia la izquierda. Este problema probablemente se debía a la manera en que se calculaba el error. Por suerte, se pudo solucionar de manera sencilla invirtiendo el signo del resultado del PD.

# 2º Versión

Para la segunda versión se llevo a cabo la implementación de un PD adicional, esta vez para regular la velocidad lineal. Para este segundo PD no basta solo con usar la formula básica ya que lo que se busca es una velocidad lineal inversamente proporcional al error que se obtiene. También hay que tener en cuenta que no nos interesa una velocidad lineal negativa, por lo que no importa el signo del resultado del PD. 

Todo esto se consigue con la función $v = \max\left(\frac{1}{|PD| + \epsilon}, 1\right)$ , contemplando adicionalmente una velocidad mínima de 1 y la suma de un $\epsilon$ para estabilizar el cálculo y evitar el 0.

Una vez ajustados las Kp y Kd de ambos PD's, el coche ha conseguido completar el circuito en un tiempo de simulación de 1 minuto y 35 segundos a una velocidad máxima de 10 m/s.

# Nuevos ajustes

Tras varias pruebas se decidió alejar un poco más el centroide del coche, lo que llevó a un recorrido con una oscilación menor sin mucho cambio en el tiempo por vuelta.

Debido a que el coche no tiene una cámara cíclope sino que está ligeramente desplazada a la izquierda, se le añadió un margen al centroide origen, consiguiendo así que el coche se centre completamente sobre la línea roja tanto al principio como durante el recorrido.

# Resultados
A continuación se presenta los videos para los circuitos Simple, Montmelo, Montreal y Nürburgring. Se pueden visualizar en mi [OneDrive](https://urjc-my.sharepoint.com/:f:/g/personal/h_gilp_alumnos_urjc_es/Eqs8wtjp0I1At9DNK8I0Yl8BK4G57p4z_DfxV2ra0oPnJw?e=7CmxdN).


