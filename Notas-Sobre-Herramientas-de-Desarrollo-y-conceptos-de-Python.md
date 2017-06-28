# Git
`git` es una herramienta de control de version, o en otras palabras para tener un seguimiento y control de cambios que se le hagan al codigo. Mas informacion en [este link](https://git-scm.com/). Como nota adicional, fue desarrollado por Linux Torvalds, el mismo creador de Linux.

# GitHub
[GitHub](www.github.com) es una plataforma web que se puede usar en congunto con git, es un servidor de repositorios. Ademas de la capacidad para trabajar con `git` tiene otras caracteristicas, como issue tracker o seguimiento de topicos (problemas, ideas etc)

# Docstrings
Es un bloque de texto que se pone luego de la definicion de una funcion. Hay distintos estilos por ejemplo el estilo de Google:
```python
def una_funcion(argumento1, argumento2)
    """Aca va una descripcion rapida
    
    Aca va una descripcion mas extendida.


    Notes:
        Aca se ponen cosas importantes que hay que tener cuidado.

    Args:
        argumento1 (str): argumento1 es del tipo string
        argumento2 (float): argumento2 es del tipo float

    Returns:
        Aca se describe lo que retorna esta funcion

    """
    if argumento1 == 'foo':
        return argumento2 ** 2

```

# PEP
De _Python Enhancement Proposal_ son directivas que definen ciertas reglas que tienen el objetivo de hacer python mejor, en aspectos como:  Estilo, documentacion, facilidad de leer, compatibilidad entre versiones, etc. [Aca](https://www.python.org/dev/peps/) se puede ver un indice de las PEPs (notese que el indice tambien es una PEP).

De las PEPs mas interesantes se rescatan las siguientes.

## PEP8
[Guia de Estilo](https://www.python.org/dev/peps/pep-0008/) de Python

## PEP257
[Convencion para las Docstrings](https://www.python.org/dev/peps/pep-0257/) Define que informacion debe ir en las docstrings.

# Markdown y reStructuredText
Son lenguages simplificados, casi una sintaxis, que permiten la escritura de un texto enriquecido. Por ejemplo esta pagina ha sido escrita con Markdown.

