# Archivos y carpetas

## Crear y borrar

- `mkdir carpeta` crea una carpeta
- `touch fichero.txt` crea un fichero vacio
- `rm fichero.txt` borra un fichero
- `rmdir carpeta` borra una carpeta vacía

## Copiar y mover

```bash
cp fichero.txt copia.txt
mv copia.txt /tmp/
```

## Ver el contenido

Con `cat` se ve todo el fichero, con `less` se puede ir bajando poco a poco y con `head` / `tail` solo el principio o el final.

!!! danger "Peligro"
    `rm -rf` borra todo sin preguntar y **no hay papelera**. Hay que tener mucho cuidado.

!!! success "Truco"
    Pulsa la tecla *Tab* para autocompletar nombres de ficheros.

Mas información en la [documentación de GNU coreutils](https://www.gnu.org/software/coreutils/).
