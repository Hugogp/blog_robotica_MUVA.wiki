# Preprocesamiento

Para poder llevar a cabo el ejercicio inicialmente llevo a cabo un sencillo preprocesamiento de la imagen capturada por el coche.

## Detección de la línea roja

Para detectar la línea, se ha implementado un proceso que consta de varios pasos. En primer lugar, se convierte el imagen a un espacio de color HSV para aumentar la robustez frente a cambios de iluminación. Luego, se filtra el color rojo de la imagen para generar una máscara binaria que resalte la línea buscada. Debido a que el rojo está en los extremos del espacio de color HSV, se necesitan dos máscaras para cubrir todo el rango de rojos. Finalmente, se busca el contorno de mayor área en la máscara resultante, identificando así el contorno que delinea con mayor precisión la línea roja deseada, como se puede ver en la imagen a continuación.

![rojo](https://github.com/Hugogp/blog_robotica_MUVA/assets/45901550/18e963b7-5fd0-439d-b5d8-5f53c2f35f88)
