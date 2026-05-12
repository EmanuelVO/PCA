# PCA

1. Extrae la base de datos “Iris.csv” y agrégala a un DataFrame en Python.

2. Efectúa un análisis de componentes principales (PCA) para los datos de la base de Iris y comenta sobre cuál sería el grado de explicación de la varianza que tendría al utilizar los dos primeros componentes.

Los dos primeros componentes principales (PC1 y PC2) explican aproximadamente el 95.81% de la varianza total de los datos. Esto significa que casi toda la información contenida en las cuatro variables originales (sepal.length, sepal.width, petal.length, petal.width) puede representarse eficazmente en un espacio bidimensional sin perder información significativa. En la práctica, este resultado justifica la reducción de dimensionalidad a 2 componentes, lo que facilita la visualización y clasificación de las tres especies de Iris manteniendo la estructura esencial de los datos.

3. Grafica tanto el mapa de observaciones como el de factores asociados a esta base de datos.

<img width="520" height="385" alt="image" src="https://github.com/user-attachments/assets/e2836f77-fb3d-4348-97cc-013951ce091c" />

<img width="544" height="386" alt="image" src="https://github.com/user-attachments/assets/01953563-e575-4e53-bf46-ce4c7f0083a2" />

¿Qué puede concluir al compararlos? 

Setosa se agrupa claramente en la zona negativa de PC1, lo que indica que tiene valores bajos en las variables que mas influyen en este componente. Versicolor y Virginica se ubican en la zona positiva de PC1, pero con cierto solapamiento, lo que explica por qué son más difíciles de diferenciar. La separación horizontal (PC1) se debe principalmente a las dimensiones del pétalo, mientras que la vertical (PC2) esta asociada al ancho del sépalo. 
