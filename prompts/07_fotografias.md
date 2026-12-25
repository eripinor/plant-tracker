Implementa la fase 3 de AGENTS.md correspondiente a las fotografías individuales de las plantas.

1. SELECCIÓN DE FOTOGRAFÍAS

- Añade un apartado «Fotografía» al formulario de creación y edición de plantas.
- Permite seleccionar fotografías desde la galería del móvil o desde el ordenador.
- No fuerces la apertura de la cámara.
- La fotografía será opcional.
- Permite añadir fotografías a plantas existentes.
- Cada ejemplar tendrá su propia fotografía independiente.

2. PREVISUALIZACIÓN

- Muestra una previsualización antes de guardar.
- Permite cambiar y eliminar la fotografía.
- Al cancelar la edición, conserva la fotografía original.
- Si se elimina la fotografía, recupera la ilustración pixel art predeterminada.

3. DISEÑO DE LAS FICHAS

- Sustituye la ilustración predeterminada por la fotografía real cuando exista.
- Conserva la ilustración únicamente para plantas sin fotografía.
- Utiliza un marco cuadrado con bordes definidos, coherente con la estética de la aplicación.
- Utiliza object-fit: cover para evitar deformaciones.
- Conserva el aspecto natural de las fotografías, sin filtros ni pixelado.
- Permite pulsar sobre la fotografía para verla ampliada y completa, con un botón para cerrar.
- Mantén el diseño compacto y adaptado a dispositivos móviles.

4. ALMACENAMIENTO

- Guarda las fotografías en IndexedDB mediante Blob.
- Comprime las imágenes localmente antes de guardarlas.
- Limita el lado mayor a 960 píxeles, respetando las proporciones originales.
- Admite JPEG, PNG y WebP.
- Ten en cuenta las fotografías procedentes de iPhone y admite HEIC cuando el navegador permita decodificarlo.
- Respeta la orientación original de las fotografías.
- Gestiona los formatos incompatibles mediante mensajes comprensibles.
- No subas fotografías a servicios externos.
- No utilices localStorage para almacenar imágenes.
- Evita perder información si se produce un error de almacenamiento.

5. CONSERVACIÓN DE FUNCIONALIDADES

- Mantén todas las plantas existentes.
- Conserva las fotografías al editar otros campos y registrar riegos.
- No modifiques el sistema de avisos y cálculo de riegos.
- No modifiques la cabecera pixel art recién rediseñada.
- Mantén el funcionamiento sin conexión y sin librerías externas.
- Guarda este mensaje en prompts/07_fotografias.md.

6. PRUEBAS

Realiza las siguientes comprobaciones con datos de prueba aislados:

- Añadir una planta con fotografía.
- Añadir una planta sin fotografía.
- Incorporar una fotografía a una planta existente.
- Cambiar y eliminar una fotografía.
- Cancelar la edición de una fotografía.
- Registrar un riego y comprobar que la fotografía permanece.
- Editar el nombre y comprobar que la fotografía permanece.
- Registrar dos plantas de la misma especie con fotografías diferentes.
- Recargar la aplicación y comprobar la persistencia.
- Intentar seleccionar un archivo inválido.
- Comprobar la ampliación de las fotografías.
- Revisar la interfaz a 360, 390, 430 y 1280 px.

Corrige los errores que encuentres dentro del alcance solicitado.

Indica qué has implementado, qué has comprobado realmente y qué queda pendiente. No hagas commit ni push. Detente al finalizar.
