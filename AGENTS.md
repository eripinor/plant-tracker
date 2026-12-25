# Plant Tracker

## 1. Objetivo del proyecto

Desarrollar una aplicación web sencilla para gestionar una colección
personal de plantas y controlar sus necesidades de riego.

La aplicación debe permitir registrar cada planta individualmente,
consultar cuándo fue regada por última vez y recibir avisos visuales
sobre cuándo corresponde volver a regarla.

La prioridad es que sea práctica, intuitiva, visualmente atractiva
y rápida de utilizar desde el móvil.

## 2. Reglas de trabajo

- Responde siempre en español.
- Utiliza explicaciones claras, breves y comprensibles.
- Trabaja exclusivamente dentro de la carpeta del proyecto.
- Implementa únicamente las funcionalidades solicitadas en cada prompt.
- No adelantes funcionalidades de fases posteriores.
- Conserva las funcionalidades que ya estén funcionando.
- No modifiques archivos innecesariamente.
- No modifiques este AGENTS.md salvo petición expresa.
- No realices commits, push ni cambios en Git sin autorización.
- No instales dependencias.
- No añadas funcionalidades adicionales por iniciativa propia.
- Mantén el código sencillo, organizado y fácil de entender.
- Utiliza comentarios en español para explicar los bloques principales.

## 3. Flujo de trabajo

### Agente Plan

- Analiza los requisitos antes de escribir código.
- Revisa los archivos existentes.
- Explica brevemente cómo abordarás la tarea.
- Identifica los posibles problemas técnicos.
- Propón las comprobaciones necesarias.
- No crees ni modifiques archivos.
- Espera mi aprobación antes de implementar.

### Agente Build

- Implementa exclusivamente la fase solicitada.
- Respeta las decisiones aprobadas durante la planificación.
- Comprueba que las funcionalidades anteriores siguen funcionando.
- Realiza las pruebas que tengas disponibles.
- No avances a la siguiente fase sin autorización.

Al finalizar cada fase, indica:

- Qué has implementado.
- Qué archivos has modificado.
- Qué pruebas has realizado y cómo.
- Qué resultados has obtenido.
- Qué queda pendiente de comprobar.

No afirmes haber realizado pruebas que no hayas podido ejecutar.

## 4. Requisitos técnicos

La aplicación debe desarrollarse utilizando exclusivamente:

- HTML5.
- CSS3.
- JavaScript vanilla.
- IndexedDB para el almacenamiento local.

Todo el código de la aplicación debe estar contenido en un único
archivo llamado index.html.

No utilizar:

- Frameworks.
- Librerías externas.
- Backend.
- Bases de datos externas.
- APIs externas.
- Recursos gráficos externos.
- Dependencias que requieran instalación.

La aplicación debe:

- Funcionar sin conexión una vez disponible localmente.
- Ser compatible con GitHub Pages.
- Adaptarse a dispositivos móviles y ordenadores.
- Conservar los datos después de cerrar el navegador.
- Funcionar sin necesidad de registro o inicio de sesión.
- Utilizar el español como idioma de la interfaz.

## 5. Identidad visual

El nombre provisional de la aplicación es Plant Tracker.

La estética debe estar inspirada en una habitación luminosa
decorada con plantas, representada mediante pixel art.

### Dirección artística

- Fondo blanco puro.
- Diseño limpio, sencillo y acogedor.
- Estética pixel art cuidada y coherente.
- Baldas de madera con diferentes plantas.
- Plantas colgantes que caigan desde las baldas.
- Macetas de diferentes formas y tamaños.
- Hojas de diferentes tonalidades verdes.
- Pequeños elementos decorativos relacionados con la jardinería.
- Espacios en blanco suficientes para evitar sobrecargar la interfaz.

### Paleta de colores

- Blanco: #FFFFFF
- Verde bosque: #284B35
- Verde hoja: #568A4C
- Verde salvia: #A8C69F
- Verde claro: #E3EEDF
- Madera natural: #C99A68
- Madera oscura: #8B6345
- Terracota: #C97854
- Azul agua: #75BCD5
- Negro suave: #252B27

La paleta puede ajustarse ligeramente para garantizar la legibilidad
y la coherencia visual.

### Elementos gráficos

