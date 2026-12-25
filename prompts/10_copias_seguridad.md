Implementa un sistema de exportación e importación de copias de seguridad en Plant Tracker.

1. DISEÑO

Añade al final de la aplicación, debajo de la colección de plantas, un apartado discreto llamado «Copia de seguridad».

Incluye dos botones:

- Exportar colección.
- Importar colección.

Utiliza iconos pixel art originales de descarga y subida, respetando la estética actual.

Añade el siguiente texto explicativo:

«Guarda una copia de tus plantas y fotografías para recuperarlas en cualquier momento o trasladarlas a otro dispositivo.»

Mantén un diseño compacto y secundario respecto al resto de la aplicación.

2. EXPORTAR COLECCIÓN

- Genera un único archivo JSON descargable.
- Incluye todos los ejemplares y sus identificadores.
- Incluye nombres científicos, nombres comunes, alias, frecuencia de riego, fecha del último riego y fotografías.
- Convierte las fotografías almacenadas como Blob a Base64 para incorporarlas al archivo.
- Incluye la fecha de exportación y la versión del formato de la copia.
- Utiliza el nombre plant_tracker_backup_AAAA-MM-DD.json.
- Informa al usuario cuando se haya generado la copia.
- Si la colección está vacía, muestra un mensaje informativo.

3. IMPORTAR COLECCIÓN

- Permite seleccionar un archivo JSON desde el dispositivo.
- Comprueba que sea una copia válida de Plant Tracker antes de modificar ningún dato.
- Valida la estructura, los campos, las fechas, las frecuencias y las fotografías.
- Muestra una ventana de confirmación indicando la fecha de la copia y el número de plantas que contiene.

Ofrece tres opciones:

- Añadir a mi colección.
- Reemplazar mi colección.
- Cancelar.

Al añadir:
- Conserva las plantas existentes.
- Evita duplicados mediante los identificadores.
- No sobrescribas registros existentes.
- Informa de los ejemplares añadidos y omitidos.

Al reemplazar:
- Advierte claramente de que se sustituirá la colección actual.
- Solicita una confirmación adicional.
- Ofrece exportar previamente la colección actual.
- Realiza la sustitución mediante una única transacción de IndexedDB para evitar pérdidas si ocurre un error.

4. RECUPERACIÓN DE DATOS

- Restaura las fotografías como Blob en IndexedDB.
- Recalcula automáticamente los próximos riegos y los avisos según la fecha actual.
- Actualiza el contador y las fichas.
- Conserva la calidad de las fotografías exportadas, sin volver a comprimirlas.

5. SEGURIDAD Y PRIVACIDAD

- Todo el proceso debe realizarse localmente.
- No utilices servidores, servicios externos ni librerías adicionales.
- No ejecutes contenido procedente de los archivos importados.
- Si un archivo es inválido, está dañado o no hay espacio suficiente, muestra un mensaje comprensible y conserva intacta la colección original.

6. PRUEBAS

Utiliza exclusivamente bases de datos de prueba aisladas.

Comprueba:

- Exportar una colección con fotografías.
- Exportar plantas sin fotografías.
- Importar en una colección vacía.
- Importar en una colección existente.
- Importar dos veces el mismo archivo.
- Cancelar una importación.
- Reemplazar una colección.
- Rechazar archivos incorrectos o dañados.
- Comprobar que un fallo durante la importación conserva los datos anteriores.
- Verificar que las fotografías, fechas y avisos se recuperan correctamente.
- Comprobar la persistencia tras recargar.
- Revisar la interfaz en móvil y escritorio.

7. CONSERVACIÓN DEL PROYECTO

- Mantén todo el código dentro de index.html.
- No modifiques la cabecera, las ilustraciones, las fichas ni las funcionalidades existentes fuera de lo necesario para esta implementación.
- Conserva todos los datos reales del usuario.
- Guarda este mensaje en prompts/10_copias_seguridad.md.

Resume los cambios, las pruebas realizadas y las comprobaciones pendientes.

No hagas commit ni push. Detente al finalizar.
