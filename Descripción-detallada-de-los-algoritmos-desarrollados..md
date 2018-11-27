Descripción detallada de los algoritmos desarrollados.

## Parity
El algoritmo consiste en generar una paridad de algunos strings, con esto se busca que al necesitar reconstruir una parte del archivo, gracias a la paridad esta parte pueda ser reconstruida.

### Funcionamiento.
Se toman tres strings y se genera un cuarto que es la paridad. Luego, cada uno se guarda en un disco por aparte y gracias a la operación de XOR, se obtiene la información necesaria. Revisar clase RAID5.