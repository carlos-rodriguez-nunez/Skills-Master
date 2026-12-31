# Proceso estándar de desarrollo con Ideavo

## Fases, sprints y promoción por lotes (revisión 2026-12-19)

Esta sección sustituye cualquier pauta de este documento que permita cerrar con un smoke parcial, probar hitos de forma iterativa en Preview, publicar cada fase por separado o promover sin la autorización vigente del propietario. No cambia la plataforma de CI, las ramas reales ni las autorizaciones del proyecto.

- Mantén un plan vivo por fases y sprints con dependencias, alcance, PRs y criterios de aceptación. Cada hito debe terminarse y validarse antes de cerrarlo; no cuentes PRs ni commits como funciones entregadas.
Todo cambio se prueba completo, no solo el punto corregido: lo cambiado, sus efectos en lo que depende de él y sus regresiones. Antes de producción se ejecuta además una prueba general de toda la aplicación, recorriendo sus flujos principales de punta a punta, con sus roles y estados de error. El orden es siempre desarrollo y después Preview, con resultado y evidencia por entorno; el agente ejecuta esas pruebas y no se las encarga al propietario.
- El desarrollo no se detiene: mientras quede trabajo autorizado, no se cierra una vuelta sin dejar un turno de desarrollo en marcha. El agente comprueba el avance cada 15 minutos y, si el turno ha terminado o lleva más de 15 minutos sin pasos nuevos y queda trabajo autorizado, lanza el siguiente encargo en ese momento, sin esperar al informe. Informa del avance cada 30 minutos. Si no puede dejar nada en marcha, dice qué lo impide y por qué.
- Desarrolla en Ideavo conforme al flujo de ramas aprobado del proyecto. Conserva la sesión y el modelo elegidos. Los cambios documentales no autorizan tocar entornos, datos ni CI.
- En proyectos trabajados con Ideavo, completa toda la verificación iterativa en desarrollo. Usa la base de datos de desarrollo existente o aprovisiona una aislada cuando haga falta. El 100% significa que TODOS los casos de aceptación definidos para cada hito se han ejecutado y pasan sobre el candidato identificado por SHA exacto en desarrollo. Preview se usa solo para la verificación final completa del candidato ya probado, antes de producción. Esto no significa cobertura universal ni ausencia demostrable de cualquier bug.
- La matriz incluye flujos completos, roles y permisos, estados de error, regresiones y, cuando corresponda, varios usuarios, persistencia e integraciones reales de prueba. CI verde, tests con dobles y smokes parciales son evidencias distintas y no sustituyen esa aceptación. El agente ejecuta las pruebas, no se las encarga al propietario.
- Registra por caso resultado, entorno, SHA, fecha y evidencia. Un caso pendiente, fallido o bloqueado impide cerrar el hito como probado. Corrige en desarrollo y repite allí los casos afectados y sus regresiones. No uses Preview para pruebas iterativas; úsalo solo cuando esté listo el candidato completo para su verificación final. Si falla, vuelve a desarrollo y prepara un nuevo candidato completo antes del siguiente pase final.
- La vuelta del pase final de Preview a `desarrollo` no espera al propietario: se corrige, se repite la prueba en desarrollo y se prepara un candidato completo para el siguiente pase final, informándole de qué falló y qué se corrigió. Solo la promoción a producción requiere su autorización para esa versión y alcance.
- Agrupa una cantidad considerable de PRs terminadas en un lote funcional coherente por dependencias, valor y riesgo, sin inventar un número mínimo. Valida también el conjunto integrado en desarrollo; la suma de pruebas de PRs aisladas no certifica el lote. Tras completar allí toda la verificación, usa Preview para la comprobación final del lote antes de producción.
- Antes de producción, fija PRs, SHA y alcance del lote, comprueba CI del candidato, verificación final completa de Preview, copia restaurable y rollback ensayado. Obtén la autorización de promoción exigida para esa versión y entorno. Nunca saltes Preview ni interpretes esta guía como permiso para mergear o desplegar.
- Informa separando código escrito, verificación en desarrollo, CI, aceptación final de Preview y producción. Actualiza el plan con lo entregado y lo pendiente, sin porcentajes no medidos. Tras una promoción autorizada, solo verificación operativa mínima en producción, nunca QA funcional allí.

### Carga en todos los proyectos

El archivo de arranque del proyecto (AGENTS.md o equivalente nativo de Ideavo) debe enlazar proceso-estandar-desarrollo-ideavo, desarrollo-ideavo-opencode, ideavo-instructions-setup y paso-a-produccion-ideavo desde un SHA revisado de Skills-Master. Registra versión, rutas y evidencia de lectura al inicio. Un enlace al catálogo, una copia antigua o un PR abierto no demuestran carga efectiva. Mantén inventario por proyecto con rama real, pin, ruta de arranque y estado: propuesto, fusionado o carga comprobada. Revisa deriva y conflictos antes de actualizar el pin; conserva los límites particulares del propietario.

