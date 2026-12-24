# Modo de trabajo en Ideavo

## Propósito

Fijar cómo se trabaja dentro de Ideavo para que el trabajo no se pierda, no se duplique, no se pise y no acabe en la rama equivocada. Complementa la skill de flujo de ramas y la de proceso de desarrollo; no las sustituye.

## Cuándo utilizarla

- Al abrir trabajo nuevo en un proyecto que se desarrolla dentro de Ideavo.
- Al repartir un encargo grande en bloques y tareas.
- Cuando una sesión se acerca al límite de contexto o se queda sin abrir.
- Antes de subir cambios o de promocionar una entrega.

## Cuándo no utilizarla

- Trabajo que no pasa por Ideavo: repositorios que se editan a mano o con otro editor.
- Decisiones de ramas y entornos ya cubiertas por la skill de flujo de ramas; aquí solo se enlazan.
- Tareas de solo lectura o de investigación, que no generan commits.

## Información necesaria

- Repositorio, rama de trabajo y SHA vigentes.
- Estado de la sesión de Ideavo y del sandbox.
- Comandos de verificación del proyecto (suite de pruebas y comprobación de tipos).
- Autoridad del propietario para promocionar o fusionar.

## Procedimiento

1. Una tarea por bloque de trabajo. Un bloque es una unidad con principio y final: una función, una corrección con su prueba, una migración, un despliegue preparado. La tarea se nombra por el resultado, no por la actividad. Al cerrar el bloque se anota qué quedó hecho, qué se verificó y qué queda abierto. No se mezclan dos bloques en una tarea.
2. Continuidad dentro de la sesión viva. Mientras haya una sesión levantada que sirva, el trabajo continúa dentro de ella. Se abre tarea nueva solo cuando el bloque anterior está cerrado, la sesión murió o el trabajo necesita otro entorno. Cada tarea nueva levanta su propio sandbox, y ahí es donde se atasca la creación de sesión.
3. Compactación al aviso de límite de contexto. Se compacta cuando el sistema avisa, no antes. Antes de compactar se deja escrito en el hilo qué está hecho, qué falta y qué decisiones se tomaron. Si la sesión se compacta en bucle, se reducen las herramientas MCP activas a las necesarias.
4. Cuando el sandbox no levanta sesión. Si la tarea se queda en «Almost ready»: reiniciar el servidor de desarrollo del sandbox, reenviar el encargo con el mismo texto, y si tras dos intentos sigue igual, parar y avisar. No se abre otra tarea para probar.
5. Verificación antes de push. Ejecutar la suite de pruebas y la comprobación de tipos. Verde significa suite completa en verde y tipos sin errores; un fallo conocido y documentado no cuenta como verde. Si algo falla, se arregla o se deja fuera del commit. Se verifica en desarrollo; Preview se reserva para la pasada final.
6. Integración de cada bloque. La rama de trabajo es el tronco donde Ideavo commitea: cada bloque queda integrado ahí al cerrarse, con su verificación hecha, sin abrir una rama por bloque. La rama estable recibe solo entregas cerradas, por fusión desde GitHub con squash, un commit por entrega firmado por GitHub. Preview y producción no reciben commits: avanzan desde la rama estable y apuntan a un SHA congelado.
7. Reglas que evitan los conflictos de cientos de archivos: una sesión viva por repositorio y área; traer la rama de trabajo al empezar cada bloque; bloques cortos; pausar las conversaciones de Ideavo durante la promoción; regenerar los ficheros generados en vez de fusionarlos; separar por directorio los bloques que vayan en paralelo.
8. Push solo a la rama de desarrollo, salvo orden expresa del propietario. Los pull request quedan abiertos y sin fusionar hasta que él lo pida. Producción no se toca sin su OK expreso, con copia previa y vuelta atrás escrita. Ideavo hace autocommit al cerrar sesión y puede empujar a la rama por defecto: comprobar la rama antes de empezar y después de cerrar.
9. Avisos. Al cerrar un bloque: qué se hizo, qué se verificó y qué queda. Cuando algo bloquea: síntoma exacto, lo intentado y la decisión que hace falta. No se avisa de cada paso intermedio.

