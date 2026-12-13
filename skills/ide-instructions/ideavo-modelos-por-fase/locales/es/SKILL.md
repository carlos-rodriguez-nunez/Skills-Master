# Selección de modelos por fase en Ideavo

## Propósito

Reducir el contexto que recibe el modelo de implementación sin perder las decisiones ni las pruebas.

## Cuándo utilizarla

Usa esta pauta para funciones nuevas en proyectos seleccionados, una vez verificado que los proyectos que condicionan su adopción han cerrado el trabajo pendiente y están en producción. Hasta entonces, mantén el DeepSeek autorizado para el trabajo en curso. Tener Astra configurado no autoriza seleccionarlo ni hacer una llamada de prueba.

## Cuándo no utilizarla

No la uses para introducir Astra en un proyecto no seleccionado ni como atajo para promover cambios.

## Información necesaria

Proyecto, estado de producción, alcance, versión de partida y modelo y proveedor autorizados.

## Procedimiento

1. **Plan con DeepSeek.** Abre una tarea en modo Plan para localizar los archivos y símbolos relevantes, identificar restricciones y casos límite, y definir qué pruebas demostrarán que el cambio funciona. No edites el código en esta fase.
2. **Prepara el relevo.** Incluye objetivo, alcance, rama o revisión de partida, archivos y extractos imprescindibles, decisiones pendientes y pruebas. No copies el historial completo ni incluyas secretos o datos privados innecesarios.
3. **Build con GPT 6.3 Astra, solo donde se haya autorizado.** Abre una tarea aparte en modo Build y selecciona manualmente el modelo aprobado. Comprueba el ID y el proveedor en el selector antes de enviar el primer mensaje y al retomar una sesión. Limita la implementación al alcance y ejecuta las pruebas acordadas. Conserva DeepSeek para el trabajo rutinario.

## Validación

Comprueba que el diff corresponda al alcance, registra qué pruebas se ejecutaron y distingue el cambio preparado del integrado o desplegado. El modelo elegido no cambia los permisos ni los pasos de promoción.

## Resultado esperado

Un plan breve, un cambio acotado y resultados de pruebas que se puedan revisar.

## Seguridad

- Dos tareas permiten un relevo limpio. En el mismo chat, cambiar de modelo manualmente no garantiza que se reduzca el historial que recibe el modelo.
- No asumas una asignación automática por modo ni confundas el respaldo entre proveedores con la selección por fase. La entrada y la salida de una misma llamada no se reparten entre dos modelos.
- Si el modelo exacto o el proveedor autorizado no están disponibles, o el coste no está aprobado, detén ese paso y confirma la alternativa. No cambies rutas compartidas ni pruebes una llamada de pago para despejar la duda.

Referencias: [Plan Mode](https://docs.ideavo.ai/docs/features/plan-mode) y [Tasks](https://docs.ideavo.ai/docs/features/tasks).
