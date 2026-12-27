# Plant Tracker

![Plant Tracker entre dos baldas de madera con seis plantas en pixel art y un cactus con una flor rosa](referencias/portada.png)

**Plant Tracker** es un diario de riego pensado para consultar desde el móvil qué plantas necesitan atención y anotar cuándo se han regado. Cada ejemplar tiene su propia ficha, incluso cuando hay varias plantas de la misma especie.

[🪴 Abrir la aplicación](https://eripinor.github.io/plant-tracker/)

## El proyecto de clase

Se ha desarrollado esta aplicación con **OpenCode** como parte del bootcamp de Python, análisis de datos e inteligencia artificial de **Upgrade Hub**. El ejercicio de clase ha consistido en crear una herramienta sencilla para resolver una necesidad del día a día.

La idea surgió de una situación habitual. Es fácil recordar que se regaron varias macetas el domingo, pero unos días después cuesta saber cuáles quedaron pendientes. Y si hay dos hiedras en casa y solo has apuntado «he regado la hiedra», ¿cuál de las dos era?

En cada ficha, el alias y la imagen ayudan a reconocer el ejemplar, mientras que la fecha del último riego y la frecuencia elegida permiten calcular el siguiente aviso.

## Un recorrido por la aplicación

| Inicio y próximo riego | Fichas de la colección |
| :---: | :---: |
| [<img src="referencias/inicio.webp" width="320" alt="Inicio de Plant Tracker con siete ejemplares y el próximo riego de Lily previsto para el 29 de diciembre">](referencias/inicio.webp) | [<img src="referencias/plantas.png" width="320" alt="Fichas de Poison Ivy y Arwen con sus ilustraciones en pixel art y las fechas de riego">](referencias/plantas.png) |

En **Inicio**, el apartado **Riegos pendientes** reúne los riegos atrasados y los previstos para hoy. Cuando no queda ninguno pendiente, muestra cuál será el siguiente. En la colección de siete plantas que aparece en la captura, la próxima en recibir agua es **Lily**, el **29 de diciembre**.

### De la ficha al próximo riego

**Poison Ivy** y **Arwen** son las dos hiedras de la colección. Las ramas colgantes de la primera y las hojas de bordes claros de la segunda permiten distinguirlas de un vistazo.

Ambas se regaron el **25 de diciembre** y tienen una frecuencia de siete días. La aplicación calcula el siguiente riego para el **1 de enero**. Si Arwen se riega finalmente el día 2, su próximo aviso pasará al día 9. La fecha de Poison Ivy se mantendrá sin cambios.

## Cómo registrar una planta

1. Pulsa **Añadir planta** y completa al menos uno de los campos de identificación. Puedes usar el nombre científico, uno o varios nombres comunes separados por comas o un alias.
2. Indica la **frecuencia de riego** en días enteros mayores que cero.
3. Selecciona la fecha del **último riego**. Si no la recuerdas, deja el campo vacío. La ficha mostrará «Sin riego registrado».
4. Si quieres, elige una fotografía de la galería. Puedes previsualizarla antes de guardar y ampliarla después desde la ficha.
5. Pulsa **Guardar planta**. El lápiz permite editar los datos y la papelera pide confirmación antes de eliminar el ejemplar.

Para anotar los siguientes riegos, pulsa **Registrar riego** en la ficha o **Registrar** en el aviso. El calendario propone la fecha de hoy y permite elegir un día anterior. Al pulsar **Guardar riego**, se actualizan el aviso y el orden de la colección.

## Tu planta en pixel art

Como parte de la personalización de Plant Tracker, se ha explorado el uso de inteligencia artificial generativa para transformar fotografías de plantas reales en ilustraciones pixel art de 16 bits, manteniendo las características propias de cada ejemplar y la coherencia visual con la aplicación.

Para ello, se ha utilizado ChatGPT junto con un prompt diseñado para conservar la morfología, los colores y los detalles distintivos de cada planta, siguiendo una estética inspirada en los videojuegos retro.

Si quieres crear tu propia colección de plantas pixeladas, puedes adjuntar una fotografía de cada ejemplar en ChatGPT y utilizar el siguiente prompt. Una vez generada la ilustración, podrás descargarla e incorporarla a la ficha correspondiente desde el apartado **Fotografía**.

**Prompt**

```text
Convierte la planta de la fotografía en un icono de pixel art
de 16 bits para un videojuego retro de jardinería.
Conserva la silueta, las proporciones, los colores y los
rasgos característicos de la planta original.

ESTILO ARTÍSTICO
- Pixel art de 16 bits.
- Píxeles cuadrados claramente visibles.
- Bordes escalonados.
- Entre 3 y 5 tonalidades por material.
- Iluminación desde la esquina superior izquierda.
- Contornos verde bosque oscuro.
- Sin degradados ni desenfoques.
- Estética de videojuego retro acogedor.

MACETA
- Barro gris cálido con borde ancho y base estrecha.
- Tierra oscura con pequeños detalles de perlita.
- Debe ocupar aproximadamente un tercio de la altura total.

COMPOSICIÓN
- Vista frontal ligeramente elevada.
- Planta completa y centrada.
- Margen libre alrededor de la ilustración.
- Elimina cualquier objeto ajeno a la planta.
- Sin textos, sombras exteriores ni elementos decorativos.

FORMATO
- PNG de 512 × 512 píxeles.
- Fondo completamente transparente.
- Diseño reconocible incluso a 80 × 80 píxeles.
```

## Datos y copias de seguridad

Se ha utilizado **IndexedDB** para guardar las fichas y las fotografías en el navegador. Cada persona que abra la aplicación en su dispositivo tendrá su propia colección.

| Copia de seguridad | Importar copia |
| :---: | :---: |
| [<img src="referencias/copia.webp" width="290" alt="Botones para exportar e importar la colección">](referencias/copia.webp) | [<img src="referencias/importar.png" width="290" alt="Importación de una copia de siete plantas con opciones para añadir, reemplazar o cancelar">](referencias/importar.png) |

**Los datos no se sincronizan entre dispositivos.** Si cambias de móvil, exporta la colección desde el navegador en el que guardaste tus plantas e importa la copia en el nuevo dispositivo.

| Opción | Para qué sirve |
| --- | --- |
| **Exportar colección** | Descarga un archivo JSON con las fichas, las fotografías, las frecuencias y las fechas de los últimos riegos. |
| **Importar colección** | Comprueba el archivo y muestra la fecha de la copia y el número de ejemplares antes de hacer cambios. |
| **Añadir a mi colección** | Incorpora las plantas nuevas y conserva las que ya tienen el mismo identificador. |
| **Reemplazar mi colección** | Permite guardar antes una copia de la colección actual y pide una segunda confirmación para sustituirla. |

Conviene conservar el archivo JSON en un lugar privado porque incluye las fotografías de la colección.

## Dificultades y decisiones de diseño

- **Dos plantas de la misma especie.** Se ha separado la identificación de cada ejemplar del nombre científico. Así, cada ejemplar conserva sus propias fechas de riego.
- **Una fecha de partida incierta.** Se ha dejado el último riego como dato opcional. Si se desconoce, la aplicación espera al primer registro para calcular el próximo aviso.
- **Fichas demasiado largas.** En las primeras pruebas con dos plantas, las fechas escritas en palabras y los botones en dos filas ocupaban buena parte de la pantalla. Se han abreviado las fechas y se ha reservado el botón más ancho para registrar el riego.
- **El título y las baldas.** En el móvil, las letras se superponían a las macetas. Se ha colocado el título entre las dos baldas y se han ajustado las ilustraciones para que las seis plantas descansen sobre la madera.

## Desarrollo y comprobaciones

La aplicación se ha desarrollado con **HTML, CSS y JavaScript** y se ha publicado en **GitHub Pages**. La cabecera y los iconos se han dibujado en **SVG**. Las imágenes de `referencias/` se han utilizado para ilustrar este documento.

Se ha revisado la interfaz en Chromium a 360, 390, 768 y 1280 píxeles de ancho. Con dos ejemplares de prueba se ha comprobado el cambio de orden después de registrar un riego, la conservación de la fecha al recargar y la importación de la misma copia dos veces sin duplicar las fichas.

## Próximas mejoras

- **Historial de riegos.** Conservar las fechas anteriores para consultar cuánto tiempo suele pasar entre dos riegos.
- **Filtros por estancia.** Agrupar las plantas del salón, la cocina o la terraza para revisarlas juntas.
- **Recordatorios en el móvil.** Estudiar la posibilidad de recibir avisos con la aplicación cerrada. Actualmente se consultan dentro de la propia aplicación.

## Documentación del proyecto

- [Instrucciones de trabajo para OpenCode](AGENTS.md)
- [Historial de prompts y pruebas](prompts/)

## Uso de IA

He utilizado herramientas de inteligencia artificial para resolver dudas técnicas, revisar código, corregir errores y preparar la documentación.

He definido los objetivos del proyecto, probado las soluciones propuestas y decidido qué cambios incorporar.

## Autoría

**Erika Pinel Ortega · *Data Analyst***

- [GitHub](https://github.com/eripinor)
- [LinkedIn](https://www.linkedin.com/in/erika-pinel/)
- [CV online](https://eripinor.github.io/)
