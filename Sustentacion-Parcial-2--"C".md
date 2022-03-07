###  En la funcion `getArray()`

El problema presentado era que el usuario pudiera ingresar el tamaño y los valores de dos arrays, que serian comparados para hacer otro array de salida con los valores comunes entre ambos. el funcionamiento de este programa lo explico en el siguiente procedimiento
***

1. Pido que el usuario ingrese el valor de la variable `size`
2. Ese valor de `size` se le asigna a `parr->size` este es el tamaño del array
3. Se crea un array `arr1` de tamaño `size`
4. Se reserva el espacio de `parr` en el heap con `malloc`
5. Se recorren las posiciones del `arr1` con el `for`
6. Se ingresa por consola cada valor del `arr1`
7. A `parr->pdata` se le dan los valores `arr1`

###  En la funcion `arrayCommon()`
1. Creo una variable que define el tamaño del `arrOut` y otra que nos servira despues como boolean
2. Le doy un espacio en memoria al `arrOut`
3. Se recorren las posiciones de `arrIn1` y `arrIn2`
4. Comparamos una a una las posiciones para ver si son iguales
5. Si alguna es igual revisamos si ya esta en el `arrOut`
6. Aqui usamos la variable `repetido` si repetido es igual a 0 agregamos esa igualdad en una posicion de `arrOut` y si repetido es 1 no la agregamos
7. Por ultimo al array `arrOut` le asignamos su tamaño con la variable `position`

Tuve dificultades a la hora de entender la comunicación entre las funciones y las variables de las funciones, tambien se me dificulto el tema de los punteros pues era la primera vez que los usaba. En la parte final del codigo necesitaba usar un boleano, intente hacerlo como en otros lenguajes que conozco pero no me funciono por lo que me las apañe con una variable int que en escencia funciona igual que el boleano.
Todas estas dificultades que se me presentaron las pude resolver y aprender en el proceso.





