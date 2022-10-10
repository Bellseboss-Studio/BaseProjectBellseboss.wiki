La funcionalidades de LoadScene son:

Colocar una imagen mediente el Animator de Unity. 
Esperar a que esta animación termine
Ejecutar un `Action` definido

Para La correcta funcionalidad de este servicio, los que la usen deben:
Al momento de cambiar de escena, en la nueva escena deberan abrir de nuevo la cortina. Ya que se asume que solo la nueva escena sabe cuando estara lista para poder usarse.

Ejemplo de uso:

Escena1: Menu
En la función addListener del boton de jugar o start
colocamos:

```
asasas
```