## Tareas, borradores y Kanban

El proyecto tiene un tablero con cuatro columnas —Borrador, Activas, Listas y Completadas— y un botón de añadir tarea. Una tarea es un bloque de trabajo con su propio sandbox y su propia rama.

- **Cada bloque con sustancia se abre como tarea**, nombrada por el resultado («Buscador global en cabecera»), no por la actividad («arreglos de menú»).
- **Los arreglos de CI y las correcciones rápidas van directos a la rama de desarrollo**, sin tarea: abrir una tarea para cada arreglo pequeño frena sin ganar nada.
- Una tarea, un bloque. No se mezclan dos bloques en la misma tarea.
- La tarea se cierra cuando el bloque está verificado, y al cerrar se anota qué se hizo, qué se verificó y qué queda abierto. Si el trabajo ya estaba hecho, se cierra como Completada; no se borra, porque el borrado no deja rastro.

## Paralelismo

Cada tarea levanta su propio sandbox, y ahí está el límite real: la creación de sesión se atasca cuando hay varias a la vez y el sandbox se queda sin recursos con un bloque pesado.

- **Máximo dos tareas pesadas en paralelo.** No lo limita el número de tarjetas del tablero, lo limita la capacidad del sandbox.
- **Arrancar cada bloque desde la punta de la rama de desarrollo**, no desde donde estaba ayer.
- **Bloques cortos** y **separados por directorio**: dos tareas tocando el mismo fichero es un conflicto garantizado.
- **Regenerar los ficheros generados** (catálogos i18n, tipos derivados, artefactos de build) en vez de fusionarlos.
- **Una sola sesión viva por repositorio y área.**
- **Pausar Ideavo durante una promoción**, para que no entren commits a mitad.

### Lo que va siempre en serie

- **Esquema y migraciones.** Comparten una única secuencia y un único diario; dos ramas que creen migraciones a la vez chocan en el número y en el diario. Una tarea propia, un bloque cada vez.
- **Los ficheros generados compartidos.**
- **El corte y la promoción.**

## Hasta dónde llega el ciclo dentro de Ideavo

**Dentro de Ideavo:** implementación, pruebas, verificación (suite completa y tipos en verde), commit y push a la rama del bloque, y abrir el pull request con su evidencia.

**Al empujar, GitHub dispara por su cuenta los workflows que corren en push.** Ideavo no ejecuta Actions: el push es el disparador.

**En GitHub, con persona delante:** la revisión, la fusión con squash a la rama estable, el corte de release y las migraciones certificadas. Las ramas protegidas y los entornos piden aprobación humana, y así debe quedar.

**El despliegue, fuera de Ideavo:** GESCODI por el panel de Atlas, con copia previa y vuelta atrás escrita; SOS.ong por GitHub Actions a Azure Container Apps, con imagen por digest, certificación de base de datos en Neon y snapshot previo.

**Producción nunca desde Ideavo.** El sandbox no tiene las credenciales de producción y no debe tenerlas.

## Validación

- Cada bloque cerrado tiene su verificación registrada, con el resultado de la suite y de los tipos.
- La rama comprobada antes y después de cada sesión coincide con la rama de trabajo acordada.
- No hay más de una sesión viva por repositorio y área.
- Las entregas llegan a la rama estable por fusión con squash y con un único commit por entrega.

## Resultado esperado

Bloques cerrados y verificados en la rama de trabajo, con la integración documentada y la promoción autorizada entrega por entrega.

## Seguridad

- Nunca se fusiona en la rama estable ni se toca producción sin autorización del propietario.
- Antes de promocionar se pausa Ideavo para que no sigan entrando commits.
- Un fallo de verificación no se oculta ni se pospone con un commit intermedio.
- No se guardan secretos ni credenciales en el hilo de trabajo.

## Criterios de parada

- Dos intentos fallidos de recuperar el sandbox.
- Verificación en rojo que no se resuelve sin cambiar el alcance del bloque.
- Necesidad de tocar producción o de fusionar sin autorización del propietario.
