# Preprocesamiento

Para poder llevar a cabo el ejercicio inicialmente llevo a cabo un sencillo preprocesamiento de la imagen capturada por el coche. Primero se lleva a cabo la detección de la línea roja y posteriormente el centroide que se usara para calcular el error.

## Detección de la línea roja

Para detectar la línea, se ha implementado un proceso que consta de varios pasos. En primer lugar, se convierte el imagen a un espacio de color HSV para aumentar la robustez frente a cambios de iluminación. Luego, se filtra el color rojo de la imagen para generar una máscara binaria que resalte la línea buscada. Debido a que el rojo está en los extremos del espacio de color HSV, se necesitan dos máscaras para cubrir todo el rango de rojos. Finalmente, se busca el contorno de mayor área en la máscara resultante, identificando así el contorno que delinea con mayor precisión la línea roja deseada, como se puede ver en la imagen a continuación.

<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/18e963b7-5fd0-439d-b5d8-5f53c2f35f88" alt="rojo" width="700">
</p>
<p align="center">Detección de la línea roja</p>

## Detección del centroide

Para obtener el centroide, se extrae el centro de masas de la línea detectada. Sin embargo, surgen problemas al usar el centroide sin más, ya que se encuentra muy cerca del coche, teniendo poco tiempo de reacción al detectar cambios por lo que se desea que este a una distancia suficientemente alejada del coche. Para ello, se establece a blanco parte de la mitad inferior de la imagen, descartando información y obteniendo un centroide más alejado del coche.
El resultado se puede ver en la siguiente imagen.
<p align="center">
  <img src="https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/dc00ecb9-831f-4c67-8752-80da9712896c" alt="Centroide_desplazado" width="700">
</p>
<p align="center">Detección del centroide ya desplazado</p>

## Calculo del error

Una vez obtenido el calculo del centroide, se toma el centro del primer frame como referencia para el punto ideal en el que se debería encontrar en centroide de la linea roja en los frames detectados.

# 1º Versión