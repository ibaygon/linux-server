# Permisos en Linux

## Cadena de permisos

Cada archivo tiene una cadena de 10 caracteres como `-rwxr-xr--`.

El primer carácter indica el tipo: `-` archivo, `d` directorio, `l` enlace.
Los siguientes nueve se dividen en tres grupos de tres: propietario, grupo y otros.
Cada grupo tiene tres posiciones: `r` lectura (4), `w` escritura (2), `x` ejecución (1).

Ejemplo: `-rwxr-xr--`
- Propietario: rwx = lectura, escritura y ejecución
- Grupo: r-x = lectura y ejecución, sin escritura
- Otros: r-- = solo lectura

## Usuario estándar vs root

Un usuario estándar solo puede modificar sus propios archivos y los de su grupo.
El usuario root tiene acceso total al sistema sin restricciones: puede leer, escribir y ejecutar cualquier archivo, modificar la configuración del sistema y gestionar otros usuarios. Por eso nunca se usa root para tareas cotidianas.

## chmod y chown

chmod cambia los permisos de un archivo:
```bash
chmod 755 script.sh      # rwxr-xr-x
chmod u+x script.sh      # añade ejecución al propietario
chmod o-w archivo.txt    # quita escritura a otros
```

chown cambia el propietario y grupo:
```bash
chown pietro archivo.txt          # cambia propietario
chown pietro:devs archivo.txt     # cambia propietario y grupo
chown -R pietro /var/www/         # recursivo en directorio
```

## Bit SUID

El bit SUID (Set User ID) hace que un ejecutable corra con los permisos de su propietario en lugar de los del usuario que lo ejecuta. Se representa con `s` en la posición de ejecución del propietario: `-rwsr-xr-x`.

El ejemplo más conocido es `/usr/bin/passwd`, que necesita escribir en `/etc/shadow` (propiedad de root) pero lo ejecutan usuarios normales.

Es un riesgo de seguridad si se aplica a scripts o programas que no lo necesitan, ya que un atacante podría aprovecharlo para escalar privilegios.