El paso a producción sigue paso-a-produccion-ideavo en su orden: verificación, pruebas rutinarias en producción y configuración de las funciones y opciones nuevas. El plan vivo del proyecto mantiene esa sección con su estado y su evidencia.



## Propósito

Entregar fases y sprints con trazabilidad desde la petición hasta la verificación iterativa completa en desarrollo y la verificación final en Preview antes de la promoción autorizada por lotes. Compilar no acredita funcionamiento.

## Cuándo utilizarla

Cualquier proyecto desarrollado con Ideavo, nuevo o existente, incluidas correcciones, seguimiento y preparación de releases.

## Cuándo no utilizarla

Investigación sin implementación ni ruta de release. Si una instrucción vigente del propietario entra en conflicto, documentar el conflicto y detener la acción afectada.

## Información necesaria

Plan vivo, repositorio, rama de desarrollo e integración reales, protecciones, CI autorizado, Preview aislada y límites de autonomía. No asumir que todas las aplicaciones usan las mismas ramas o plataforma.

## Procedimiento

1. Inventariar alcance, dependencias y aceptación por fases/sprints en docs/project o ruta equivalente.
2. Desarrollar en la sesión y modelo autorizados de Ideavo. Antes de cada prompt verificar rama, SHA, árbol y efecto del autosave. Guardar avances mediante commits y pushes en la rama autorizada; no alterar cambios ajenos.
3. Revisar el diff, secretos, tests y migraciones. Ejecutar gates apropiados al riesgo en el cómputo autorizado por el proyecto, sobre el SHA candidato, sin activar nuevos pipelines.
4. Preparar PR y obtener la aceptación exigida antes de merge o promoción. El documento no sustituye al propietario.
5. Ejecutar toda la matriz del hito y del lote integrado en desarrollo, con la base existente o una base aislada aprovisionada si hace falta. Usa Preview solo para la verificación final completa del candidato ya probado. Un bloqueo externo queda como pendiente, nunca como aprobado.
6. Fijar lote, versión, SHA y PRs; comprobar backup con checksum y restauración aislada ensayada, plan de recuperación de aplicación y datos y autorización de destino. Migraciones versionadas y ensayadas desde cero y desde esquema anterior; no improvisar SQL ni confundir rollback de imagen con rollback de datos.
7. Promover solo la versión y entorno autorizados mediante el pipeline aprobado. Si cambia el SHA tras autosave o autocommit, repetir los gates afectados antes de promover. Avisar de apertura y cierre de la ventana.
8. Verificar operativamente el despliegue, registrar evidencia y cerrar recursos temporales autorizados. Actualizar plan, estado, riesgos y siguiente hito sin borrar historia.

## Validación

- Diff revisado, sin secretos ni cambios ajenos; CI del SHA exacto y pruebas apropiadas pasan.
- Todos los casos de aceptación del hito y del lote integrado pasan en desarrollo con evidencia; el candidato completo tiene además su verificación final en Preview antes de producción.
- Promoción y destino autorizados; backup restaurable y rollback ensayado.
- Estado separado de código, verificación en desarrollo, CI, verificación final de Preview y producción; sin porcentajes inventados.
- Fuentes cargadas por proyecto comprobadas, no asumidas por enlaces o PRs.

## Resultado esperado

Hitos terminados y probados en desarrollo, agrupados en entregas coherentes. Cada entrega pasa por una verificación final completa en Preview antes de producción. Producción solo tras su autorización; cualquier pendiente queda visible y no se llama terminado.

## Seguridad

La skill es procedimiento, no autorización. No concede permisos para mergear PRs, desplegar, tocar servidores, secretos, datos, variables de producción, pagos o comunicaciones a terceros. Aplicar los límites del propietario por proyecto, PR, versión y entorno; no deducirlos de otro proyecto ni de un PR anterior. Secretos solo en el gestor autorizado, nunca en chat, logs o archivos versionados. Sin datos reales de producción para QA ni efectos externos reales durante pruebas.

## Compatibilidad con otras propuestas

La guía desarrollo-ideavo-opencode complementa los detalles técnicos y ideavo-instructions-setup cubre el archivo de arranque. Las propuestas abiertas de CI, ramas o una nueva entrada desarrollo-ideavo no se consideran integradas por este cambio. Reconciliarlas por separado sin cambiar CI, infraestructura ni permisos como efecto de esta revisión. El pin de cada proyecto se actualiza con revisión propia; fusionar esta guía no instala automáticamente sus cambios en las aplicaciones.
