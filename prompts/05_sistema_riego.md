Implementa la fase 2 de AGENTS.md correspondiente al sistema de riego y recordatorios.

1. FORMULARIO DE PLANTAS

- Mantén el campo actual de frecuencia de riego en días.
- Añade un campo llamado «Último riego» con un calendario para seleccionar la fecha.
- Permite seleccionar hoy o cualquier fecha anterior.
- Impide seleccionar fechas futuras.
- El campo será opcional, por si todavía no conocemos esa información.

2. CÁLCULO AUTOMÁTICO

Calcula la fecha del próximo riego mediante la siguiente operación:

Último riego + frecuencia de riego en días.

Ejemplo:
- Último riego: 21/12/2026.
- Frecuencia: cada 3 días.
- Próximo riego: 24/12/2026.

Utiliza fechas locales y contempla correctamente los cambios de mes, año y horario.

3. FICHAS INDIVIDUALES

Cada ficha debe mostrar:

- Frecuencia de riego.
- Fecha del último riego.
- Fecha del próximo riego.
- Estado actual del riego.

Utiliza los siguientes estados visuales:

- Rojo apagado: riego atrasado, indicando los días de retraso.
- Naranja: toca regar hoy.
- Amarillo ocre: toca regar mañana.
- Verde: próximo riego en X días.
- Gris: sin riego registrado.

Mantén la coherencia con la paleta actual y utiliza pequeños iconos pixel art originales. No utilices emojis. Asegura que los textos sean legibles sobre sus fondos.

4. BOTÓN REGISTRAR RIEGO

- Añade un botón «Registrar riego» en cada ficha.
- Dale mayor protagonismo que a Editar y Eliminar.
- Al pulsarlo, abre un pequeño selector de fecha con el día de hoy seleccionado por defecto.
- Permite registrar un riego de un día anterior.
- Incluye las opciones Guardar y Cancelar.
- Al guardar, actualiza automáticamente el último riego, el próximo riego y el estado de la planta.

5. AVISOS EN LA PANTALLA PRINCIPAL

Añade una sección compacta llamada «Riegos pendientes» antes del listado de plantas.

- Identifica las plantas con riegos atrasados.
- Identifica las plantas que toca regar hoy.
- Permite registrar el riego directamente desde el aviso.
- Si no hay riegos pendientes, muestra cuál será el próximo riego y de qué planta.
- Si no hay fechas registradas, invita a registrar el primer riego.
- Evita ocupar demasiado espacio en móvil.

Ordena las fichas por proximidad de riego, colocando primero las atrasadas y al final las que no tengan fecha registrada.

Los avisos deben actualizarse automáticamente al abrir la aplicación, volver a la pestaña, cambiar de día o modificar los datos.

6. PERSISTENCIA Y DISEÑO

- Conserva IndexedDB y todos los registros existentes.
- No asignes automáticamente una fecha de último riego a las plantas existentes.
- Conserva la cabecera recién modificada.
- Mantén la estética pixel art, el fondo blanco y el diseño responsive.
- No añadas librerías externas.
- No implementes todavía las fotografías.
- Guarda este mensaje en prompts/05_sistema_riego.md.

7. PRUEBAS

Comprueba los siguientes casos:

- Planta con riego atrasado.
- Planta que toca regar hoy.
- Planta que toca regar mañana.
- Planta sin fecha de último riego.
- Registro de un nuevo riego.
- Modificación de la frecuencia.
- Rechazo de fechas futuras.
- Cambio de mes y de año.
- Persistencia después de recargar la página.
- Visualización en móvil y escritorio.

Resume los cambios, las pruebas realizadas y cualquier comprobación pendiente. Detente al finalizar.
