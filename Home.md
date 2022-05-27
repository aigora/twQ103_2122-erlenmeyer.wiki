Welcome to the twQ103_2122-erlenmeyer wiki!

## BREVE DESCRIPCIÓN.

Nuestro proyecto consiste en un total de 5 minijuegos que nuestro protagonista 'Mike' deberá ir superando para alzarse con el erlenmeyer dorado y derrotar al Dr.Zalben. Cada minijuego consta de una cierta puntuación que se irá acumulando a medida que avance el programa.

#### A continuación se explicará más detalladamente el programa.


En primer lugar hemos creado una estructura que tiene incorporados una serie de parámetros que se usarán a lo largo del juego.

- **La estructura usuario** : será usada para almacenar el nombre del jugador y la puntuación que consigue en cada minijuego.


### **FUNCIONES EMPLEADAS**:


`int minijuego1 (int puntuacion)`

`int minijuego2 (int puntuacion)`

`int SopaLetras (int puntuacion)`

`int codigosecreto (int puntuacion)`

`int minijuego3 (int puntuacion)`



Podemos ver lo anteriormente comentado en la siguiente imagen:

![image](https://user-images.githubusercontent.com/80399652/170768689-079b5e5d-27f9-4459-8e9b-f967876da218.png)



### FUNCIÓN PRINCIPAL

La función `(int main)` contiene una serie de características importantes:

1. **Menú principal**.  Al que se accederá de manera instantánea y se mostrarán una serie de opciones.
2. Dos **ficheros**:
- `entrada.txt` en el que se almacenarán y modificarán los datos del usuario
- `salida.txt` fichero de lectura para mostrar las reglas de los minijuegos
3. Un **vector de estructuras** denominado jugador de dimensión 100

##### MENÚ PRINCIPAL


![image](https://user-images.githubusercontent.com/80399652/170548083-ea964424-189c-47d1-b202-7f5eb04d30fe.png)


Si elegimos la primera opción *reglas*. Se abrirá el fichero de `entrada.txt` mostrando las normas que se han de seguir para realizar el programa.

Si elegimos la opción *jugar* . Se irán mostrando los minijuegos de uno en uno, no pasando al siguiente hasta que el jugador lo haya completado o se haya rendido. El programa consta de cuatro minijuegos.


### MINIJUEGO 1:

El programa ofrece una serie de elementos y se debe encontrar aquél que se forme a partir de las letras de dichos componentes. Solución: **potasio**
En caso de acertar el usuario recibirá 5 puntos . 

Mediante un bucle `while` se ha implementado la opción pista para ayudar al usuario, no pudiendo pasar de minijuego hasta que no haya acertado la palabra


![image](https://user-images.githubusercontent.com/80399652/170548918-0d894122-0fac-4fc8-85a8-7cb286f318ac.png)



### MINIJUEGO 2:
El segundo minijuego comienza con una pregunta.


El segundo minijuego consiste en un acertijo para el usuario. Dependiendo de la opción que haya elegido previamente (escaleras o ascensor)se le mostrará el acertijo de manera invertida o no.

Solución: **3**

![image](https://user-images.githubusercontent.com/80399652/170549316-8fd97609-9a07-4515-afb8-7432deb06228.png)


Mediante el uso de un `for` invertimos la cadena

![image](https://user-images.githubusercontent.com/80399652/170549573-ac686c65-af2a-47ef-b954-cc636d7636ea.png)


### MINIJUEGO 3:

El tercer minijuego es una sopa de letras, donde el usuario debe encontrar las 5 palabras escondidas. Cada palabra encontrada equivale a **5 puntos**.
En caso de no encontrarlas tendrá la opción de pasar al siguiente minijuego. 
Palabras a encontrar:

1. **erlenmeyer**
2. **dorado**
3. **quiere**
4. **destruir**
5. **mundo**

![image](https://user-images.githubusercontent.com/80399652/170550399-cfdb6edf-588c-4ae5-bd0d-5eb0c97dbd44.png)

Mediante el uso de la función `strcmp` se va comparando carácter a carácter la palabra tecleada con la solución.
En caso de que ambas sean iguales, el usuario obtendrá una puntuación de **5 puntos**.
Este método se ejecutará un total de cinco veces, una por cada palabra haciendo uso del `else if`.
Por cada palabra no acertada se restará un punto.
Tecleando (paso), re romperá dicho bucle y se mostrarán las soluciones. Solamente se almacenarán los puntos de las palabras que se hayan encontrado


### MINIJUEGO 4:

Se mostrará una cadena de texto (mensaje secreto) con varios caracteres sobrantes.l En dicha cadena de caractereshay 5 letras que se repiten de manera notable, el usuario deberá averiguarlos y así descifrar el código.


![image](https://user-images.githubusercontent.com/80399652/170772021-cd056e0a-f1d8-4c60-8e79-a4c51e04743d.png)

Ejemplo del uso de `strcmp`

![image](https://user-images.githubusercontent.com/80399652/170772195-07831a91-bdaf-4b6a-bf3c-ac947a740644.png)


### MINIJUEGO 5:

El último minijuego es un piedra papel o tijera contra el Dr.Zalben al mejor de 3. En este minijuego se ha hecho uso del comando `rand` para que la máquina elija aleatoriamente entre las tres opciones. 
Mediante el uso de un `switch case` se barajan todas posibilidades de empate, derrota o victoria.


![image](https://user-images.githubusercontent.com/80399652/170774622-d5370be2-811e-474b-982c-ad2764b78b38.png)

Uso del `switch case`

![image](https://user-images.githubusercontent.com/80399652/170775405-8d4aae9a-407f-4d93-96b5-8c0ca06ee307.png)



En caso de haber perdido en el último minijuego, se hará un sumatorio total de la puntuación obtenida a lo largo de los juegos y se mostrará por pantalla.
En caso contrario, se mostrará al ususario con un último acertijo, que en caso de adivinarlo se le abrirá  una caja fuerte con el merecido **erlenmeyer dorado** y su puntuación total. 
Habrá completado la yincana.

En caso de no introducir el código final, se realizará un bucle hasta ser introducido.

![image](https://user-images.githubusercontent.com/80399652/170780143-44cff4d7-e177-467d-905e-51b4d6e856a8.png)

Código:**3857**

![image](https://user-images.githubusercontent.com/80399652/170780472-5b1f0ceb-a708-4eb2-b088-c98c863be80f.png)



¡¡ENHORABUENA!!




