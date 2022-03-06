###  En la funcion `getArray()`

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







