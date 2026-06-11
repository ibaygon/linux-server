# Bash Scripting

## Estructura básica

```bash
#!/bin/bash
# Shebang: indica al sistema qué intérprete usar

# Variables
NOMBRE="Pietro"
FECHA=$(date +%Y-%m-%d)

# Argumentos: $1, $2... son los argumentos posicionales
# $0 es el nombre del script, $# el número de argumentos

# Estructuras de control
if [ -f "$1" ]; then
    echo "El archivo existe"
else
    echo "No existe"
fi

for i in 1 2 3; do
    echo "Iteración $i"
done
```

## Códigos de salida

Todo comando devuelve un código de salida: 0 significa éxito, cualquier otro valor es error. Se accede con `$?`. Son esenciales para la automatización porque permiten encadenar comandos o tomar decisiones según el resultado anterior.

```bash
cp archivo.txt /backup/ && echo "OK" || echo "Error"
```

## Redirección

```bash
comando > archivo.txt      # stdout a archivo (sobreescribe)
comando >> archivo.txt     # stdout a archivo (añade)
comando 2> errores.txt     # stderr a archivo
comando 2>&1               # stderr redirigido a stdout
comando > salida.txt 2>&1  # ambos al mismo archivo
```