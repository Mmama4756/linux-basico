# Navegación por el sistema

Para moverse entre carpetas se usan pocos comandos.

## Comandos principales

| Comando | Que hace |
|---------|----------|
| `pwd`   | Muestra la carpeta donde estas |
| `ls`    | Lista el contenido de la carpeta |
| `cd`    | Cambia de carpeta |

## Ejemplo

```bash
pwd
cd /home/usuario/Documentos
ls -l
cd ..
```

El comando `cd ..` sube un nivel y `cd ~` vuelve a tu carpeta personal.

!!! info "Rutas"
    Una ruta **absoluta** empieza por `/` y una ruta **relativa** depende de donde estes.

!!! warning "Cuidado"
    Linux distingue entre mayúsculas y minúsculas, `Documentos` y `documentos` son carpetas distintas.
