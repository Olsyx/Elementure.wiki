Los enemigos van a tratar siempre de ir a por el player. 
Estos tienen:
* Un cono de visión (diferente en distancia y apertura para cada uno)
* Una cantidad de vida máxima
* Una velocidad de movimiento
* Un tiempo entre ataques
* Un sensor para atacar

## SLIME (NEUTRO)
* Se dirige en linea recta hacia el player
* Su ataque es melee. Hasta que no esta cercano al player no ataca
* Su ataque es un GOLPE + ÁREA
* Si camina sobre AGUA este le envia hacia atrás ('rebote')
* Si camina sobre FUEGO, lo atraviesa pero va perdiendo vida
* Si camina sobre AIRE este le envia hacia atrás ('rebote')

## GORGONA (AGUA)
* Se dirige en linea recta hacia donde está mirando el player 1 unidad por delante
* Ataca cuando tiene el player dentro de su rango de vision a 3 unidades de ella
* Su ataque es un GOLPE + TRIPLE + RAZA.AGUA. El agua se mantiene en el sitio (lago)
* Si camina sobre AGUA no pasa nada
* Si camina sobre FUEGO (temporal o permanente) lo NEUTRALIZA
* Si camina sobre AIRE este le envia hacia atrás ('rebote')

## DRAGÓN (FUEGO)
* Se dirige en linea recta hacia el player
* Ataca al player cuando está dentro de su rango de visión
* Su araque es DISPARO + TRIPLE + RAZA.FUEGO. Su fuego es temporal
* Si camina sobre AGUA, lo atraviesa pero va perdiendo vida
* Si camina sobre FUEGO no pasa nada
* Si camina sobre AIRE no pasa nada

## DJINN (AIRE)
* Se dirige en linea recta hacia el player. Hasta llegar a _x_ distancia desde la que empieza a atacar
* Ataca al player cuando está dentro de la distancia
* Su araque es DISPARO + AIRE.
* Si camina sobre AGUA no pasa nada
* Si camina sobre FUEGO, lo atraviesa pero va perdiendo vida
* Si camina sobre AIRE no pasa nada





