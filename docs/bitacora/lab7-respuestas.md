# Laboratorio 7 · Respuestas · E008

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

Documento de trabajo con respuestas, evidencias y comprobaciones del Lab 7.

## Índice

1. [Parte B · C01 · Más sesiones no es más rendimiento](#parte-b--c01--más-sesiones-no-es-más-rendimiento)
   - [Preguntas tipo examen](#preguntas-tipo-examen)
2. [Parte C · C03 · Literales y análisis completos](#parte-c--c03--literales-y-análisis-completos)
3. [Parte C · C04 · El informe que se desborda a TEMP](#parte-c--c04--el-informe-que-se-desborda-a-temp)
   - [Preguntas tipo examen](#preguntas-tipo-examen-1)
4. [Parte D · C07 · EXPLAIN PLAN frente al plan real](#parte-d--c07--explain-plan-frente-al-plan-real)
5. [Parte D · C08 · E-Rows frente a A-Rows](#parte-d--c08--e-rows-frente-a-a-rows)
   - [Preguntas tipo examen](#preguntas-tipo-examen-2)
6. [Parte E · C12 · Estadísticas obsoletas](#parte-e--c12--estadísticas-obsoletas)
7. [Parte E · C13 · El ciclo de estadísticas con red](#parte-e--c13--el-ciclo-de-estadísticas-con-red)
8. [Parte E · C14 · El índice invisible](#parte-e--c14--el-índice-invisible)
   - [Preguntas tipo examen](#preguntas-tipo-examen-3)
9. [Parte F · C17 · INC-604 con AWR, ASH y ADDM](#parte-f--c17--inc-604-con-awr-ash-y-addm)
10. [Parte F · C18 · SQL Plan Management](#parte-f--c18--sql-plan-management)
    - [Preguntas tipo examen](#preguntas-tipo-examen-4)
11. [Parte G · Incidente 1 · INC-605](#parte-g--incidente-1--inc-605)
12. [Parte G · Incidente 2 · INC-607](#parte-g--incidente-2--inc-607)
13. [Parte G · Incidente 3 · INC-609](#parte-g--incidente-3--inc-609)
    - [Preguntas tipo examen](#preguntas-tipo-examen-5)
14. [Parte H · Reflexión](#parte-h--reflexión)
    - [Preguntas tipo examen · S1–S20](#preguntas-tipo-examen--s1s20)

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?

Recomiendo 2 sesiones para esta carga, porque la instancia tiene CPU_COUNT = 2. Con 1, 2 y 8 sesiones medí:

| Sesiones | Llamadas/s | p95 (ms) |
|---:|---:|---:|
| 1 | 3.3 | 356.1 |
| 2 | 7.2 | 359 |
| 8 | 6.0 | 1933 |

Con 8 sesiones el throughput no se multiplica por 8: es menor que con 2 y el p95 sube mucho. Las 2 sesiones dan un throughput parecido o mayor con mucha menos latencia ([entender](lab7/evidencia/casos/20261206T171310Z_C01_entender.txt), [solución y p95 de validar](lab7/evidencia/casos/20261206T171401Z_C01_solucionar.txt), [capacidad](lab7/evidencia/casos/20261206T171312Z_C01_diagnosticar.txt), [validar](lab7/evidencia/casos/20261206T171737Z_C01_validar.txt)).

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

Domina `resmgr:cpu quantum`: las sesiones esperan su turno de CPU, limitado por Oracle Free a 2 CPU; no es simplemente esperar a que “se liberen recursos”. Con 8 sesiones, AAS fue 8 frente a CPU_COUNT = 2, y 239 de 336 muestras que serian el 71.1 % estaban esperando ese evento ([diagnosticar](lab7/evidencia/casos/20261206T171312Z_C01_diagnosticar.txt)).

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

Usando X = llamadas/s y R = latencia media en segundos:
- 1 sesión: 3.3 × 0.2868 = 0.95 ≈ 1
- 2 sesiones: 7.2 × 0.2726 = 1.96 ≈ 2 
- 8 sesiones: 6.0 × 1.2841 = 7.70 ≈ 8

Los productos se aproximan a las sesiones de cada tanda, así que las medidas concuerdan aproximadamente con la ley de Little ([observar](lab7/evidencia/casos/20261206T172141Z_C01_observar.txt)).

### PREGUNTAS TIPO EXAMEN

#### B1. Concurrencia y saturación de CPU

Un servidor con `CPU_COUNT = 2` muestra en hora punta 7,8 sesiones activas medias, y el 74 % de las muestras de ASH están en `resmgr:cpu quantum`. El equipo de la aplicación propone subir el pool de 8 a 16 conexiones. ¿Qué es lo más probable?

- A. El throughput se duplicará.
- B. El throughput apenas cambiará y la latencia de cada llamada aumentará.
- C. Desaparecerán las esperas de `resmgr:cpu quantum`.
- D. Bajará el DB time total.

**Respuesta correcta: B**

#### B2. Concepto de DB time

¿Qué afirmación sobre DB time es correcta?

- A. Incluye el tiempo que las sesiones pasan en esperas ociosas (`SQL*Net message from client`).
- B. Es el tiempo de CPU más el tiempo de espera no ociosa de las sesiones de primer plano.
- C. No puede ser mayor que el tiempo de reloj transcurrido.
- D. Solo cuenta el trabajo de los procesos en segundo plano.

**Respuesta correcta: B**

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).

Para 5 000 llamadas de consulta de clientes (con literales), el 85 % del tiempo total (5 420 ms de 6 380 ms) se gastó en análisis completo (hard parse). Al aplicar `CURSOR_SHARING = FORCE` como parche de emergencia mientras la aplicación no se puede modificar hasta el próximo despliegue, Oracle sustituye el literal por `:"SYS_B_0"`, reduciendo el tiempo a 620 ms y los hard parses de 5 047 a 22. Alivia enormemente la carga, pero sigue tardando el doble que la cura definitiva con variables de enlace (`BIND`: 290 ms y 32 hard parses) por el sobrecoste de reescribir cada consulta:

| Modo | Llamadas | Hard Parses | Tiempo Total (ms) | ms / ficha |
| :--- | ---: | ---: | ---: | ---: |
| **LITERAL** | 5 000 | 5 047 | 6 380 | 1.276 |
| **FORCE** | 5 000 | 22 | 620 | 0.124 |
| **BIND** | 5 000 | 32 | 290 | 0.058 |

([entender](lab7/evidencia/casos/20261206T180710Z_C03_entender.txt), [diagnosticar](lab7/evidencia/casos/20261206T181205Z_C03_diagnosticar.txt), [solucionar](lab7/evidencia/casos/20261206T181458Z_C03_solucionar.txt), [observar](lab7/evidencia/casos/20261206T181702Z_C03_observar.txt)).

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

`FORCE` es un parche de emergencia (por sesión, servicio o PDB) para cuando la aplicación no se puede cambiar inmediatamente. No es la solución porque reemplaza *todos* los literales indiscriminadamente, incluyendo aquellos que dan información clave de selectividad al optimizador, además de mantener el sobrecoste de reescritura. La cura real son las variables de enlace en el código. El DBA en `V$SQL` lo delata al encontrar cientos de `SQL_ID` distintos ejecutados 1 sola vez (808 cursores en la Shared Pool) compartiendo exactamente la misma `FORCE_MATCHING_SIGNATURE` (`14573098645096361820`) ([diagnosticar](lab7/evidencia/casos/20261206T181205Z_C03_diagnosticar.txt), [observar](lab7/evidencia/casos/20261206T181702Z_C03_observar.txt)).

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?

Antes (LEGADO), con el disparador activo, el informe de 1 000 000 filas tardó 3,950 ms, con pasada `1 PASS` y 5,456 bloques de TEMP escritos/leídos (~42.6 MB). Después (AUTO_COMPLETO), sin el disparador, tardó 1,600 ms, con pasada `OPTIMAL` (en memoria) y 0 bloques de TEMP. El disparador de logon interceptaba la conexión y obligaba a usarse en modo manual configurado para usar solo 1 MB (`sort_area_size = 1048576`) cuando la ordenación necesitaba ~48 MB; por eso se desbordaba masivamente a TEMP y duraba más ([provocar](lab7/evidencia/casos/20261206T185324Z_C04_provocar.txt), [diagnosticar](lab7/evidencia/casos/20261206T185850Z_C04_diagnosticar.txt), [solucionar](lab7/evidencia/casos/20261206T190714Z_C04_solucionar.txt)).

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

Porque encontramos que tanto la solución del disparador como de mejorar la consulta son complementarias: no necesitamos todas las líneas sino las 100 primeras, por eso es la solución más adecuada. El informe completo requiere ordenar 1 000 000 filas (~48 MB óptimo), mientras que el informe con `TOP 100` utiliza un operador `SORT ORDER BY STOPKEY` que mantiene en memoria únicamente los 100 registros solicitados mediante un heap de tamaño fijo, requiriendo mínimos KB, 0 bloques de TEMP y reduciendo el tiempo a 210 ms ([solucionar](lab7/evidencia/casos/20261206T190714Z_C04_solucionar.txt), [observar](lab7/evidencia/casos/20261206T191032Z_C04_observar.txt)).

### PREGUNTAS TIPO EXAMEN

#### C1. Variables de enlace y FORCE_MATCHING_SIGNATURE

V$SQL tiene miles de sentencias con la misma `FORCE_MATCHING_SIGNATURE`, cada una ejecutada una sola vez. ¿Cuál es la solución definitiva?

- A. Aumentar `SHARED_POOL_SIZE`.
- B. Fijar `CURSOR_SHARING = FORCE` en el SPFILE para siempre.
- C. Modificar la aplicación para que use variables de enlace.
- D. Vaciar la shared pool cada hora.

**Respuesta correcta: C**

#### C2. V$SQL_WORKAREA y TEMP

En `V$SQL_WORKAREA`, la ordenación de un informe tiene `LAST_EXECUTION = "1 PASS"`. ¿Qué significa?

- A. La ordenación se hizo entera en memoria.
- B. Los datos se escribieron en TEMP y se leyeron una vez para terminar.
- C. La ordenación falló por falta de TEMP.
- D. La ordenación tuvo que leer TEMP varias veces.

**Respuesta correcta: B**

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.

Predicado en el plan real: `filter(TO_NUMBER("CODIGO_POSTAL")=:B1)`. Sale porque la columna `CODIGO_POSTAL` en `T6.PEDIDO` está definida como texto (VARCHAR2), pero la aplicación pasa la variable de enlace como tipo `NUMBER`. Para comparar ambos, Oracle aplica implícitamente la función `TO_NUMBER` sobre la **columna**, lo que invalida el índice `IX_T6_PED_CP` e inhabilita su uso, provocando un escaneo completo de tabla (`TABLE ACCESS FULL`) ([diagnosticar](lab7/evidencia/casos/20261206T193315Z_C07_diagnosticar.txt)).

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

- **V1:** 5,230 lecturas por ejecución (`GETS_EJEC`) y un p95 de latencia de 122.5 ms (con `TABLE ACCESS FULL`).
- **V2:** 95 lecturas por ejecución y un p95 de 1.3 ms (usando `INDEX RANGE SCAN`).
`EXPLAIN PLAN` no lo vio porque es una herramienta de predicción estática: no ejecuta la sentencia, no aplica *bind peeking* en ejecución y desconoce el tipo de dato real que envía la aplicación (tratando el parámetro genéricamente), por lo que asume tipos compatibles y predice erróneamente un índice que luego en caliente no se puede usar ([entender](lab7/evidencia/casos/20261206T193042Z_C07_entender.txt), [diagnosticar](lab7/evidencia/casos/20261206T193315Z_C07_diagnosticar.txt), [validar](lab7/evidencia/casos/20261206T193632Z_C07_validar.txt), [observar](lab7/evidencia/casos/20261206T193701Z_C07_observar.txt)).

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

- **Antes (sin grupo de columnas):** Estimación (E-Rows) de 3 clientes frente a 56 filas reales (A-Rows).
- **Después (con grupo de columnas):** Estimación (E-Rows) de 50 clientes frente a 56 filas reales (A-Rows).

Se separan por primera vez en la línea 3 (`TABLE ACCESS BY INDEX ROWID BATCHED CLIENTE`), donde se aplica el filtro de comunidad sobre el resultado del índice de ciudad ([diagnosticar](lab7/evidencia/casos/20261206T194649Z_C08_diagnosticar.txt), [validar](lab7/evidencia/casos/20261206T195020Z_C08_validar.txt)).

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

Porque asume que las columnas (`CIUDAD` y `COMUNIDAD`) son independientes entre sí y multiplica sus selectividades individuales, ignorando que están correlacionadas (una ciudad pertenece a una comunidad concreta, por lo que al filtrar por ambas el número real de clientes es 56). Al no saber que están correlacionadas, el optimizador subestimaba drásticamente. La solución fue crear estadísticas extendidas para el grupo de columnas `(CIUDAD, COMUNIDAD)` ([entender](lab7/evidencia/casos/20261206T194203Z_C08_entender.txt), [observar](lab7/evidencia/casos/20261206T195125Z_C08_observar.txt)).


### PREGUNTAS TIPO EXAMEN

#### D1. Conversión implícita de tipos de datos e índices

EXPLAIN PLAN muestra INDEX RANGE SCAN, pero DISPLAY_CURSOR de la misma consulta muestra TABLE ACCESS FULL con `filter(TO_NUMBER("CODIGO_POSTAL")=:B1)`. ¿Cuál es la causa más probable?

- A. Estadísticas obsoletas en la tabla.
- B. La aplicación pasa un NUMBER contra una columna VARCHAR2 y Oracle convierte la columna.
- C. El índice está UNUSABLE.
- D. OPTIMIZER_MODE vale ALL_ROWS.

**Respuesta correcta: B**

#### D2. Estadísticas reales de ejecución y DISPLAY_CURSOR

¿Qué dos acciones permiten ver las filas reales (A-Rows) de cada línea del plan? (Elige dos.)

- A. Ejecutar la consulta con la sugerencia `GATHER_PLAN_STATISTICS`.
- B. Usar `DISPLAY_CURSOR` con el formato `ALLSTATS LAST`.
- C. Ejecutar `EXPLAIN PLAN FOR` antes de la consulta.
- D. Usar `DBMS_XPLAN.DISPLAY` sobre PLAN_TABLE.

**Respuestas correctas: A y B**


## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.

| Métrica / Parámetro | Antes (Obsoletas / `STALE`) | Después (Actualizadas) |
| :--- | :--- | :--- |
| **Filas según estadísticas (E-Rows)** | 100 | 200,100 |
| **Filas reales (A-Rows)** | 200,100 | 200,100 |
| **Método de unión** | `NESTED LOOPS` | `HASH JOIN` |
| **Lecturas lógicas (Buffers)** | 212,407 | 5,923 |

Con estadísticas obsoletas, el optimizador estimaba 100 filas y eligió un `NESTED LOOPS` con 200,000 visitas a la tabla y al índice, elevando las lecturas a 212,407. Al actualizar estadísticas (`STALE = NO`), el optimizador vio 200,100 filas reales, cambió a `HASH JOIN` y redujo las lecturas a 5,923 ([entender](lab7/evidencia/casos/20261206T200330Z_C12_entender.txt), [diagnosticar](lab7/evidencia/casos/20261206T200419Z_C12_diagnosticar.txt), [solucionar](lab7/evidencia/casos/20261206T200609Z_C12_solucionar.txt), [validar](lab7/evidencia/casos/20261206T200641Z_C12_validar.txt)).

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

La tarea automática de Oracle (`auto optimizer stats collection`) se ejecuta en las ventanas de mantenimiento nocturnas (por ejemplo, de madrugada), por lo que si la carga de 200,000 filas se produce durante la noche y el informe de conversión se ejecuta a primera hora de la mañana, la tarea automática llega tarde y encuentra las estadísticas obsoletas (`STALE = YES`). El encargado de recoger las estadísticas debe ser **el propio proceso de carga (script ETL)** ejecutando `DBMS_STATS.GATHER_TABLE_STATS` **al terminar la carga de datos** ([observar](lab7/evidencia/casos/20261206T200713Z_C12_observar.txt)).

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.

| Fase del Ciclo | Acción / Procedimiento | Vista de Comprobación |
| :--- | :--- | :--- |
| **1. Pendientes** | Fijar `PUBLISH = FALSE` y recoger estadísticas. No afectan a producción. | `DBA_TAB_PENDING_STATS` |
| **2. Probar** | Activar `optimizer_use_pending_statistics = TRUE` en la sesión y comprobar plan (`EXPLAIN PLAN`). | `PLAN_TABLE` / `DBMS_XPLAN` |
| **3. Publicar** | Si el plan es correcto, publicarlas con `PUBLISH_PENDING_STATS` y restaurar `PUBLISH = TRUE`. | `DBA_TAB_STATISTICS` (`STALE = NO`) |
| **4. Restaurar** | Revertir cambios si empeoran el rendimiento usando `RESTORE_TABLE_STATS`. | `DBA_TAB_STATS_HISTORY` |
| **5. Bloquear** | Bloquear estadísticas de la tabla con `LOCK_TABLE_STATS` para protegerla de tareas automáticas. | `DBA_TAB_STATISTICS` (`STATT = ALL`) |

([solucionar](lab7/evidencia/casos/20261206T201457Z_C13_solucionar.txt), [observar](lab7/evidencia/casos/20261206T201556Z_C13_observar.txt)).

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

Al intentar recoger estadísticas sobre una tabla bloqueada (`LOCK_TABLE_STATS`), se obtiene el error **`ORA-20005: object statistics are locked (stattype = ALL)`**. Si de verdad hace falta recoger estadísticas sobre dicha tabla de forma excepcional, se debe forzar añadiendo el parámetro `force => TRUE` en la orden: `DBMS_STATS.GATHER_TABLE_STATS(..., force => TRUE)` ([observar](lab7/evidencia/casos/20261206T201556Z_C13_observar.txt)).

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?

| Métrica | Antes (Sin índice) | Después (Con índice) |
| :--- | :--- | :--- |
| **Lecturas lógicas por apertura** | 5,266 | 118 |
| **Tiempo por apertura** | 38.8 ms | 0.57 ms |

Para probar el índice sin que lo viera nadie más, se creó inicialmente en estado **`INVISIBLE`** (`CREATE INDEX ... INVISIBLE`), lo que evita que el optimizador global de la base de datos lo utilice. Luego, se probó de forma aislada solo en nuestra sesión activando el parámetro local: `ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;` ([provocar](lab7/evidencia/casos/20261206T202135Z_C14_provocar.txt), [solucionar](lab7/evidencia/casos/20261206T202325Z_C14_solucionar.txt), [validar](lab7/evidencia/casos/20261206T202342Z_C14_validar.txt)).

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

| Estado del Índice | Redo Generado (20,000 updates) |
| :--- | :--- |
| **Sin mantener índice** | 9,008 KB |
| **Índice INVISIBLE** | 10,405 KB |
| **Índice VISIBLE** | 10,405 KB |

Demuestra que un índice `INVISIBLE` genera exactamente el mismo volumen de Redo al escribir que un índice `VISIBLE`. Esto prueba que aunque el optimizador no lo use para las consultas de lectura, cada operación DML (`INSERT`, `UPDATE`, `DELETE`) sí tiene que mantenerlo y actualizarlo, por lo que un índice invisible no aporta ahorro en operaciones de escritura ([observar](lab7/evidencia/casos/20261206T202410Z_C14_observar.txt)).

### PREGUNTAS TIPO EXAMEN

#### E1. Estadísticas pendientes (Pending Statistics)

Quieres probar estadísticas nuevas de una tabla sin que las vean las demás sesiones. ¿Qué haces?

- A. `SET_TABLE_PREFS` con `PUBLISH = FALSE`, recoger y, en tu sesión, `OPTIMIZER_USE_PENDING_STATISTICS = TRUE`.
- B. `LOCK_TABLE_STATS` y recoger con `FORCE = TRUE`.
- C. Recoger con `NO_INVALIDATE = TRUE`.
- D. `EXPORT_TABLE_STATS` e `IMPORT_TABLE_STATS`.

**Respuesta correcta: A**

#### E2. Índices invisibles (INVISIBLE INDEX)

¿Qué dos afirmaciones sobre un índice INVISIBLE son correctas? (Elige dos.)

- A. Se mantiene con cada `INSERT`, `UPDATE` y `DELETE`.
- B. El optimizador lo ignora salvo que la sesión active `OPTIMIZER_USE_INVISIBLE_INDEXES`.
- C. No ocupa espacio hasta que se hace VISIBLE.
- D. Si es UNIQUE, deja de garantizar la unicidad.

**Respuestas correctas: A y B**

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

- **SLI (Service Level Indicator):** La métrica observable de calidad del servicio: la latencia p95 de la búsqueda de pedidos por código postal en la aplicación.
- **SLO (Service Level Objective):** El objetivo de nivel de servicio acordado: mantener la p95 por debajo de 20 ms.
- **p95 antes y después:**
  - **Antes (V1):** 366.8 ms (incumple gravemente el SLO).
  - **Después (V2):** 0.78 ms (cumple holgadamente el SLO).
- **Instantáneas AWR utilizadas:** El intervalo entre las instantáneas **129 (`V1_INI`)** y **130 (`V1_FIN`)**, que capturaron exactamente los 120 segundos de carga en producción con la versión V1.

| Métrica / Parámetro | Antes (V1) | Después (V2) | Objetivo (SLO) |
| :--- | :--- | :--- | :--- |
| **Latencia p95** | 366.8 ms | 0.78 ms | < 20 ms (Cumplido) |
| **Búsquedas atendidas** | 2,431 | 34,089 | — |
| **Lecturas por ejecución** | 5,255 | 96 | — |
| **Instantáneas AWR** | Snap 129 → 130 | Snap nuevas | — |

([provocar](lab7/evidencia/casos/20261206T203908Z_C17_provocar.txt), [entender](lab7/evidencia/casos/20261206T204116Z_C17_entender.txt), [validar](lab7/evidencia/casos/20261206T204501Z_C17_validar.txt)).

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

- **Qué dijeron las herramientas de diagnóstico:**
  - **ASH (Active Session History):** Captura muestras de actividad en tiempo real de las sesiones activas, revelando que el tiempo se consumía masivamente en CPU (`ON CPU` y `resmgr:cpu quantum`) ejecutando el SQL `0dbx7196jdajy`.
  - **AWR (Automatic Workload Repository):** Compara fotos estadísticas entre dos instantáneas históricas (deltas), identificando que el SQL `0dbx7196jdajy` acaparaba la mayor carga con 2,417 ejecuciones y 5,255 lecturas por ejecución (`GETS_EJEC`).
  - **ADDM (Automatic Database Diagnostic Monitor):** Motor de diagnóstico experto que cuantificó automáticamente que dicho Top SQL representaba el 86.67% de la actividad total de la base de datos y recomendaba la ejecución del SQL Tuning Advisor.
- **Qué NO podían decirte:**
  Ninguna de estas tres herramientas podía revelar la causa raíz del problema: que la aplicación estaba enviando un parámetro numérico (`NUMBER`) contra una columna de texto (`VARCHAR2`), forzando una conversión implícita (`TO_NUMBER` sobre la columna) que invalidaba el índice. Para conocer el *porqué* exacto fue necesario inspeccionar el **plan real de ejecución** (`DBMS_XPLAN.DISPLAY_CURSOR`).
- **El ÚNICO cambio:**
  Desplegar la versión V2 de la aplicación (`APP.BUSCAR_CP_V2`), modificando el parámetro de entrada de `NUMBER` a `VARCHAR2` (`P_CP VARCHAR2`) para que coincida con el tipo de la columna, eliminando el `TABLE ACCESS FULL` y permitiendo el uso del índice `IX_T6_PED_CP` ([diagnosticar](lab7/evidencia/casos/20261206T204149Z_C17_diagnosticar.txt), [solucionar](lab7/evidencia/casos/20261206T204245Z_C17_solucionar.txt), [observar](lab7/evidencia/casos/20261206T204554Z_C17_observar.txt)).

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.

| Día / Escenario | `PLAN_HASH_VALUE` | Lecturas por ejecución | Operación principal |
| :--- | :--- | :--- | :--- |
| **Lunes (bien)** | `1767728868` | 194 | `INDEX RANGE SCAN` (`IX_T6_PED_ESTADO`) |
| **Martes (regresión)** | `2571571058` | 5,227 | `TABLE ACCESS FULL` |
| **Con Línea Base (SPM)** | `1767728868` | 189 | `INDEX RANGE SCAN` (`IX_T6_PED_ESTADO`) |

([provocar](lab7/evidencia/casos/20261206T205200Z_C18_provocar.txt), [entender](lab7/evidencia/casos/20261206T205220Z_C18_entender.txt), [validar](lab7/evidencia/casos/20261206T205321Z_C18_validar.txt)).

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

- **Qué hizo la evolución y por qué:** La tarea de evolución SPM (`SPM EVOLVE`) evaluó el plan nuevo generado el martes (`TABLE ACCESS FULL`, capturado automáticamente como `AUTO-CAPTURE`, con `ACCEPTED = NO`), ejecutándolo y comparando su rendimiento contra la línea base. Lo **rechazó** (*failed the benefit criterion*) porque su rendimiento verificado era significativamente peor que el plan bueno de la línea base. Por tanto, el plan nuevo se mantuvo como no aceptado (`ACCEPTED = NO`).
- **Qué queda pendiente:** La causa raíz del problema sigue intacta: las preferencias de estadísticas de la tabla tienen configurado `METHOD_OPT` con `SIZE 1` (sin histograma en la columna `ESTADO`). SPM proporciona un mecanismo de protección temporal en hora punta sin modificar código ni estadísticas, pero el DBA **debe corregir la causa raíz** modificando las preferencias de estadísticas para que se vuelvan a calcular histogramas (caso C13 / Runbook RB-2) ([observar](lab7/evidencia/casos/20261206T205333Z_C18_observar.txt)).

### PREGUNTAS TIPO EXAMEN

#### F1. ADDM y análisis de intervalos AWR

¿Qué periodo analiza ADDM?

- A. La última hora de la sesión actual.
- B. El intervalo entre dos instantáneas AWR.
- C. Todo el historial de ASH en memoria.
- D. Solo el periodo de la ventana de mantenimiento.

**Respuesta correcta: B**

#### F2. SQL Plan Management y planes aceptados

Una sentencia tiene un plan ACCEPTED en SQL Plan Management. El optimizador encuentra un plan distinto con menor coste. ¿Qué ocurre?

- A. Usa el plan nuevo inmediatamente.
- B. Añade el plan nuevo al historial como no aceptado y sigue usando el aceptado.
- C. Borra la línea base y usa el plan nuevo.
- D. Devuelve un error hasta que el DBA decida.

**Respuesta correcta: B**

## Parte G · Incidente 1 · INC-605
> **Ticket / Síntoma inicial (`incidente INC-605 pistas`):**
> **Ticket (Marketing, 08:10):** «El informe de cestas abandonadas tardaba un segundo; hoy tarda bastante más. No hemos cambiado nada.»
> **Consulta afectada:** `SELECT COUNT(*), SUM(p.importe) FROM t6.cesta k JOIN t6.pedido p ON p.id_pedido = k.id_pedido`

> **Guía de resolución paso a paso (Playbook PB-3 · Runbook RB-2):**
> 
> 1. **Romper (generar avería):**
>    ```bash
>    incidente INC-605 romper
>    ```
> 2. **Ver pistas (leer ticket):**
>    ```bash
>    incidente INC-605 pistas
>    ```
> 3. **Diagnosticar:** Aplicar herramientas del playbook correspondiente.
> 4. **Solucionar:** Aplicar runbook correspondiente.
> 5. **Verificar:**
>    ```bash
>    incidente INC-605 verificar
>    ```

- **Síntoma (con números):** El informe de cestas abandonadas (`SELECT COUNT(*), SUM(p.importe) FROM t6.cesta k JOIN t6.pedido p ON p.id_pedido = k.id_pedido`) pasó de tardar 1 segundo a tardar mucho más tras la carga masiva nocturna. Con la herramienta `t6 estad CESTA` ([estadística](lab7/evidencia/herramientas/20261206T214006Z_t6-estad.txt)) se comprobó que el último análisis fue el `2026-01-06 21:19:50`, la tabla recibió **158,000 inserciones nuevas** (`INSERTS = 158000`), el optimizador cree que solo hay **100 filas** (`NUM_ROWS = 100`) y las estadísticas están marcadas como `STALE = YES` y bloqueadas (`LOCKED = ALL`).
- **Playbook y pasos seguidos (herramientas y vistas):** Playbook **PB-3 · El plan cambió** («Ayer iba bien y hoy no»).
  - *Herramientas evaluadas:* `t6 awr`, `t6 estad CESTA`, `t6 spm`.
  - *Razonamiento / Descarte:* Aunque disponemos de `t6 awr`, `t6 estad CESTA` y `t6 spm`, enfocamos el diagnóstico en **`t6 estad CESTA`** ([estadística](lab7/evidencia/herramientas/20261206T214006Z_t6-estad.txt)) porque el problema se originó tras la carga nocturna de datos. Descartamos temporalmente `t6 awr` (no necesitamos buscar a ciegas en el historial) y `t6 spm` (porque SPM es una solución de contingencia para congelar planes, pero aquí la causa raíz son los datos nuevos y las estadísticas obsoletas, requiriendo el Runbook RB-2).
- **Causa raíz:** Las estadísticas de la tabla `CESTA` estaban obsoletas (`STALE = YES`) y bloqueadas (`LOCKED = ALL`), impidiendo que la tarea automática de mantenimiento actualizara los metadatos tras la inserción masiva de 158,000 nuevas filas. El optimizador seguía calculando los planes creyendo que había únicamente 100 filas, eligiendo un plan de ejecución ineficiente.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Se aplicó el **Runbook RB-2 (Estadísticas con red)** ejecutando las siguientes órdenes exactas en la Terminal 2:
  ```sql
  EXEC DBMS_STATS.UNLOCK_TABLE_STATS('T6', 'CESTA');
  EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CESTA', 'PUBLISH', 'FALSE');
  EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA');
  EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'CESTA');
  EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CESTA', 'PUBLISH', 'TRUE');
  ```
  *Por qué ese:* La tabla estaba bloqueada (`LOCKED = ALL`) y con estadísticas obsoletas. Para solucionarlo sin afectar a producción en hora punta, primero se desbloqueó y luego se utilizó el ciclo de estadísticas con red (pendientes, recogida, publicación) para que el optimizador detectara las 158,100 filas reales y cambiara de un bucle ineficiente a un `HASH JOIN`.
- **Verificación (archivo de evidencia con todo OK):** 
  - Antes del arreglo ([verificación inicial - FALLO](lab7/evidencia/incidentes/20261206T215104Z_INC-605_verificar.txt)): fallaba por estadísticas obsoletas y mal método de unión.
  - Después del arreglo ([verificación final - OK](lab7/evidencia/incidentes/20261206T215610Z_INC-605_verificar.txt)): todas las comprobaciones devuelven `OK` (estadísticas actualizadas con 158,100 filas y uso correcto de `HASH JOIN`).
- **Prevención (qué evitaría que se repita):** Evitar dejar las tablas de trabajo bloqueadas (`LOCKED`) y asegurar que los scripts de carga masiva (ETL) ejecuten una recolección de estadísticas (`GATHER_TABLE_STATS`) inmediatamente al finalizar la ingesta de datos, sin depender únicamente de la ventana nocturna automática.

## Parte G · Incidente 2 · INC-607
> **Ticket / Síntoma inicial (`incidente INC-607 pistas`):**
> **Ticket (Atención al cliente, 16:05):** «Abrir el historial de un cliente tarda. Hemos mirado el índice de ID_CLIENTE y está perfecto: VALID, VISIBLE y con estadísticas.»
> **Consulta afectada:** `SELECT /* t6_inc607_historial */ COUNT(*), SUM(p.importe) FROM t6.pedido p WHERE p.id_cliente = :c`

> **Guía de resolución paso a paso (Playbook PB-3 · Runbook RB-4):**
> 
> 1. **Romper (generar avería):**
>    ```bash
>    incidente INC-607 romper
>    ```
> 2. **Ver pistas (leer ticket):**
>    ```bash
>    incidente INC-607 pistas
>    ```
> 3. **Diagnosticar:** Aplicar herramientas del playbook correspondiente.
> 4. **Solucionar:** Aplicar runbook correspondiente.
> 5. **Verificar:**
>    ```bash
>    incidente INC-607 verificar
>    ```

- **Síntoma (con números):** El historial de pedidos del cliente 1776 (`SELECT /* t6_inc607_historial */ COUNT(*), SUM(p.importe) FROM t6.pedido p WHERE p.id_cliente = :c`) realizaba un recorrido completo de tabla (`Table Access Full`) generando **5,877 lecturas por ejecución** (cuando debería usar el índice por `ID_CLIENTE`), debido a una línea base fija defectuosa.
- **Playbook y pasos seguidos (herramientas y vistas):** Playbook **PB-3 · El plan cambió** («Ayer iba bien y hoy no») y Runbook **RB-4 · SPM**.
  - *Herramientas evaluadas:* `t6 estad`, `t6 plan`, `t6 spm`.
  - *Razonamiento / Descarte:* Como el ticket avisa de antemano que las estadísticas y el índice están correctos y vigentes (`VALID`, `VISIBLE`, con estadísticas), descartamos `t6 estad`. Nos basamos en **`t6 spm lista inc607`** ([SPM](lab7/evidencia/herramientas/20261206T221205Z_t6-spm.txt)) para localizar la línea base fija mala (`SQL_68ec219200df8fe9`).
- **Causa raíz:** Alguien cometió el antipatrón de fijar (`FIXED = YES`) una línea base de SQL Plan Management con un plan malo de recorrido completo sin medirlo previamente, obligando a Oracle a ignorar el índice sobre `ID_CLIENTE`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Se aplicó el **Runbook RB-4 (SPM)** eliminando la línea base mala mediante la orden:
  ```bash
  t6 spm quitar SQL_68ec219200df8fe9
  ```
  *(o el equivalente `DBMS_SPM.DROP_SQL_PLAN_BASELINE`)*. Esto permitió que el optimizador dejara de estar condicionado por el plan fijo incorrecto y volviera a calcular dinámicamente un plan óptimo por índice.
- **Verificación (archivo de evidencia con todo OK):** 
  - Antes del arreglo ([verificación inicial - FALLO](lab7/evidencia/incidentes/20261206T221633Z_INC-607_verificar.txt)): fallaba porque existía una línea base fija activa y consumía 5,877 lecturas.
  - Después del arreglo ([verificación final - OK](lab7/evidencia/incidentes/20261206T221807Z_INC-607_verificar.txt)): todas las comprobaciones devuelven `OK`, utilizando el índice por `ID_CLIENTE` y reduciendo las lecturas a solo 15.
- **Prevención (qué evitaría que se repita):** Nunca fijar (`FIXED = YES`) un plan de ejecución en producción sin haberlo medido, probado y verificado previamente mediante la tarea de evolución SPM (`SPM EVOLVE`).

## Parte G · Incidente 3 · INC-609
> **Ticket / Síntoma inicial (`incidente INC-609 pistas`):**
> **Ticket (Finanzas, 09:20):** «El informe de ventas por cliente tarda el doble. El DBA de noche dice que la PGA está de sobra (pga_aggregate_target tiene margen) y que no es cosa de la base.»
> **Consulta afectada:** `SELECT id_cliente, COUNT(*), SUM(p.importe) FROM t6.pedido GROUP BY id_cliente ORDER BY 3 DESC`

> **Guía de resolución paso a paso (Playbook PB-4 · Runbook RB-1):**
> 
> 1. **Romper (generar avería):**
>    ```bash
>    incidente INC-609 romper
>    ```
> 2. **Ver pistas (leer ticket):**
>    ```bash
>    incidente INC-609 pistas
>    ```
> 3. **Diagnosticar:** Aplicar herramientas del playbook correspondiente.
> 4. **Solucionar:** Aplicar runbook correspondiente.
> 5. **Verificar:**
>    ```bash
>    incidente INC-609 verificar
>    ```

- **Síntoma (con números):** Los informes de la aplicación (`SELECT id_cliente, COUNT(*), SUM(p.importe) FROM t6.pedido GROUP BY id_cliente ORDER BY 3 DESC`) escribían masivamente en disco (TEMP) y tardaban el doble porque el `sort_area_size` estaba limitado a un valor restrictivo de 80 KB (`workarea_size_policy = MANUAL`), a pesar de que la PGA global tenía margen.
- **Playbook y pasos seguidos (herramientas y vistas):** Playbook **PB-4 · TEMP y memoria de trabajo**. Se evaluó la herramienta **`t6 sesiones`** para inspeccionar la política de área de trabajo de las sesiones de la aplicación.
- **Causa raíz:** Un disparador de inicio de sesión oculto (`trg_sesion_aplicacion`) interceptaba cada conexión de la cuenta `T6_APP` y forzaba `workarea_size_policy = MANUAL` con un límite minúsculo de 80 KB, provocando que las operaciones de agrupamiento y ordenación se desbordaran a TEMP.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Se eliminó el disparador de logon intruso ejecutando la orden:
  ```sql
  DROP TRIGGER t6.trg_sesion_aplicacion;
  ```
  Esto permitió que las sesiones de la aplicación recuperaran la gestión automática de memoria (`WORKAREA_SIZE_POLICY = AUTO`), utilizando la PGA de la instancia y eliminando por completo el desborde a TEMP.
- **Verificación (archivo de evidencia con todo OK):** 
  - Antes del arreglo ([verificación inicial - FALLO](lab7/evidencia/incidentes/20261206T222158Z_INC-609_verificar.txt)): fallaba porque la sesión trabajaba en modo manual (80 KB) y se desbordaba a TEMP.
  - Después del arreglo ([verificación final - OK](lab7/evidencia/incidentes/20261206T222230Z_INC-609_verificar.txt)): todas las comprobaciones devuelven `OK`, con sesiones en modo `AUTO`, sin desbordarse a TEMP y sin disparadores activos.
- **Prevención (qué evitaría que se repita):** Auditar y controlar la creación de disparadores de logon (*logon triggers*) que alteren los parámetros de memoria o políticas de optimizador de las cuentas de aplicación en producción.

### PREGUNTAS TIPO EXAMEN

#### G1. ORA-20005 al recoger estadísticas

`DBMS_STATS.GATHER_TABLE_STATS` devuelve `ORA-20005` sobre una tabla. ¿Qué indica?

- A. Las estadísticas del objeto están bloqueadas.
- B. La tabla no existe.
- C. Falta el privilegio ANALYZE ANY.
- D. Hay estadísticas pendientes sin publicar.

**Respuesta correcta: A**

#### G2. Cambio masivo de planes tras ventana nocturna

Tras un cambio nocturno, muchas consultas de una PDB cambiaron de plan a la vez. ¿Qué compruebas primero?

- A. Los parámetros del optimizador modificados en la PDB (`V$SYSTEM_PARAMETER` con `ISMODIFIED`).
- B. Reconstruir todos los índices.
- C. Recoger estadísticas del diccionario.
- D. Vaciar la buffer cache.

**Respuesta correcta: A**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.

Para mí, el cambio con más mejora y poco riesgo fue corregir en C17 el tipo del parámetro de búsqueda: pasar de `NUMBER` a `VARCHAR2`, igual que la columna `CODIGO_POSTAL`. Así Oracle pudo usar el índice existente `IX_T6_PED_CP`, sin tener que crear otro índice ni cambiar los datos. La p95 bajó de 366.8 ms a 0.78 ms y las lecturas por ejecución, de 5,255 a 96; además, la carga pasó de 2,431 a 34,089 búsquedas. El cambio fue pequeño y se verificó con la misma carga y el SLO de menos de 20 ms ([diagnóstico y causa](lab7/evidencia/casos/20261206T204149Z_C17_diagnosticar.txt), [cambio](lab7/evidencia/casos/20261206T204245Z_C17_solucionar.txt), [validación](lab7/evidencia/casos/20261206T204501Z_C17_validar.txt)).

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

Elegí C02, el primer caso sin estrella de la lista: la carga de pedidos esperaba en `log file sync` porque hacía un `COMMIT` por cada fila. Al cambiar a `COMMIT` cada 1,000 filas, las esperas bajaron de 20,000 a 20 y el tiempo de la carga pasó de 54,570 ms a 330 ms; ambas modalidades guardaron las 20,000 filas. Aprendí que conviene ajustar el tamaño de la transacción al trabajo del negocio: confirmar cada fila añade muchas esperas, pero confirmar por lotes reduce ese coste sin usar `NOWAIT` ni renunciar a la confirmación durable ([medición inicial](lab7/evidencia/casos/20261206T174340Z_C02_entender.txt), [diagnóstico](lab7/evidencia/casos/20261206T174431Z_C02_diagnosticar.txt), [solución](lab7/evidencia/casos/20261206T174614Z_C02_solucionar.txt), [validación](lab7/evidencia/casos/20261206T174631Z_C02_validar.txt), [observación](lab7/evidencia/casos/20261206T174746Z_C02_observar.txt)).

### PREGUNTAS TIPO EXAMEN · S1–S20

#### S1. DB CPU y esperas en un informe AWR

En un informe AWR, «DB CPU» es el 25 % del DB time y la primera espera es «log file sync» con el 70 %. ¿Qué es lo más probable?

- A. La aplicación hace COMMIT con mucha frecuencia (por ejemplo, uno por fila).
- B. Falta memoria en la buffer cache.
- C. Hay un problema de análisis por literales.
- D. Las estadísticas están obsoletas.

**Respuesta correcta: A**

#### S2. Estadísticas históricas por sentencia y plan

¿Qué vista muestra, para cada sentencia y sin depender de que siga en la shared pool, las estadísticas acumuladas por plan en el tiempo?

- A. `V$SQL`
- B. `DBA_HIST_SQLSTAT`
- C. `V$SESSION`
- D. `DBA_TAB_STATISTICS`

**Respuesta correcta: B**

#### S3. Efecto de `CURSOR_SHARING = FORCE`

¿Cuál es el efecto de `CURSOR_SHARING = FORCE`?

- A. Obliga a la aplicación a usar variables de enlace.
- B. Sustituye los literales por variables generadas por el sistema antes de analizar.
- C. Desactiva el análisis completo.
- D. Comparte cursores entre PDB distintas.

**Respuesta correcta: B**

#### S4. Cursores hijos y valores de variables de enlace

Una consulta con un predicado sobre una columna muy sesgada usa el mismo plan para todos los valores de la variable. Tras varias ejecuciones con valores muy distintos, Oracle genera un cursor hijo nuevo con otro plan. ¿Qué mecanismo es?

- A. Adaptive Cursor Sharing (bind-aware).
- B. SQL Plan Management.
- C. Planes adaptativos (adaptive plans).
- D. Dynamic sampling.

**Respuesta correcta: A**

#### S5. `STATISTICS COLLECTOR` en un plan real

¿Qué indica «STATISTICS COLLECTOR» en un plan real?

- A. Que se están recogiendo estadísticas de la tabla.
- B. Que el plan es adaptativo y decidirá el método de unión durante la ejecución.
- C. Que hay estadísticas pendientes.
- D. Que se usó dynamic sampling.

**Respuesta correcta: B**

#### S6. Recorrido completo pese a existir un índice

¿Qué dos situaciones provocan normalmente un recorrido completo aunque exista un índice en la columna? (Elige dos.)

- A. `WHERE UPPER(email) = :b` con un índice normal sobre `EMAIL`.
- B. Una consulta que devuelve el 60 % de las filas de la tabla.
- C. `WHERE id = :b` sobre la clave primaria.
- D. `WHERE email = :b` con un índice único sobre `EMAIL`.

**Respuestas correctas: A y B**

#### S7. Orden físico de las filas respecto al índice

¿Qué estadística de índice indica lo bien ordenadas que están las filas de la tabla respecto al índice?

- A. `BLEVEL`
- B. `CLUSTERING_FACTOR`
- C. `DISTINCT_KEYS`
- D. `LEAF_BLOCKS`

**Respuesta correcta: B**

#### S8. Columnas correlacionadas y estimación de cardinalidad

Dos columnas están correlacionadas (ciudad y comunidad) y el optimizador subestima las filas al multiplicar sus selectividades. ¿Qué lo corrige mejor?

- A. Un histograma en cada columna.
- B. Un grupo de columnas (extended statistics) con `DBMS_STATS.CREATE_EXTENDED_STATS`.
- C. Un índice bitmap en cada columna.
- D. Bajar `OPTIMIZER_INDEX_COST_ADJ`.

**Respuesta correcta: B**

#### S9. Estadísticas obsoletas con preferencias por defecto

¿Cuándo marca Oracle las estadísticas de una tabla como obsoletas (`STALE_STATS = YES`) con las preferencias por defecto?

- A. Cuando ha cambiado más del 10 % de las filas desde la última recogida.
- B. Cada 24 horas.
- C. Tras cada DDL.
- D. Cuando el plan de una sentencia cambia.

**Respuesta correcta: A**

#### S10. Restaurar estadísticas de tabla

¿Qué hace `DBMS_STATS.RESTORE_TABLE_STATS`?

- A. Repone las estadísticas que tenía la tabla en un momento anterior, desde el historial de estadísticas.
- B. Recoge estadísticas nuevas.
- C. Copia estadísticas de otra base.
- D. Desbloquea las estadísticas.

**Respuesta correcta: A**

#### S11. Crear un índice con riesgo mínimo

Creas un índice que podría cambiar los planes de muchas sentencias en producción. ¿Qué forma de crearlo minimiza el riesgo?

- A. `CREATE INDEX ... INVISIBLE`, probar con `OPTIMIZER_USE_INVISIBLE_INDEXES` en una sesión y después `ALTER INDEX ... VISIBLE`.
- B. `CREATE INDEX ... UNUSABLE`.
- C. `CREATE INDEX ... NOLOGGING`.
- D. `CREATE INDEX ... ONLINE`.

**Respuesta correcta: A**

#### S12. Herramientas que usan datos de ASH

¿Qué dos herramientas usan los datos de ASH? (Elige dos.)

- A. El informe ASH (`ashrpt.sql`) y `V$ACTIVE_SESSION_HISTORY`.
- B. `DBA_HIST_ACTIVE_SESS_HISTORY`.
- C. `DBA_TAB_MODIFICATIONS`.
- D. `V$SQL_WORKAREA`.

**Respuestas correctas: A y B**

#### S13. Frecuencia de muestreo de ASH en memoria

¿Con qué frecuencia guarda ASH en memoria una muestra de las sesiones activas?

- A. Cada segundo.
- B. Cada 10 segundos.
- C. Cada minuto.
- D. En cada instantánea AWR.

**Respuesta correcta: A**

#### S14. Cargar planes desde AWR a SPM

¿Qué procedimiento carga en SPM los planes de una sentencia que aparecen en el repositorio AWR?

- A. `DBMS_SPM.LOAD_PLANS_FROM_AWR`
- B. `DBMS_SPM.EVOLVE_SQL_PLAN_BASELINE`
- C. `DBMS_SQLTUNE.CREATE_SQL_PROFILE`
- D. `DBMS_XPLAN.DISPLAY_AWR`

**Respuesta correcta: A**

#### S15. Perfil SQL propuesto por SQL Tuning Advisor

El SQL Tuning Advisor propone un perfil SQL (SQL profile). ¿Qué es?

- A. Un conjunto de correcciones de estimación para esa sentencia que el optimizador usa al calcular el plan.
- B. Un plan fijado que no puede cambiar.
- C. Un índice nuevo.
- D. Una sugerencia escrita en el texto de la sentencia.

**Respuesta correcta: A**

#### S16. SQL Monitor frente a `DISPLAY_CURSOR`

¿Qué muestra SQL Monitor de una sentencia en ejecución que no muestra `DISPLAY_CURSOR`?

- A. El progreso en tiempo real por línea del plan (filas, tiempo y esperas mientras se ejecuta).
- B. El texto de la sentencia.
- C. El plan previsto por `EXPLAIN PLAN`.
- D. Las estadísticas de la tabla.

**Respuesta correcta: A**

#### S17. Conteos de parse y execute en TKPROF

En un TKPROF, una sentencia tiene «Parse count» igual a «Execute count» y «Misses in library cache during parse» igual a ambos. ¿Qué indica?

- A. Cada ejecución hizo un análisis completo: la sentencia no se reutiliza.
- B. La sentencia está bien instrumentada.
- C. Hay esperas de E/S.
- D. El plan es adaptativo.

**Respuesta correcta: A**

#### S18. Sobreasignación de memoria PGA

`V$PGA_TARGET_ADVICE` muestra `ESTD_OVERALLOC_COUNT > 0` para el valor actual de `PGA_AGGREGATE_TARGET`. ¿Qué significa?

- A. El objetivo es demasiado bajo: Oracle tendrá que dar más memoria de la prevista.
- B. Sobra memoria PGA.
- C. La SGA es demasiado grande.
- D. Hay que activar `MEMORY_TARGET`.

**Respuesta correcta: A**

#### S19. Decidir si se puede retirar un índice

¿Qué dos vistas ayudan a decidir si un índice existente se puede retirar? (Elige dos.)

- A. `DBA_INDEX_USAGE` (uso registrado del índice).
- B. Los planes en `V$SQL_PLAN` y `DBA_HIST_SQL_PLAN` que lo usan.
- C. `DBA_TAB_MODIFICATIONS`.
- D. `V$SYSMETRIC`.

**Respuestas correctas: A y B**

#### S20. Demostrar una mejora tras un cambio

Tras un cambio, quieres demostrar que una sentencia ha mejorado. ¿Qué es lo correcto?

- A. Comparar tiempo y lecturas por ejecución con la línea base registrada antes, con la misma carga.
- B. Ver que el coste del plan es menor.
- C. Comprobar que ya no aparece en `t6 top`.
- D. Preguntar a los usuarios.

**Respuesta correcta: A**
