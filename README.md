# keras
Number recognition using keras simple model
Ejemplo:

python3 mnist_API.py 10 512 3 256
--------------------------------------
Epochs --> 10
Batches -->  512 
Layers en un if (Dense,drop repite veces -->  3
Parametros de la Dense Layer --> 256
---------------------------------------------------
red neuronal y testeo en números escritos a mano, escaneados y cortados, luego redimensionados a 28x28 e invertidos àra la red de forma automática:
En este py que es la red neuronal que usa imageners de MNiST dataset hago el proceso de edición previo con 
--------------------------------------------
python3 editor_crop.py scan.png 0
---------------------------------------------------
scan.png tiene la imagen escaneada con la plantilla de números
0 en este caso es para que la primer imagen la numere 1.png
dividiendo la imagen scan en tantas como números haya (se lo indico en el pyen este caso son 6x6, 36 imagenes que junto a anteriores suman 58, en este caso.)
em el mismo proceso ya redimensiona a 28x28 y resescribe 1_.png por ejemplo. 
Luego mnist_API.py lee "lista.dat" y le pasa las 58 _.png para que luego del training prediga los números que tienen registrado los valoresen una lista dentro del programa (voy arreglando es recien hecho), es decir lee ya de 28x28 como los del mnist pro invierte los colores yaque aparecen (mnist) con valores altos (blanco) en el número y los míos son en negro y fondo blanco por eso invierto.
con parámetros como el ejemplo abajo está rondando 0.34 = nro de aciertos / 58
