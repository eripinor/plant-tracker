# Plant Tracker

![Plant Tracker entre dos baldas de madera con seis plantas en pixel art y un cactus con una flor rosa](referencias/portada.png)

¿Ya se ha regado el poto del salón? ¿Le tocaba hoy al de la cocina? Si el último riego se retrasó dos días, ¿cuándo será el siguiente?

**Plant Tracker** es un diario de riego pensado para consultar desde el móvil qué plantas necesitan atención y anotar cuándo se han regado. Cada ejemplar tiene su propia ficha, incluso cuando hay varias plantas de la misma especie.

[🪴 Cómo abrir la aplicación](#desarrollo-y-comprobaciones)

## El proyecto de clase

Se ha desarrollado esta aplicación con **OpenCode** como parte del bootcamp de Python, análisis de datos e inteligencia artificial de **Upgrade Hub**. El ejercicio de clase ha consistido en crear una herramienta sencilla para resolver una necesidad del día a día.

La idea surgió de una situación habitual. Es fácil recordar que se regaron varias macetas el domingo, pero unos días después cuesta saber cuáles quedaron pendientes. Si hay dos potos en casa, el nombre de la especie tampoco ayuda a distinguirlos.

En cada ficha, el alias y la fotografía ayudan a reconocerlo, mientras que la fecha del último riego y la frecuencia elegida permiten calcular el siguiente aviso.

## Un recorrido por la aplicación

| Inicio | Antes de regar | Después de regar |
| :---: | :---: | :---: |
| [![Inicio con el aviso de riego del poto del salón](referencias/inicio.png)](referencias/inicio.png) | [![El poto del salón tiene un riego previsto para hoy y el de la cocina para mañana](referencias/coleccion.png)](referencias/coleccion.png) | [![Tras registrar el riego del salón, el poto de la cocina ocupa el primer lugar](referencias/actualizado.png)](referencias/actualizado.png) |

En **Inicio**, el apartado **Riegos pendientes** reúne los riegos atrasados y los previstos para hoy. Se puede registrar cada uno desde el propio aviso. Cuando se han completado todos, aparece el siguiente ejemplar que habrá que regar.

En las capturas se han registrado dos ejemplares de *Epipremnum aureum*. Al **poto del salón** se le ha asignado una frecuencia de siete días y al **poto de la cocina**, una de cinco. Son valores de ejemplo que se pueden ajustar en cada ficha.

### De la ficha al próximo riego

El 24 de diciembre, el poto del salón aparece primero porque se regó por última vez el día 17. Al registrar el riego del día 24, su próxima fecha pasa al **31 de diciembre**. El poto de la cocina, previsto para el **25 de diciembre**, sube al primer puesto sin que se haya modificado su ficha.

Si el poto del salón se hubiera regado el día 26, el siguiente aviso habría pasado al **2 de enero**. La aplicación cuenta los días desde la fecha en que se regó la planta.

## Cómo registrar una planta

1. Pulsa **Añadir planta** y completa al menos uno de los campos de identificación. Puedes usar el nombre científico, uno o varios nombres comunes separados por comas o un alias.
2. Indica la **frecuencia de riego** en días enteros mayores que cero.
3. Selecciona la fecha del **último riego**. Si no la recuerdas, deja el campo vacío. La ficha mostrará «Sin riego registrado».
4. Si quieres, elige una fotografía de la galería. Puedes previsualizarla antes de guardar y ampliarla después desde la ficha.
5. Pulsa **Guardar planta**. El lápiz permite editar los datos y la papelera pide confirmación antes de eliminar el ejemplar.

Para anotar los siguientes riegos, pulsa **Registrar riego** en la ficha o **Registrar** en el aviso. El calendario propone la fecha de hoy y permite elegir un día anterior. Al pulsar **Guardar riego**, se actualizan el aviso y el orden de la colección.

## Datos y copias de seguridad

Se ha utilizado **IndexedDB** para guardar las fichas y las fotografías en el navegador. Cada persona que abra la aplicación en su dispositivo tendrá su propia colección.

| Copia de seguridad | Importar copia |
| :---: | :---: |
| [<img src="referencias/copia.png" width="290" alt="Botones para exportar e importar la colección">](referencias/copia.png) | [<img src="referencias/importar.png" width="290" alt="Importación de una copia de dos plantas con opciones para añadir, reemplazar o cancelar">](referencias/importar.png) |

**Los datos no se sincronizan entre dispositivos.** Para cambiar de móvil o pasar de la dirección local a la web publicada, guarda primero una copia desde el navegador en el que ya tienes las plantas.

| Opción | Para qué sirve |
| --- | --- |
| **Exportar colección** | Descarga un archivo JSON con las fichas, las fotografías, las frecuencias y las fechas de los últimos riegos. |
| **Importar colección** | Comprueba el archivo y muestra la fecha de la copia y el número de ejemplares antes de hacer cambios. |
| **Añadir a mi colección** | Incorpora las plantas nuevas y conserva las que ya tienen el mismo identificador. |
| **Reemplazar mi colección** | Permite guardar antes una copia de la colección actual y pide una segunda confirmación para sustituirla. |

Conviene conservar el archivo JSON en un lugar privado porque incluye las fotografías de la colección.

## Dificultades y decisiones de diseño

- **Dos plantas de la misma especie.** Se ha separado la identificación de cada ejemplar del nombre científico. Así, registrar el riego de un poto deja intactos los datos del otro.
- **Una fecha de partida incierta.** Se ha dejado el último riego como dato opcional. Si se desconoce, la aplicación espera al primer registro para calcular el próximo aviso.
- **Fichas demasiado largas.** En las primeras pruebas con dos plantas, las fechas escritas en palabras y los botones en dos filas ocupaban buena parte de la pantalla. Se han abreviado las fechas y se ha reservado el botón más ancho para registrar el riego.
- **El título y las baldas.** En el móvil, las letras se superponían a las macetas. Se ha colocado el título entre las dos baldas y se han ajustado las ilustraciones para que las seis plantas descansen sobre la madera.

## Desarrollo y comprobaciones

Se han reunido **HTML, CSS y JavaScript** en un único archivo, `index.html`, sin dependencias externas ni compilación. La cabecera y los iconos se han dibujado en **SVG**. Las imágenes de `referencias/` se han utilizado para ilustrar este documento.

Para probar la aplicación en el ordenador, abre `index.html` en un navegador moderno. También puedes ejecutar `python -m http.server 8000 --bind 127.0.0.1` desde la carpeta del proyecto y abrir [la página local](http://127.0.0.1:8000/).

Se ha revisado la interfaz en Chromium a 360, 390, 768 y 1280 píxeles de ancho. Con dos ejemplares de prueba se ha comprobado el cambio de orden después de registrar un riego, la conservación de la fecha al recargar y la importación de la misma copia dos veces sin duplicar las fichas.

### Ajustes pendientes

Queda por comprobar la orientación de las fotos tomadas con distintos móviles y la apertura de archivos HEIC en los navegadores que admitan ese formato.

## Próximas mejoras

- **Historial de riegos.** Conservar las fechas anteriores para consultar cuánto tiempo suele pasar entre dos riegos.
- **Filtros por estancia.** Agrupar las plantas del salón, la cocina o la terraza para revisarlas juntas.
- **Recordatorios en el móvil.** Estudiar la posibilidad de recibir avisos con la aplicación cerrada. Actualmente se consultan dentro de la propia aplicación.

## Documentación del proyecto

- [Instrucciones de trabajo para OpenCode](AGENTS.md)
- [Historial de prompts y pruebas](prompts/)

## Autoría

**Erika Pinel Ortega · *Data Analyst***

- [GitHub](https://github.com/eripinor)
- [LinkedIn](https://www.linkedin.com/in/erika-pinel/)
- [CV online](https://eripinor.github.io/)
