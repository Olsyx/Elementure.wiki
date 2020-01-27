# VERBOS
Los Verbos que hay son:
## De movimiento
* **ANDAR** :El player sigue la dirección a la que está mirando o dirigiendo con el movimiento a una velocidad determinada
* **SALTAR** :El player realiza un movimiento de x distancia, donde ignora el espacio entre su posición inicial y la final
* **RODAR** :El player realiza un movimiento de x distancia, donde el espacio entre posición inicial y final tiene repercusión por el verbo.
* TELEPORTAR (maybe not)
## De actuación
* **GOLPEAR** :El player realiza un ataque que llega a _x_ distancia de donde está mirando y hace _y_ de daño
* **DISPARAR** :El player lanza un proyectil con la dirección que está mirando que hace _y_ de daño con el impacto
* **PROTEGER** :El player dota de una armadura de 1 golpe al objeto con el que esté en contacto
* **ARROJAR** :El player lanza el ente con el que esté en contacto su cara en esa misma dirección. El ente avanza hasta llegar a un bloqueo
* **INVERTIR** :El player cambia la dirección de mirada del enemigo que tenga en contacto con su cara
# MODIFICADORES
Los modificadores que hay son:
* **NEUTRO** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **AGUA** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **FUEGO** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **AIRE** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **DOBLE** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **TRIPLE** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **ÁREA** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **-ME** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **-OS** : _se explican su interaccion con cada verbo en el siguiente apartado_
* **-NOS** : _se explican su interaccion con cada verbo en el siguiente apartado_
# Sinergias VERBO + MODIFICADOR
_Los verbos de movimiento **NUNCA** podrán mezclarse con los modificadores **ÁREA**, **-ME,-OS,-NOS**_
### ANDAR:
* ANDAR + NEUTRO: No modifica nada
* ANDAR + AGUA: Permite que ande sobre el agua
* ANDAR + FUEGO: Permite andar sobre el fuego
* ANDAR + AIRE: Permite andar sobre el aire (agujero)
* ANDAR + DOBLE: Avanza al doble de velocidad
* ANDAR + TRIPLE: Avanza al triple de velocidad
### SALTAR:
* SALTAR + NEUTRO: No modifica nada
* SALTAR + AGUA: Permite el salto acabe sobre el agua
* SALTAR + FUEGO: Permite el salto acabe sobre el fuego
* SALTAR + AIRE: Permite el salto acabe sobre el aire (agujero)
* SALTAR + DOBLE: Salta el doble de distancia
* SALTAR + TRIPLE: Salta el triple de distancia
### RODAR:
* RODAR + NEUTRO: No modifica nada
* RODAR + AGUA: La distancia por la que se rueda crea agua temporal
* RODAR + FUEGO: La distancia por la que se rueda crea fuego temporal
* RODAR + AIRE: La distancia por la que se rueda crea aire temporal
* RODAR + DOBLE: Rueda el doble de distancia
* RODAR + TRIPLE: Rueda el triple de distancia
### GOLPEAR:
* GOLPEAR + NEUTRO: No modifica nada
* GOLPEAR + AGUA: El golpe deja agua temporal donde se haya realizado
* GOLPEAR + FUEGO: El golpe realiza el doble de daño
* GOLPEAR + AIRE: El golpe empuja al elemento
* GOLPEAR + DOBLE: El golpe llega al doble de distancia
* GOLPEAR + TRIPLE: El golpe llega el triple de distancia
* GOLPEAR + ÁREA: El golpe se realiza alrededor del usuario
* GOLPEAR + -ME: El golpe te afecta a ti mismo
* GOLPEAR + -OS: El golpe afecta a todos los enemigos
* GOLPEAR + -NOS: El golpe afecta a todos los enemigos y a uno mismo
### DISPARAR:
* DISPARAR + NEUTRO: No modifica nada
* DISPARAR + AGUA: El disparo deja agua temporal por donde pasa
* DISPARAR + FUEGO: El disparo realiza el doble de daño
* DISPARAR + AIRE: El disparo empuja el elemento tras el impacto
* DISPARAR + DOBLE: Se realizan dos disparos a 90o entre ellos
* DISPARAR + TRIPLE: Se realizan tres disparos, de frente y los dos del doble
* DISPARAR + ÁREA: Se realizan cuatro disparos, uno en cada dirección cardinal
* DISPARAR + -ME: El disparo afecta a uno mismo
* DISPARAR + -OS: El disparo sale en dirección de los enemigos
* DISPARAR + -NOS: El disparo sale en dirección de los enemigos y de ti mismo
### PROTEGER:
* PROTEGER + NEUTRO: No modifica nada
* PROTEGER + AGUA: Embuye el elemento en agua. Dura _x_ tiempo. Protege de ataques de agua y permite avanzar por este
* PROTEGER + FUEGO: Embuye el elemento en fuego. Dura _x_ tiempo. Protege de ataques de fuego y permite avanzar por este
* PROTEGER + AIRE: Embuye el elemento en aire. Dura _x_ tiempo. Protege de ataques de aire y permite avanzar por este
* PROTEGER + DOBLE: Imbuye a dos elementos a 90o entre ellos del player
* PROTEGER + TRIPLE: Se embuyen tres elementos, de frente y los dos del doble
* PROTEGER + ÁREA: Se embuyen a los elementos adyacentes al player
* PROTEGER + -ME: Se embuye a uno mismo
* PROTEGER + -OS: Se embuyen a todos los enemigos
* PROTEGER + -NOS: Se embuye a uno mismo y a todos los enemigos
### ARROJAR:
* ARROJAR + NEUTRO: No modifica nada
* ARROJAR + AGUA: Arroja al elemento dejando agua temporal por donde pasa
* ARROJAR + FUEGO: Arroja al elemento y le quita vida
* ARROJAR + AIRE: Arroja al elemento a más distancia
* ARROJAR + DOBLE: Arroja a dos elementos a 90o entre ellos del player
* ARROJAR + TRIPLE: Arroja tres elementos, de frente y los dos del doble
* ARROJAR + ÁREA: Arroja a los elementos adyacentes al player
* ARROJAR + -ME: Se arroja a si mismo (hacia atras = realizar rodar hacia atrás)
* ARROJAR + -OS: Arroja a todos los enemigos (en la dirección respectiva al player)
* ARROJAR + -NOS: Se arroja a si mismo y a los enemigos
### INVERTIR:
* INVERTIR + NEUTRO: No modifica nada
* INVERTIR + AGUA: Invierte el terreno de agua a tierra, o de tierra a agua
* INVERTIR + FUEGO: Invierte el terreno de fuego a tierra, o de tierra a fuego
* INVERTIR + AIRE: Invierte el terreno de aire a tierra, o de tierra a aire
* INVERTIR + DOBLE: Invierte a dos elementos a 90o entre ellos del player
* INVERTIR + TRIPLE: Invierte tres elementos, de frente y los dos del doble
* INVERTIR + ÁREA: Invierte a los elementos adyacentes al player
* INVERTIR + -ME: Se Invierte a si mismo (cambia su raza neutro a aire y viceversa, fuego a agua y viceversa)
* INVERTIR + -OS: Invierte la raza de los enemigos
* INVERTIR + -NOS: Se invierte a si mismo y a los enemigos
# RAZAS
La raza del player añade una modificación a todos sus verbos.
1. Si el modificador que tiene ese verbo es el neutro, actuaría como: Verbo + Raza
2. Si el modificador que tiene ese verbo es de tipo elemento (Agua, Fuego, Aire), se modifica de la siguiente manera:
* RAZA.AGUA + AGUA: nada
* RAZA.FUEGO + AGUA: se neutralizan los modificadores de ese verbo, se hacen NEUTRO
* RAZA.AIRE + AGUA: se añade el efecto 

* RAZA.AGUA + FUEGO: se añade el efecto
* RAZA.FUEGO + FUEGO: nada
* RAZA.AIRE + FUEGO: se neutralizan los modificadores de ese verbo, se hacen NEUTRO

* RAZA.AGUA + AIRE: se neutralizan los modificadores de ese verbo, se hacen NEUTRO
* RAZA.FUEGO + AIRE: se añade el efecto 
* RAZA.AIRE + AIRE: nada








