**Resumen: ** El player será el elemento que controlará el jugador, el cual tiene un movimiento modificable, dos posibles acciones, un inventario y una raza. Tendrá un objetivo y morirá al perder toda su vida.

El player tiene los siguientes stats:
* Vida
* Velocidad de movimiento
* Cooldown entre acciones (un cooldown por acción)

**MOVIMIENTO**
* El movimiento del player será por 8 direcciones. Únicamente tendrán representación las 4 cardinales. WASD
* Este movimiento por defecto será el verbo andar y no tendrá ningún modificable.
* Mientras el jugador este accionando el input de movimiento, el player realizará el movimiento que tiene asociado hasta encontrarse con un obstáculo.

**ACCIONES**
* Habrá dos acciones extra que el jugador podrá realizar.
* Cada una tendrá su propio verbo y su modificador.
* Al inicio por defecto el player tiene los verbos de golpe en cada acción, y ningún modificador.
* Cada acción tiene un botón asociado. O / K
* Al presionar el botón realizará esa acción.
* Al presionarlo empieza el cooldown.
* Si presiona el botón pero todavía no se terminó el cooldown, no hará nada. Cuando haya acabado, podrá volver a realizar esa acción.

**INVENTARIO**
* El inventario define qué movimiento y qué acciones realiza.
* Cada movimiento y acción, tendrá asociado un verbo y un modificador.
* En el espacio para movimiento, sólo podrá haber verbos del tipo movimiento.
* En el espacio de verbo para las dos acciones, podrá haber verbos de movimiento, o de actuación.

**RAZA**
* El player sólo podrá tener y pertenecer a una raza. Por defecto será neutra.
* La Raza tendrá repercusión en el movimiento y en las acciones que realice. Esto se define en la página de Verbos, Modificadores y Razas.

**OBJETIVO y DIARIO**
* Cada vez que se inicie una partida, el player tendrá un objetivo para acabar la partida de forma exitosa.
* A lo largo de la partida, se irán guardando una seríe de momentos, que al finalizar apareceran como diario de la partida realizada por el jugador. Esto será definido en profundidad en el apartado de Diario