- Crear ilustraciones originales en pixel art.
- Utilizar SVG integrado en el HTML o técnicas equivalentes.
- Mantener bordes definidos y formas escalonadas.
- Utilizar sombras pixeladas discretas.
- Incorporar iconos pixelados para las acciones principales.
- Utilizar una regadera o una gota de agua para el riego.
- Mostrar una pequeña planta pixelada cuando no exista fotografía.
- Mantener las fotografías reales sin aplicarles filtros pixelados.

### Tipografía e interfaz

- Títulos con estética pixel art.
- Textos secundarios fácilmente legibles.
- Botones rectangulares con bordes definidos.
- Tarjetas sencillas y ordenadas.
- Controles cómodos para utilizar con los dedos.
- Mantener una jerarquía visual clara.

Evitar:

- Degradados.
- Glassmorphism.
- Sombras exageradas.
- Colores excesivamente saturados.
- Emojis como sustitutos de ilustraciones.
- Bordes excesivamente redondeados.
- Estética de dashboard empresarial.
- Exceso de tarjetas, estadísticas y elementos decorativos.
- Diseños que parezcan una plantilla genérica.

## 6. Registro de plantas

Cada planta debe tener una ficha independiente.

### Campos

- Identificador único generado automáticamente.
- Nombre científico.
- Nombre común.
- Alias o nombre personal.
- Frecuencia de riego en días.
- Fecha del último riego.
- Fotografía opcional.

### Requisitos

- Permitir varios nombres comunes para una misma planta.
- Permitir registrar diferentes ejemplares de la misma especie.
- Cada ejemplar debe tener sus propios datos de riego.
- Permitir añadir plantas.
- Permitir editar plantas.
- Permitir eliminar plantas mediante confirmación.
- Permitir cancelar los cambios sin modificar los datos originales.

### Validaciones

- Debe existir al menos un campo identificativo entre el nombre
  científico, el nombre común y el alias.
- La frecuencia de riego debe ser un número entero positivo.
- No permitir fechas de riego futuras.
- La fotografía debe ser opcional.
- La fecha del último riego puede quedar inicialmente vacía.
- Mostrar mensajes de error claros en español.

## 7. Pantalla principal

La aplicación debe disponer de una pantalla principal desde la que
se pueda consultar y gestionar toda la colección.

Debe incluir:

- Nombre de la aplicación.
- Decoración superior con baldas y plantas en pixel art.
- Botón para añadir una planta.
- Zona de avisos de riego.
- Colección de plantas registradas.

Cada planta debe mostrar:

- Fotografía o ilustración predeterminada.
- Alias, cuando exista.
- Nombre común.
- Nombre científico en cursiva.
- Frecuencia de riego.
- Fecha del último riego.
- Fecha del próximo riego.
- Estado actual del riego.
- Botón para registrar un riego.
- Opciones para editar y eliminar.

El alias tendrá prioridad como título de la ficha.

Si no existe alias, utilizar el nombre común y, en su defecto,
el nombre científico.

Cuando no existan plantas registradas, mostrar una ilustración
pixelada y un mensaje que invite a añadir la primera planta.

No introducir plantas de ejemplo en la versión final.

## 8. Sistema de riego

Cada planta tendrá una frecuencia de riego independiente.

El próximo riego se calculará mediante la siguiente fórmula:

Próximo riego = Fecha del último riego + Frecuencia en días

La aplicación debe permitir:

- Registrar un riego desde la pantalla principal.
- Seleccionar la fecha en la que se ha realizado el riego.
- Proponer automáticamente la fecha actual.
- Registrar riegos realizados en días anteriores.
- Corregir la fecha del último riego.
- Recalcular automáticamente la próxima fecha de riego.
- Actualizar los avisos después de registrar un riego.

Los cálculos deben utilizar días naturales y la fecha local
del dispositivo.

Gestionar correctamente los cambios de mes, año y horario.

## 9. Avisos de riego

La pantalla principal debe mostrar de forma clara qué plantas
necesitan ser regadas.

Establecer los siguientes estados:

### Riego atrasado

- La fecha prevista de riego ya ha pasado.
- Utilizar un indicador en tono terracota o rojo suave.
- Mostrar los días de retraso.

Ejemplo: "Riego pendiente desde hace 2 días".

