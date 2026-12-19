---
lang: es-ES
---

# Mi Cuaderno

Cuaderno del profesor para organizar grupos y alumnado, actividades, calificaciones, asistencia e informes. Autor: **Juan Luis Palmés Martín**.

## Descargar

- **[Windows x64 — descargar Mi Cuaderno 2.5.6 (.exe)](https://github.com/JLPalmes/mi-cuaderno/releases/download/v2.5.6/Mi-Cuaderno-2.5.6-Windows-x64-Setup.exe)**.
- **[Mac Apple Silicon — descargar Mi Cuaderno 2.5.5 (.dmg)](https://github.com/JLPalmes/mi-cuaderno/releases/download/v2.5.5/Mi-Cuaderno-2.5.5-Mac-arm64.dmg)**. Requiere M1 o posterior y macOS 11 o posterior; no es compatible con Mac Intel.
- Publicaciones con fuentes y licencias: [Windows 2.5.6](https://github.com/JLPalmes/mi-cuaderno/releases/tag/v2.5.6) y [Mac 2.5.5](https://github.com/JLPalmes/mi-cuaderno/releases/tag/v2.5.5).

El usuario confirmó que el salto al editar notas quedó resuelto en **Windows 2.4.5** y **Mac 2.4.7**. El instalador de Windows 2.4.5 se compiló desde `e7120ce` y el de Mac desde `d614ff7`, que incluye los ajustes posteriores de interfaz. Ambas versiones incluyen Pincel por evaluación, observaciones, recuperaciones, registros sin ponderación y asistencia por sesiones, y admiten copias JSON de formato 3. **Las nuevas copias JSON de formato 3 no pueden importarse en Mac 2.0.2 ni en Windows hasta 2.2.1.** Se aceptan las copias antiguas y se conserva un respaldo SQLite antes de actualizar.

El instalador de Windows no tiene firma de editor. **Antes de actualizar, exporta una copia JSON externa y cierra la aplicación.** Si 2.0.3 no se cierra, exporta primero la copia y finaliza Mi Cuaderno desde el Administrador de tareas.

Mac 2.4.8 incorpora el orden alfabético del alumnado y propone la evaluación de la última sesión del grupo. [Instalador, fuentes, licencias y huellas](https://github.com/JLPalmes/mi-cuaderno/releases/tag/v2.4.8).

## Windows 2.5.6

Versión de mantenimiento con Vite 8.1.7 y avisos de licencias actualizados. Se mantienen los cálculos y el formato de los cuadernos. La instalación de Windows 2.5.6 es manual hasta completar la firma del actualizador. El canal automático sigue en 2.5.5 para Windows y Mac.

## Windows y Mac 2.5.5

- Incluye la recuperación del actualizador de 2.5.4: consultas con plazo, descarga cancelable y protección de la instalación.
- Fechas de sesiones en formato español al registrar faltas, tanto en el selector como en el campo de fecha, sin cambiar los datos guardados.
- Casillas de sincronización alineadas con la primera línea de su texto.
- 459 pruebas de interfaz y 74 nativas correctas en Mac; pendiente el uso cotidiano con el canal real.
- Instaladores y firmas de Mac y Windows publicados y verificados. Windows generado en Actions con 459 pruebas de interfaz correctas. Canal automático común 2.5.5 activo para ambas plataformas.

## Mac 2.5.4

- Plazos de consulta y descarga para recuperar el control cuando el canal no responde.
- Descarga cancelable; cerrar Ayuda espera la confirmación nativa de cancelación para impedir una instalación tardía.
- Protege la fase de respaldo e instalación una vez iniciada y mantiene la firma y los controles de conservación de datos.
- 459 pruebas de interfaz y 74 nativas correctas en Mac; pendiente el uso cotidiano con el canal real.
- Entrega intermedia sustituida por 2.5.5. No se publicó un instalador Windows 2.5.4 ni se activó esta versión en el canal automático.

## Windows y Mac 2.5.3

- Cancelación real de la espera de autorización Google desde el botón, la X o Escape, sin bloqueo global de la aplicación.
- Controles disponibles tras cancelar o fallar la autorización; comprobado también el error de contraseña de cifrado sin incorporar datos.
- Corregidos los avisos de seguridad de DOMPurify y Terser. Auditoría pnpm limpia.
- 454 pruebas de interfaz y 72 nativas correctas en Mac; pendiente el uso cotidiano con Google.
- Instaladores y firmas de Mac y Windows publicados y verificados. Windows generado en Actions con 454 pruebas de interfaz correctas. Canal automático común 2.5.3 activo para ambas plataformas.

## Windows y Mac 2.5.2

- Columnas de actividades ordenadas por fecha programada, de más antigua a más reciente.
- Modificar la fecha recoloca la columna; fechas iguales conservan su orden de creación.
- Instaladores y firmas de Windows y Mac publicados y verificados. Canal automático común 2.5.2 activo para ambas plataformas.
- Windows generado en GitHub Actions con 451 pruebas de interfaz correctas, auditoría de dependencias, TypeScript, lint y verificación de huellas. Pendiente la prueba real de instalación y actualización en Windows.

## Mac 2.5.1

- Incorpora los cambios de Roquetes: altura útil en Evaluación, sincronización con cancelación y plazos y permisos explícitos.
- En Mac pasan 149 pruebas generales, 449 de interfaz y 70 Rust; cinco pruebas opcionales omitidas. Pendiente la comprobación visual en uso cotidiano.
- Instalador manual y fuentes publicados. Firmas de Mac y Windows verificadas; actualización automática 2.5.1 disponible para ambas plataformas.

## Windows 2.5.1

- Evaluación aprovecha también la altura disponible, sin el antiguo límite de 640 píxeles de tabla.
- Inspección de Drive sin bloquear la edición; si cambian los datos, no se envía una instantánea anterior. Detener sincronización y plazo total acotado, conservando la confirmación de envíos iniciados.
- Comprobación de protección del proveedor reutilizada por sesión; cada escritura mantiene su revisión y confirmación.
- Permisos explícitos de Tauri, actualizaciones de seguridad de SQLite y dependencias y control de coherencia de la clave pública. Sin cambios de esquema ni de formato JSON.
- 149 pruebas generales, 449 de interfaz y 70 Rust correctas, además de TypeScript, lint, formato y Clippy. Pendiente la prueba visual del espacio vertical por el usuario. La validación nativa Mac está descrita arriba.
- Instalador Windows sin firma de editor. Firma del actualizador 2.5.1 verificada y publicada; canal automático 2.5.1 activo para Windows y Mac.

## Windows 2.5.0

- Incorpora el rediseño de Evaluación de Mac: todo el ancho, fecha y edición en los encabezados y eliminación con confirmación desde el formulario.
- Ponderaciones decimales, presentación limitada y opción para completar el 100 % de la última actividad.
- Revisión explícita antes de incorporar otro cuaderno de Drive y confirmación nativa al salir si hay cambios locales pendientes. No se sincroniza al cerrar.
- 146 pruebas generales, 443 de interfaz y 65 Rust correctas en Windows, además de TypeScript, lint, formato y Clippy. Pendiente el recorrido visual final del usuario.
- El canal y la clave pública de producción están configurados. Windows se instala manualmente hasta firmar este instalador exacto en el Mac; no se anuncia una actualización automática Windows sin firma. El destino firmado de Mac se conserva.

## Novedades de Mac 2.5.0

- Contenido a todo el ancho de la ventana.
- Fecha y edición en cada encabezado de actividad, con el botón junto al borde superior.
- Eliminación con confirmación en el formulario de edición; retirada la fila Gestionar actividades.
- Número de actividades junto a los contadores de pendientes.
- Pendiente de comprobación visual en la aplicación.
- Instalador manual y actualización automática firmada disponibles para Mac.

## Novedades de Mac 2.4.25

- Barra horizontal de Gestionar actividades con espacio y estilo explícitos desde el primer despliegue.
- Pendiente de confirmación visual en la aplicación.
- Instalador manual y actualización automática firmada disponibles para Mac.

## Novedades de Mac 2.4.24

- Al salir se avisa de cambios locales pendientes de sincronizar; no se inicia un intercambio. Sin sincronización configurada no se avisa.
- La primera sincronización confirmada tras actualizar establece la referencia persistente del aviso.
- Tarjetas de actividades más compactas, botones en vertical y ponderación junto a la fecha.
- Confirmación antes de eliminar una actividad y sus calificaciones.
- Instalador manual y actualización automática firmada disponibles para Mac.

## Novedades de Mac 2.4.23

- Ponderaciones individuales limitadas a cinco decimales, sin desbordamiento.
- Opción de completar el 100 % en la última actividad cuando falta menos de un punto porcentual.
- Instalador manual y actualización automática firmada disponibles para Mac.

## Novedades de Mac 2.4.22

- Sumas de ponderaciones con un máximo de tres decimales.
- Títulos de actividades limitados a tres líneas con texto truncado.
- Instalador manual y actualización automática firmada disponibles para Mac.

## Novedades de Mac 2.4.21

- Ponderación de actividades con decimales y sin flechas de incremento.
- Instalador manual y actualización automática firmada disponibles para Mac.

## Novedades de Mac 2.4.20

- Confirmación nativa al salir y revisión obligatoria antes de incorporar el cuaderno recibido al iniciar.
- Advertencia sobre datos antiguos y texto de sincronización simplificado.
- Instalación manual y paquete firmado de actualización automática disponibles para Mac.

## Novedades de Mac 2.4.19

- Corrige el cierre tras guardar y sincronizar y amplía el mensaje de estado.
- Incorpora la sincronización cifrada con Google Drive de Windows 2.4.18.
- El canal estable de actualizaciones para Mac está configurado con paquetes firmados. La primera instalación de 2.4.19 se realiza manualmente.

## Novedades de Windows 2.4.18

- El correo de la cuenta de Google aparece en la barra de estado de la pantalla principal, además del diálogo. Si no puede comprobarse de nuevo, se retira la dirección anterior.
- Acceso visible **Configurar**, junto a **Sincronizar** en el menú lateral. Permite abrir la configuración después de sincronizar correctamente, sin iniciar otro intercambio.
- Mantiene los permisos de Google, las reglas de cálculo, SQLite y las copias JSON. Pasan 146 pruebas generales y 434 de interfaz.
- Instalación manual. Pendientes las pruebas de los compañeros y la sincronización completa con Mac.

## Novedades de Windows 2.4.17

- Sincronizar muestra el correo de la cuenta devuelto por Google con el permiso existente. Al reconectar oculta la dirección anterior; si no puede consultarla, lo indica sin presentar un correo antiguo como confirmado.
- Limpieza de estados y ramas de la sincronización por carpeta y de restos de Next. Se conservan migraciones, respaldos, reglas de cálculo y formato JSON/SQLite 3.
- El propietario confirma que el registro OAuth de Google está en producción. No se requiere una lista de usuarios de prueba; las políticas de cada centro pueden limitar el acceso.
- Cuenta consultada realmente sin registrar su dirección ni leer el cuaderno. Pendientes las pruebas de los compañeros y la sincronización completa con Mac. Instalación manual; canal de actualizaciones pendiente.

## Novedades de Windows 2.4.16

- Conexión directa con Google Drive como única vía de sincronización, con cifrado local y permiso y clave recordados por el sistema.
- Corregida la configuración de autorización y la protección de escrituras simultáneas. Una prueba real con datos aleatorios verificó el rechazo de revisiones antiguas y la conservación del contenido; no se accedió al cuaderno.
- Mensajes diferenciados para frase introducida, clave guardada y errores. El usuario comunica que esta versión parece funcionar; la sincronización completa entre Windows y Mac sigue pendiente de prueba.
- Sin cambios en SQLite, las copias JSON de formato 3 ni los cálculos. El canal de actualización automática de la aplicación sigue pendiente: esta entrega se instala manualmente.

## Novedades de Windows 2.4.10

- Incorpora la búsqueda de actualizaciones en Ayuda y los respaldos previos de SQLite.
- El canal queda pendiente de clave y manifiesto. Esta entrega se instala manualmente.
- Compilado y validado localmente en Windows. Mac conserva su instalador 2.4.9.

## Novedades de Windows y Mac 2.4.9

- Los círculos de colores muestran el número de orden alfabético del alumnado, también al filtrar por notas pendientes.
- Incorpora los ajustes de la tabla de Evaluación y la evaluación por defecto de las sesiones de Mac 2.4.8.

## Novedades de Mac 2.4.7

- Se retira el aviso visual «Calculando…» de la barra de guardado. El usuario ha confirmado que la tabla ya no salta al editar notas en Mac.
- [Instalador, fuentes, licencias y huellas](https://github.com/JLPalmes/mi-cuaderno/releases/tag/v2.4.7).

## Novedades de Mac 2.4.6

- La tabla reserva espacio para los resultados y «Solo pendientes» conserva sus filas mientras se recalculan las notas.
- Pasan las 376 pruebas de interfaz. El salto seguía ocurriendo en esta versión y quedó resuelto en 2.4.7.
- [Instalador, fuentes, licencias y huellas](https://github.com/JLPalmes/mi-cuaderno/releases/tag/v2.4.6).

## Novedades de Windows 2.4.5

- El aviso de cálculo ya no añade ni retira una fila al introducir, editar, borrar o deshacer una nota.
- Se mantienen los avisos accesibles y la posibilidad de reintentar en caso de error.
- Compilación y comprobaciones locales, sin GitHub Actions. Sin cambios en reglas de cálculo, SQLite ni copias JSON de formato 3.
- El usuario confirmó que el salto quedó resuelto en Windows.

## Novedades de 2.4.4 para Windows y Mac

- Corregidas las dependencias DOMPurify y Tinypool; Vite actualizado a 8.1.6 y source-map-js a 1.2.2.
- Retirada la herramienta shadcn y sus dependencias indirectas. Se conserva su CSS original 4.18.0 y licencia MIT; el CSS compilado es idéntico al anterior.
- Auditoría npm sin vulnerabilidades detectadas. La alerta Cargo de glib afecta al destino Linux, que no se distribuye en estos instaladores.
- 561 pruebas automatizadas y comprobaciones de código/build. No cambian las reglas de cálculo ni el formato SQLite/JSON 3.
- Instalación y recorrido manual de los instaladores 2.4.4 pendientes del usuario. Windows sin firma de editor; Mac con firma ad hoc, sin Developer ID ni notarización.

## Novedades de Windows 2.4.3

- Comandos de arranque y compilación compatibles con Windows y Mac, sin configuración temporal para Windows.
- Un único motor de evaluación, también en las pruebas: se elimina la referencia matemática TypeScript.
- Pruebas directas de módulos de carga/guardado, grupos y deshacer; retirada la extracción AST de funciones.
- 558 pruebas correctas, TypeScript, lint, formato Rust, Clippy y empaquetado Windows verificados. Instalación manual y nuevo comando en Mac pendientes.
- Sin cambios en reglas de cálculo, datos ni formato SQLite/JSON 3. El instalador de Mac 2.4.2 continúa disponible.

## Novedades de 2.4.2 para Windows y Mac

- Formularios, edición, copias, importación y ordenación de grupos separados por responsabilidad.
- Pruebas de interfaz organizadas por flujos, conservando los casos existentes y las 553 pruebas correctas del mantenimiento.
- Versiones de PDF fijadas y comprobaciones automáticas de GitHub actualizadas.
- Se mantienen los cálculos, Pincel, recuperaciones y el formato JSON/SQLite 3 de 2.4.1. La prueba en Mac 2.4.1 fue confirmada por el usuario.
- Windows 2.4.2: 553 pruebas correctas, TypeScript, lint, formato Rust, Clippy y empaquetado NSIS verificados. Instalación y prueba manual pendientes del usuario. Windows 2.4.1 sigue en su publicación original.

## Novedades de 2.4.1 para Windows y Mac

- Motor de evaluación único en Rust, fuera del hilo principal. Retirados los restos web y la compilación Electron; se conservan sus publicaciones históricas.
- Los alumnos sin notas no cuentan como suspensos en las estadísticas; los ceros explícitos sí cuentan. Sin actividades ni un histórico acreditado se muestra «—».
- En evaluación única se ve un punto en el gráfico; con varias evaluaciones consecutivas se dibuja la evolución. Los periodos pendientes no se convierten en ceros.
- Se mantienen Pincel manual, recuperaciones, R/AP, asistencia por sesiones, PDF, copias automáticas y deshacer.
- 553 pruebas correctas, TypeScript, lint, formato Rust, Clippy, compilación y empaquetado verificados en Mac y Windows. Las pruebas manuales de Windows y Mac 2.4.1 fueron confirmadas por el usuario.

Se conserva el formato JSON/SQLite 3 de 2.3.0. Se admiten copias antiguas. **Mac 2.0.2 y Windows hasta 2.2.1 no pueden abrir las nuevas copias.** Mac 2.4.9 y Windows 2.4.10 están disponibles en sus respectivas publicaciones. Desde Windows 2.4.3 también se retira la referencia TypeScript de las pruebas; no existe un motor alternativo en la aplicación.

Las copias automáticas son opcionales, periódicas y sin cifrar. Elige una carpeta privada, preferiblemente en otro disco. No hay sincronización automática entre equipos. Exporta una copia antes de actualizar y cierra la aplicación.

## Novedades de 2.0.2

- Actualización de seguridad del lector de hojas de cálculo a SheetJS 0.20.3, desde su distribución oficial.
- Excel y PDF se cargan al utilizarlos, aligerando la carga inicial.
- Guardado inmediato optimizado: evita volver a procesar grupos sin cambios y reescribir datos idénticos.
- Cálculos compartidos, formularios separados y más pruebas para facilitar el mantenimiento.
- Conserva las correcciones de medias, ponderaciones, Pincel e instalaciones nuevas sin alumnado de ejemplo incorporadas en 2.0.1.

## Aviso de seguridad de macOS

**Esta aplicación no dispone de una firma Developer ID de Apple ni está notarizada por Apple. Al abrirla por primera vez, macOS puede bloquearla y avisar de que no puede verificar el desarrollador o comprobar si contiene software malicioso.** La firma local utilizada para construirla no equivale a una certificación de Apple.

Consulta las [instrucciones oficiales de Apple](https://support.apple.com/es-es/102445). Si has descargado el archivo de esta página oficial y decides abrirlo, después del primer intento puedes acudir a **Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente**. No es necesario desactivar globalmente las protecciones del Mac.

## Instalar

1. Si ya utilizas Mi Cuaderno, exporta y conserva una copia de tus datos antes de actualizar.
2. En Windows, ejecuta el instalador EXE. En Mac, abre el DMG y arrastra **Mi Cuaderno** a **Aplicaciones**.
3. Abre Mi Cuaderno desde el menú Inicio en Windows o desde Aplicaciones en Mac.

Si vienes de Electron 1.x, conserva su aplicación como respaldo y pasa tus datos exportando e importando una copia. Los cuadernos de ambas aplicaciones son independientes. La versión 2 conserva los datos del antiguo prototipo Tauri.

## Datos y funcionamiento

Los cuadernos se guardan en el dispositivo. Windows y Mac 2.5.0 utilizan SQLite; la copia JSON exportable permite intercambiar datos entre versiones compatibles. Las copias nuevas de formato 3 requieren versiones actualizadas en ambos equipos. Tras migrar, el almacenamiento antiguo se conserva como rescate inicial y deja de actualizarse. Windows y Mac 2.5.0 permiten sincronización cifrada opcional mediante conexión directa con Google Drive, al iniciar y desde el menú. Al salir se avisa de cambios locales pendientes sin iniciar un intercambio. Recibir otro cuaderno requiere revisión explícita. Requiere configurar la cuenta y la frase de cifrado. Ambos sistemas disponen ahora de la versión 2.5.0. La prueba completa de sincronización entre equipos sigue pendiente; también pueden intercambiar copias JSON compatibles. La generación de PDF y el uso del cuaderno sin sincronización siguen siendo locales. El propietario confirma que el registro OAuth de Google está en producción; ya no se requiere una lista de usuarios de prueba. Las políticas de cada centro educativo pueden limitar el acceso y los permisos pueden caducar o revocarse por otras causas. Permite importar alumnado, guardar y restaurar copias y exportar informes PDF.

## Licencia y fuentes

Copyright (C) 2026 Juan Luis Palmés Martín. Software libre bajo **GNU AGPL versión 3 exclusivamente (AGPL-3.0-only)**, sin garantía en los términos de la licencia. Consulta [LICENSE](LICENSE), [COPYRIGHT.md](COPYRIGHT.md) y [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). Las bibliotecas de terceros conservan sus propias licencias.

Este repositorio es el canal público de distribución. **El código completo de cada versión se adjunta a su publicación** en `Mi-Cuaderno-2.5.0-Mac-codigo-fuente.tar.gz` para Mac (publicación 2.5.0) y en `Mi-Cuaderno-2.5.0-Windows-codigo-fuente.tar.gz` para Windows (publicación 2.5.0), con los recursos, scripts, archivos de bloqueo y fuentes de las dependencias incorporadas. Dentro encontrarás `SOURCE_CODE.md` con las instrucciones de compilación y `SOURCE-MANIFEST.json` para identificar los archivos utilizados.

También puedes guardar esas mismas fuentes sin conexión desde **Ayuda → Licencia y código fuente → Guardar código fuente** en la aplicación.

Los archivos `SHA256SUMS-windows.txt` (Windows) y `SHA256SUMS-mac.txt` (Mac) permiten comprobar la integridad de cada distribución. `manifest-windows.json` y `manifest-mac.json` identifican sus respectivos archivos de fuentes y revisiones de base. Los avisos de dependencias de Mac están en [THIRD_PARTY_NOTICES-mac.txt](THIRD_PARTY_NOTICES-mac.txt); los de Windows se conservan en [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Las licencias adjuntas se identifican como LICENSE-AGPL-3.0-windows.txt y LICENSE-AGPL-3.0-mac.txt: el texto coincide, con los finales de línea de cada plataforma.
