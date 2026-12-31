# Flujo de ramas en Ideavo

## Propósito

Mantener un flujo de ramas predecible: el sandbox de Ideavo carga la rama de trabajo `desarrollo` en los proyectos que adoptan este flujo, el entorno de preview carga la rama `preview` y producción carga la rama `production`.

## Regla de ramas

- El trabajo se hace en `desarrollo` (o en ramas de feature que se fusionan en `desarrollo`). Completa allí toda la verificación iterativa, usando la base de datos de desarrollo existente o aprovisionando una aislada cuando haga falta.
- Promoción: `desarrollo` - `preview` - `production`, siempre por PR.
- Preview se despliega desde la rama `preview`, con su CI/CD y sus migraciones en el hosting (Atlas/OpenShip), solo cuando el candidato ya haya pasado todas las comprobaciones en desarrollo. Se usa para la verificación final completa antes de producción, no para pruebas iterativas ni por hito.
- Si falla la verificación final en Preview, vuelve con las correcciones a `desarrollo`, completa allí las pruebas y vuelve a Preview solo cuando haya un candidato completo listo para el siguiente pase final.
- `production` solo recibe lo ya validado en Preview, con la autorización del propietario del proyecto para esa versión.
- `master` no es un paso obligatorio de esta cadena. Si existe, se conserva; no se sobrescribe ni se borra sin OK explícito.
- Si `desarrollo` no existe, identifica la base vigente (`main`, `master` u otra) y prepara su creación desde el SHA acordado, solo con autoridad para cambiar ramas. No asumir que `master` contiene todo el trabajo.

## Autonomía del circuito

El circuito no espera al propietario en cada vuelta: la única parada que necesita su autorización es la promoción a `production`.

- Se implementa y se prueba en `desarrollo` hasta que el alcance esté terminado; no se promociona trabajo a medias.
- Cuando toca promocionar a `preview` según la regla vigente del proyecto, se prueba allí sobre el SHA exacto del candidato.
- Si aparece un fallo en Preview, se corrige volviendo a `desarrollo`, se repite la prueba y se promociona otra vez por el mismo circuito, sin esperar respuesta. El propietario recibe el informe de qué falló, qué se corrigió y en qué SHA, y el trabajo continúa.
- Si el fallo de Preview necesita una decisión del propietario (alcance, comportamiento esperado, coste o permisos), se le pregunta solo por esa decisión y se sigue con lo que no dependa de ella.
- `production` no se toca sin su autorización para esa versión y ese alcance.

## Comprobar antes de promover

- Rama configurada, SHA desplegado y último deploy de cada entorno, en vivo en Atlas.
- Evidencia de que la matriz completa de pruebas pasa en desarrollo, con su base existente o aislada aprovisionada; Preview queda para el pase final completo del candidato antes de producción.
- Ledger de migraciones pendientes y copia de la base de datos del entorno (ver `openship-project-environments`).
- El despliegue automático de un entorno solo apunta a su rama estable (`preview` o `production`), nunca a una rama de trabajo.
- Un documento del repositorio no concede autorización de despliegue.

## Ramas de historia disjunta

No presupongas historias disjuntas por usar Ideavo. Comprueba primero `git merge-base` entre las ramas exactas y conserva sus SHA. Una fecha antigua no prueba que el contenido esté integrado ni que una rama sea obsoleta.

1. Compara commits y contenido con `git log` y `git diff`; revisa también cambios sin publicar antes de mover trabajo.
2. Si hay ancestro común, usa el flujo normal de PR e integración con sus verificaciones.
3. Si no hay ancestro común, inventaría los cambios únicos y prepara una aplicación revisada de esos cambios a `desarrollo`. No fuerces historias no relacionadas ni pierdas trabajo para hacer pasar el merge.
4. Solo propón una rama como obsoleta tras comprobar que su trabajo está integrado, sustituido o descartado expresamente. Propón cualquier borrado con nombre, SHA, fecha, motivo y comprobación de cobertura, y espera aprobación.

## Cuándo utilizarla

- Al crear, promover, integrar o limpiar ramas en un proyecto Ideavo cuya rama de trabajo es `desarrollo`.

## Cuándo no utilizarla

- Repos sin despliegue por ramas o proyectos que no siguen el flujo desarrollo - preview - production.

## Información necesaria

- URL del repo, ramas existentes (`git ls-remote`) y qué rama carga cada entorno.

## Procedimiento

1. Clona o actualiza el repo, comprueba el refspec real y recupera las referencias necesarias. No presupongas que solo se descarga `master`.
2. Verifica el estado con evidencia: `git ls-remote`, `git log --oneline`.
3. Aplica la regla de ramas y completa todas las pruebas iterativas en desarrollo, con una base de desarrollo existente o aislada aprovisionada si hace falta; trata historias disjuntas solo si la comprobación confirma que lo son. Usa Preview solo para la verificación final completa del candidato antes de producción.
4. Push solo de las ramas autorizadas.

## Validación

- `git ls-remote` muestra `desarrollo` al día con el trabajo integrado.
- La matriz de aceptación pasa en desarrollo y el candidato completo tiene su verificación final en Preview antes de producción.
- Ningún trabajo vigente se pierde; las obsoletas quedan listadas para decisión.

## Resultado esperado

Flujo desarrollo - preview - production, con toda la verificación iterativa en desarrollo y Preview reservado para la verificación final completa antes de producción, sin ramas ambiguas.

## Seguridad

Nivel de riesgo: **medium**. Nada de force-push a `master` ni borrados sin aprobación.