### Regar hoy

- La fecha prevista coincide con la fecha actual.
- Utilizar un indicador destacado.
- Mostrar el mensaje "Regar hoy".

### Próximo riego

- La fecha prevista es posterior a la fecha actual.
- Utilizar un indicador verde o azul.
- Mostrar el tiempo restante.

Ejemplos:

- "Regar mañana".
- "Regar en 3 días".

### Sin riego registrado

- La planta todavía no dispone de una fecha de último riego.
- Mostrar el mensaje "Sin riego registrado".
- Permitir registrar el primer riego.

Ordenar las plantas según la urgencia de riego:

1. Riegos atrasados.
2. Riegos previstos para hoy.
3. Próximos riegos.
4. Plantas sin fecha registrada.

Los avisos deben actualizarse automáticamente al abrir la aplicación,
registrar un riego, modificar una planta o cambiar de día.

Los avisos se mostrarán dentro de la propia aplicación.

## 10. Fotografías

Cada planta podrá tener una fotografía personalizada.

Debe ser posible:

- Seleccionar una imagen desde el dispositivo.
- Visualizar una vista previa.
- Sustituir la fotografía.
- Eliminar la fotografía.
- Guardar una planta sin fotografía.

Aceptar imágenes JPEG, PNG y WebP.

Optimizar las imágenes antes de almacenarlas para reducir el espacio
ocupado sin perder calidad visual de forma significativa.

Las imágenes deben conservar sus proporciones originales.

Una planta sin fotografía mostrará una ilustración de una planta
en pixel art.

Las fotografías deben permanecer almacenadas después de cerrar
y volver a abrir la aplicación.

## 11. Almacenamiento y privacidad

Utilizar IndexedDB para almacenar los datos y las fotografías.

- Guardar los datos localmente en el navegador.
- No enviar información a servidores externos.
- No utilizar servicios de terceros.
- No solicitar datos personales.
- No eliminar registros existentes durante las actualizaciones.
- Gestionar los posibles errores de almacenamiento.
- Informar al usuario si no se ha podido guardar un cambio.
- Mostrar una pequeña indicación sobre el almacenamiento local.

Los datos pertenecen al navegador y dispositivo utilizados.

## 12. Diseño responsive

La aplicación debe estar especialmente optimizada para móviles.

### Móvil

- Una columna principal.
- Botones fácilmente accesibles.
- Formularios cómodos de completar.
- Fotografías proporcionadas.
- Decoración adaptada al ancho disponible.
- Sin desplazamiento horizontal.

### Ordenador

- Distribución de las plantas en varias columnas.
- Aprovechamiento equilibrado del espacio.
- Decoración superior más amplia.
- Contenido centrado y ordenado.

Comprobar el diseño en anchos de 360 px, 768 px y 1280 px.

## 13. Pruebas mínimas

Comprobar las siguientes situaciones:

- Añadir una planta.
- Añadir varias plantas de la misma especie.
- Registrar varios nombres comunes.
- Editar una planta.
- Eliminar una planta.
- Cancelar una eliminación.
- Registrar un riego.
- Registrar un riego anterior.
- Rechazar una fecha futura.
- Modificar la frecuencia de riego.
- Calcular correctamente el próximo riego.
- Detectar riegos atrasados.
- Detectar riegos previstos para hoy.
- Gestionar plantas sin riegos registrados.
- Añadir una fotografía.
- Sustituir una fotografía.
- Eliminar una fotografía.
- Conservar los datos después de recargar la página.
- Conservar los datos después de cerrar el navegador.
- Comprobar el funcionamiento en móvil y escritorio.

## 14. Límites del proyecto

Este proyecto es un prototipo educativo que debe poder
desarrollarse en una tarde.

No implementar por el momento:

- Registro de usuarios.
- Inicio de sesión.
- Sincronización entre dispositivos.
- Reconocimiento de plantas mediante inteligencia artificial.
- Recomendaciones automáticas de cuidados.
- Información meteorológica.
- Notificaciones externas.
- Calendarios complejos.
- Estadísticas avanzadas.
- Historial completo de riegos.
- Modo oscuro.

Priorizar la sencillez, la utilidad, la estabilidad y la calidad
visual de las funcionalidades principales.