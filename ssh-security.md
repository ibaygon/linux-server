# Seguridad SSH

## Autenticación por clave pública y privada

La clave privada se guarda en el cliente y nunca sale de él. La clave pública se copia al servidor en el archivo `~/.ssh/authorized_keys`. Cuando el cliente intenta conectarse, el servidor genera un reto cifrado con la clave pública. Solo el cliente que tenga la clave privada correspondiente puede descifrarlo y autenticarse.

## Claves vs contraseñas

Una contraseña puede adivinarse por fuerza bruta probando combinaciones. Una clave SSH de 256 bits tiene más combinaciones posibles que átomos hay en el universo observable, haciendo la fuerza bruta computacionalmente imposible. Además las claves no viajan por la red, solo el resultado del reto criptográfico.

## ed25519 vs RSA

RSA lleva décadas siendo el estándar. Necesita claves de 2048 o 4096 bits para ser seguro, lo que genera operaciones matemáticas costosas.

ed25519 usa criptografía de curva elíptica. Con solo 256 bits ofrece un nivel de seguridad equivalente a RSA de 3072 bits, es más rápido y genera claves más cortas.
Es el algoritmo recomendado actualmente para nuevas instalaciones.