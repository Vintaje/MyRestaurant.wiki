# Diagrama de Clases

En este apartado buscamos visualizar las clases las cuales comprondrán los modelos de datos de nuestra aplicación.
Como podemos apreciar, hemos mostrado también la cardinalidad entre clases, esto lo mostraremos mejor con el siguiente ejemplo:

**Cardinalidad entre Usuario-Cliente y Visita**
```
Una visita pertenece a un Usuario Cliente y este mismo tiene de 0 a n Visitas, siendo N un numero cualquiera
```

En resumidas cuentas, la cardinalidad que hemos usado se resume a un _Objeto de X Clase_ pertenece a otro _Objeto Clase Z_ y este _Objeto Clase Z_ puede tener de 0 a N _Objetos de Clase X_

Una vez explicado la Cardinalidad, mostraremos en cada Clase una serie de variables con sus respectivos tipos, siendo estos String, Listas, Int o Float en nuestro caso.

Para finalizar, este es el resultado del estudio de las Clases que utilizaremos
![](https://github.com/Vintaje/MyRestaurant/blob/develop/diagramaClases.png)

# Diagrama NoSQL

Para nuestro apartado de NoSQL hemos optado por reutilizar el Diagrama Anterior eliminando los metodos de cada Clase, ademas adjuntamos imagenes del texto resultante de agregar datos a nuestra Base de Datos NoSQL de Firebase
![](https://github.com/Vintaje/MyRestaurant/blob/develop/nosqlDiagram.png)

A continuacion mostraremos varios ejemplos de algunas relaciones:
### Relacion de Usuario-Cliente -> Visita -> Pedido -> Comanda -> Item Comanda
* Estructura de Usuario-Cliente

![](https://github.com/Vintaje/MyRestaurant/blob/develop/relacion1.PNG)

* Estructura de Visita
```
Se relaciona con el Cliente gracias a la variable **idUsuario** y a su vez con el Pedido con **idPedido**
```

![](https://github.com/Vintaje/MyRestaurant/blob/develop/relacion2.PNG)

* Estructura de Pedido

![](https://github.com/Vintaje/MyRestaurant/blob/develop/relacion3.PNG)

* Estructura de Comanda
```
Se relaciona con su pedido mediante **idPedido**
Contiene cada uno de los platos de la comanda en forma de Objeto compuesto por {**idPlato**, **observaciones**, **status**}, relacionando cada plato con el que hay en la carta del restaurante
```

![](https://github.com/Vintaje/MyRestaurant/blob/develop/relacion4.PNG)

* Estructura de cada Plato

![](https://github.com/Vintaje/MyRestaurant/blob/develop/relacion5.PNG)