# Estados entorno
El entorno puede llegar a tener hasta 4 estados diferentes:
* TIERRA. Zona neutra por la que no sucede nada
* AGUA. Es un lago
* FUEGO. Terreno de lava
* AIRE. Agujero de vacío
# Elementos temporales de entorno
A su vez, por encima de estos puede haber un elemento temporal:
* AGUA. Un charco
* FUEGO. Una llama
* AIRE. Un torbellino

## Los temporales interactuan con los estados de la siguiente forma:
### Temporal de AGUA
1. Temporal de AGUA sobre Entorno de FUEGO, lo convierte en TIERRA (NEUTRO)
2. Temporal de AGUA sobre Entorno de AIRE, desaparece el temporal de agua
### Temporal de FUEGO
1. Temporal de FUEGO sobre Entorno de AIRE, lo convierte en TIERRA
2. Temporal de FUEGO sobre Entorno de AGUA, desaparece el temporal de fuego
### Temporal de AIRE
1. Temporal de AIRE sobre Entorno de AGUA, lo convierte en TIERRA
2. Temporal de AIRE sobre Entorno de FUEGO, desaparece el temporal de aire


