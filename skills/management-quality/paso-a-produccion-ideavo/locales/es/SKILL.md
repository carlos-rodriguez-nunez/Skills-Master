# Paso a producción desde Ideavo

## Propósito

Definir el paso a producción de una versión desarrollada en Ideavo en tres fases obligatorias y en este orden: verificación, pruebas rutinarias en producción y configuración de las funcionalidades y opciones nuevas. El desarrollo y la verificación completa en Preview ya están cerrados según proceso-estandar-desarrollo-ideavo; esta skill cubre desde la autorización de promoción hasta que producción queda configurada, comprobada y documentada.

## Cuándo utilizarla

- Una versión ha terminado su verificación en Preview y el propietario autoriza su promoción a producción.
- Hay que desplegar en producción, comprobar que el servicio funciona o configurar funciones y opciones nuevas ya desplegadas.
- Se prepara el runbook de producción de un proyecto nuevo o se revisa el de uno existente.

## Cuándo no utilizarla

- Queda desarrollo, verificación en desarrollo o aceptación en Preview pendiente: eso pertenece a proceso-estandar-desarrollo-ideavo.
- No hay propietario con autoridad para autorizar la promoción, la ventana o el gasto.
- Se pretende usar producción como entorno de pruebas funcionales o para corregir código en caliente.

## Información necesaria

- Versión, lote de PRs, SHA exacto candidato y alcance autorizado.
- Resultado de la verificación completa en Preview, con evidencia por caso.
- CI del SHA candidato, migraciones versionadas y ensayadas, copia de seguridad con checksum y restauración aislada probada, y plan de reversión.
- Inventario de funciones y opciones nuevas que hay que configurar en producción, con quién responde de cada una.
- Acceso al panel de producción y al gestor de secretos autorizado. Nunca credenciales por chat, correo ni repositorio.

## Procedimiento

Las tres fases van en este orden. Ninguna se solapa con la siguiente: no se configura nada mientras la verificación no esté cerrada, y no se da por terminado el paso hasta que la configuración esté completa y probada.

### Fase 1. Verificación antes de abrir producción

1. Fija versión, lote, PRs, SHA y alcance, y confirma que la autorización del propietario cubre exactamente esa versión y ese entorno. Una autorización anterior no sirve para otra versión.
2. Comprueba sobre el SHA exacto: CI en verde, verificación completa en Preview aprobada y sin casos pendientes, diff revisado sin secretos ni cambios ajenos.
3. Revisa migraciones: versionadas, ensayadas desde cero y desde el esquema anterior, con orden conocido y sin SQL improvisado.
4. Confirma copia de seguridad con checksum, restauración aislada ensayada y plan de reversión de aplicación y de datos. Reversión de imagen no es reversión de datos.
5. Revisa la configuración de entorno que debe existir antes de desplegar: variables, secretos y credenciales reales cargadas desde el panel, dominios, certificados, correo saliente y observabilidad. Nada de esto vive en el código.
6. Comprueba que las funciones nuevas llegan con su interruptor o bandera en el estado previsto, que los datos semilla no viajan a producción y que producción solo contendrá datos reales.
7. Registra la decisión de avanzar, detener o avanzar con condiciones, con sus riesgos aceptados y responsables. Si algún punto falla, se detiene la promoción y se vuelve a desarrollo.

### Fase 2. Pruebas rutinarias en producción

Se ejecutan tras cada despliegue y con la periodicidad que fije el runbook del proyecto; por defecto, a las 24 horas del despliegue y después semanalmente. Son comprobaciones operativas y de humo, no una campaña de QA funcional.

