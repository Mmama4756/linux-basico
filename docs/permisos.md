# Permisos

Cada fichero tiene permisos de **lectura** (r), **escritura** (w) y **ejecución** (x) para el propietario, el grupo y el resto de usuarios.

```text
-rwxr-xr-- 1 usuario grupo 120 dic 9 script.sh
```

## Cambiar permisos con chmod

1. `chmod +x script.sh` da permiso de ejecución
2. `chmod 644 fichero.txt` pone rw-r--r--
3. `chown usuario fichero.txt` cambia el propietario

| Número | Permiso |
|--------|---------|
| 4 | lectura |
| 2 | escritura |
| 1 | ejecución |

!!! warning
    No es buena idea poner `chmod 777` a todo, es un problema de seguridad.
