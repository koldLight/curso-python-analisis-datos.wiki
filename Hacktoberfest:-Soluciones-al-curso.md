Hola y bienvenida :)

Esta es una pequeña guía de cara a seguir el proyecto de las pyLadiesMadrid de soluciones-data.

## Hacktoberfest

Si queréis que os cuente para el hacktoberfest de Digital Ocean, tenéis que registraros [aquí](https://hacktoberfest.digitalocean.com/). El repo ya está etiquetado con `hacktoberfest`.

## Instalar el curso en local

Tendréis que:

1. Hacer fork del proyecto
2. Instalarlo en vuestra máquina. Está detallado paso a paso en el README.md y hay diferentes formas de instalarlo. Os recomiendo la de pipenv, pero vale también via anaconda / docker.

## Estructura

Como sugerencia de organización:

* Los notebooks de soluciones estarán en `notebooks/soluciones/nombre_notebook.ipynb`.
* El nombre será el mismo que el notebook del que se han sacado.
* Aparecerán, en el notebook:

    * Arriba del todo, import de paths.py y de las librerías necesarias (pandas, numpy, ...). El fichero `paths.py` sirve para que la ruta de referencia sera la carpeta `notebooks/` y no `notebooks/soluciones/`.
    * Luego, cada uno de los ejercicios, copiando su enunciado.

* Antes de comitear el notebook, es recomendable hacer dos cosas:

    * Comprobar que el notebook completo ejecuta bien de principio a fin sin errores. Lo puedes hacer en el menú del notebook, con kernel / restart and run all y viendo si se ejecuta sin error hasta el final.
    * Borrar todos los outputs (p.e. haciendo, en el menú del notebook, cell / all output / clear). Esto es para que no se metan en el control de versiones las salidas y tener un poco más de visibilidad sobre los cambios.

He dejado un mini-ejemplo con el notebook de 02_pandas, en `notebooks/soluciones/02_pandas.ipynb` donde resuelvo el primer ejercicio y dejo los enunciados de los siguientes.

## Comentarios

* Algunos ejercicios son de resolución libre y no hace falta poner una solución, p.e. "coge un fichero excel de tu interés y cárgalo en pandas" o similar.
* Otros ejercicios presuponen que ya hay un dataframe cargado para resolverlo, deberás cargarlo antes para que funcione. Evalúa si tiene más sentido ponerlo al principio, junto con los imports (p.e. si se usa en varios ejercicios) o si lo lees dentro de la propia solución.

## Organización

* Hay una issue por cada notebook. Puedes organizarte como prefieras! Para participar en las soluciones a uno de ellos, contesta a la issue diciendo que te pones con ese notebook. También podéis asignaros varias a un mismo notebooks y repartiros el trabajo. O ser la reviewer de la PR.
* Si hay un ejercicio que no sabes resolver, no pasa nada! Deja el enunciado sin solución y resuelve el resto. Puedes comentar en la issue o en discord que falta ese.

Y por supuesto, vamos hablando por discord para cualquier cosa, si no te funciona la instalación del repo en local, o tienes alguna duda...

Gracias!!