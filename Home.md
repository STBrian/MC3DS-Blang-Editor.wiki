Welcome to MC3DS-Blang-Editor wiki!
Under construction...

# Blang Files MC3DS

Estos archivos contienen todos los textos que se usan en el juego y hay uno por cada idioma que el juego tiene.

Estos están divididos en 2 partes: La primera es un indexado donde se encuentran algo que parece ser un id por cada texto seguido de su respectiva posición dentro de la segunda parte del archivo; en la segunda parte se encuentran todos los textos en codificación utf-8, cada uno se encuentra separado por un byte 0x00.

## Parte de Indexado
Es la primera parte de las 2 en las que se divide el archivo Blang. Realmente no sé el nombre, pero puesto a que es donde se encuentra un índice de dónde está cada texto en el archivo lo llamaré así.

En los primeros 4 bytes de esta sección se define la cantidad de elementos que se van a leer en esta sección, en un archivo de la última versión encontrarás que estos 4 bytes tienen los valores de:
* 0xe1 (vale por 1)
* 0x0c (vale por 16 ^ 2)
* 0x00 (vale por 16 ^ 4)
* 0x00 (vale por 16 ^ 8)
Los últimos 2 estarán en 0 ya que no hay tantos textos en el juego.

Seguido de esto inicia el índice. Aquí deberán estar la cantidad de elementos que se definieron en los primeros 4 bytes. Cada elemento tiene una estructura donde los primeros 4 bytes posiblemente sean un identificador del texto, y los últimos 4 determinan dónde se encuentra el respectivo texto en la segunda parte del archivo. Es importante aclarar que la posición del texto no es la posición del texto dentro de todo el archivo, sino que es solamente en la segunda parte.
* Byte 1 ---
* Byte 2 (Posiblemente es un
* Byte 3 (identificador del texto
* Byte 4 ---
* Byte 5 ---
* Byte 6 (Determina la posición del texto
* Byte 7 (en la segunda parte del archivo
* Byte 8 ---

## Parte de Textos
La segunda parte del archivo, dónde se encuentran todos los textos en codificación utf-8 y separados por un byte 0x00.

Al igual que la primera parte, esta también se define su longitud, pero a diferencia de la anterior, tiene la longitud en bytes que ocupa todo el texto junto, incluyendo los separadores/terminadores.

Los 4 primeros bytes de esta parte tienen los mismos valores que los de la sección anterior, lo diferente únicamente es lo mencionado en el párrafo anterior.

Es importante entender bien el funcionamiento del archivo o el juego podría fallar a la hora de intentar usar el archivo de idioma mal modificado.