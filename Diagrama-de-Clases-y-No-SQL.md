# Diagrama de Clases

En este apartado buscamos visualizar las clases las cuales comprondrán los modelos de datos de nuestra aplicación.
Como podemos apreciar, hemos mostrado también la cardinalidad entre clases, esto lo mostraremos mejor con el siguiente ejemplo:

**Cardinalidad entre Usuario-Cliente y Visita**
```
Una visita pertenece a un Usuario Cliente y este mismo tiene de 0 a n Visitas, siendo N un numero cualquiera
```

En resumidas cuentas, la cardinalidad que hemos usado se resume a un _Objeto de X Clase_ pertenece a otro _Objeto Clase Z_ y este _Objeto Clase Z_ puede tener de 0 a N _Objetos de Clase X_