1. Verifica el despliegue: versión y SHA desplegados coinciden con el candidato, arranque correcto, migraciones aplicadas y recursos temporales limpios.
2. Comprueba salud del servicio: disponibilidad, tiempos de respuesta, errores en logs y en el sistema de errores, trabajos en cola, tareas programadas y consumo de recursos.
3. Recorre las rutas críticas de humo con cuentas o datos propios del proyecto: acceso, alta o consulta principal, cobro y correo cuando existan. Sin datos de clientes reales y sin operaciones destructivas.
4. Si hay pagos reales, un cobro de prueba solo con autorización expresa del propietario, importe mínimo y devolución prevista.
5. Revisa correo saliente y entregabilidad, certificados y caducidades, copias de seguridad del día y alertas activas.
6. Comprueba el acceso por rol sin autologin ni atajos de desarrollo, y confirma que no quedan usuarios de prueba, banderas de depuración ni datos semilla.
7. Registra cada comprobación con fecha, SHA, entorno, resultado y evidencia. Una comprobación fallida abre incidencia, detiene nuevos cambios en producción y vuelve a desarrollo; se repite la fase completa tras la corrección.

### Fase 3. Configuración de las funcionalidades y opciones nuevas

1. Parte del inventario de la versión: cada función nueva y cada opción configurable, con quién responde de ella y qué valor debe tener en producción.
2. Configura desde el panel de producción, nunca en código ni por SQL manual: credenciales y cuentas reales de proveedores, remitentes y buzones, catálogos, precios, plantillas, roles y permisos, textos legales, integraciones y verificación de negocio cuando la exija el proveedor.
3. Mantén las credenciales de prueba en desarrollo y Preview y las reales solo en producción. La configuración real no se versiona ni se copia desde un entorno de pruebas.
4. Activa cada función cuando esté completa y probada: nada a medias ni visible sin poder usarse. Si una función no puede quedar completa, se deja apagada y se dice.
5. Verifica cada punto configurado con evidencia: valor aplicado, quién lo aplicó, cuándo y comprobación de que el efecto es el esperado.
6. Actualiza el runbook del proyecto y el plan vivo con lo configurado, lo que queda pendiente, quién lo posee y la fecha. Sin porcentajes no medidos.

### Anidado y actualización en Ideavo

- El archivo de arranque del proyecto (AGENTS.md o el equivalente nativo de Ideavo) enlaza esta skill junto a proceso-estandar-desarrollo-ideavo y desarrollo-ideavo-opencode, desde un SHA revisado de Skills-Master. Un enlace al catálogo, una copia antigua o un PR abierto no demuestran carga efectiva.
- El plan vivo del proyecto en Ideavo mantiene una sección de producción con las tres fases, su estado y su evidencia, para que la sesión pueda continuar desde el plan sin depender del historial de la conversación.
- Mantén el inventario por proyecto con rama real, pin, ruta de arranque y estado de carga. Cuando esta skill cambie, actualiza el pin y el runbook de producción del proyecto con revisión propia; fusionar aquí no instala el cambio en las aplicaciones.

## Validación

- Promoción autorizada para esa versión, alcance y entorno, con la autorización registrada.
- CI del SHA exacto en verde, Preview aprobada sin casos pendientes, migraciones ensayadas, copia restaurable y reversión probada.
- Comprobaciones rutinarias ejecutadas y registradas con fecha, SHA y evidencia, sin fallos abiertos.
- Inventario de configuración cerrado: cada función nueva configurada y verificada, o apagada y declarada.
- Runbook y plan vivo actualizados; sin datos semilla, usuarios de prueba ni secretos fuera del gestor autorizado.

## Resultado esperado

Producción con la versión autorizada, funcionando y comprobada, las funciones y opciones nuevas configuradas y verificadas, y el proyecto documentado para que otra persona pueda operarlo y continuar sin preguntar.

## Seguridad

Esta skill es procedimiento, no autorización: no concede permiso para desplegar, mergear, tocar servidores, secretos, datos, variables de producción, pagos ni comunicaciones a terceros. Aplica los límites del propietario por proyecto, versión y entorno, y no los deduzcas de otro proyecto ni de una promoción anterior. Secretos solo en el gestor autorizado, nunca en chat, logs, correo ni archivos versionados. Sin datos reales de producción en desarrollo o Preview, y sin datos de clientes en la evidencia de las pruebas. Cualquier operación destructiva o irreversible exige autorización explícita, copia recuperable y plan de reversión.
