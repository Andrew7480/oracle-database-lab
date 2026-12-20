# Laboratorio 8 · Respuestas · E014

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

| Rol | Sesión (SID / SERIAL#) | Usuario / Acción | Estado (`STATUS`) | Segundos inactiva | Evento de Espera |
| :--- | :--- | :--- | :--- | ---: | :--- |
| **Bloqueador** | SID **207** (Serial 42263) | `U8` (`pantalla-ana`) | `INACTIVE` | 214 s | — (Retiene `TX` en `X(6)`) |
| **Esperando 1** | SID **175** | `transferencia-1` | `ACTIVE` | 191 s | `enq: TX - row lock contention` |
| **Esperando 2** | SID **218** | `transferencia-2` | `ACTIVE` | 190 s | `enq: TX - row lock contention` |
| **Esperando 3** | SID **212** | `transferencia-3` | `ACTIVE` | 189 s | `enq: TX - row lock contention` |

Ana (SID 207) bloqueaba la cuenta 1 estando en estado `INACTIVE` tras realizar un `UPDATE` sin confirmar (`COMMIT`), llevando 214 segundos inactiva. Esperaban 3 sesiones activas (175, 212 y 218) en el evento `enq: TX - row lock contention` ([provocar](lab8/evidencia/casos/20261219T185806Z_C01_provocar.txt), [diagnosticar](lab8/evidencia/casos/20261219T190132Z_C01_diagnosticar.txt)).

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Subir el aislamiento (e.g. `SERIALIZABLE`) no evita los bloqueos de fila al escribir y genera errores `ORA-08177`. Reiniciar la base es un remedio falso: al arrancar se deshace la transacción inactiva, pero tan pronto como los usuarios vuelvan a pausar transacciones abiertas sin hacer `COMMIT`, los bloqueos reaparecerán. La causa radica en la aplicación por dejar transacciones abiertas durante el tiempo de reflexión del usuario.
`MAX_IDLE_BLOCKER_TIME` (parámetro de Oracle 26ai) finaliza automáticamente (*kill*) a cualquier sesión `INACTIVE` que bloquee a sesiones activas tras superar el límite en minutos. Se fijó en **`5`** minutos (`ALTER SYSTEM SET max_idle_blocker_time = 5;`) ([solucionar](lab8/evidencia/casos/20261219T190347Z_C01_solucionar.txt), [validar](lab8/evidencia/casos/20261219T190453Z_C01_validar.txt), [observar](lab8/evidencia/casos/20261219T190543Z_C01_observar.txt)).

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

```text
TX-0002000B-000005B4-CE1992F3-00000000         72      20     X        43081      83     212           X   8246
TX-00090015-0000056B-CE1992F3-00000000         83     212     X         8246      72      20           X  43081
```

La **Sesión 20** (lote L1, proceso 72) retenía en exclusivo (`holds X`) la cuenta 201 y esperaba en exclusivo (`waits X`) la cuenta 202. La **Sesión 212** (lote L2, proceso 83) retenía en exclusivo (`holds X`) la cuenta 202 y esperaba en exclusivo (`waits X`) la cuenta 201, formando un ciclo cerrado de dependencias circulares ([diagnosticar](lab8/evidencia/casos/20261219T192149Z_C02_diagnosticar.txt)).

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle deshizo únicamente **la sentencia individual** que cerró el ciclo lanzando `ORA-00060` en la sesión víctima (lote L1), **NO la transacción entera**, la cual permanece abierta requerida de un `ROLLBACK` explícito en la aplicación. El orden fijo de bloqueo evita el interbloqueo porque elimina la posibilidad de esperas circulares: al obligar a todas las transacciones a reservar las cuentas en la misma secuencia estricta (mediante `SELECT ... WHERE id_cuenta IN (...) ORDER BY id_cuenta FOR UPDATE`), la segunda sesión espera en cola por la primera cuenta antes de tocar la segunda ([entender](lab8/evidencia/casos/20261219T192001Z_C02_entender.txt), [solucionar](lab8/evidencia/casos/20261219T192318Z_C02_solucionar.txt), [observar](lab8/evidencia/casos/20261219T192428Z_C02_observar.txt)).

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

El `DELETE` en Oracle 26ai registró el evento de espera **`enq: TX - row lock contention`** con una petición de bloqueo **`REQUEST = S(4)`** (modo compartible *SHARE*). `ROW_WAIT_OBJ#` apuntaba a la tabla hija **`MOVIMIENTO`**, a pesar de que el `DELETE` se ejecutó sobre la tabla padre (`CUENTA`) y no borraba ninguna fila en `MOVIMIENTO` ([entender](lab8/evidencia/casos/20261219T203142Z_C03_entender.txt), [diagnosticar](lab8/evidencia/casos/20261219T203313Z_C03_diagnosticar.txt)).

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

- **Antes del índice:** El `DELETE` quedó bloqueado en espera indefinida durante **137 segundos** a que la sesión con el `INSERT` en la tabla hija terminara.
- **Después del índice:** El `DELETE` finalizó al instante (**0.00 s**).
Se creó con la opción **`ONLINE`** (`CREATE INDEX ... ON u8.movimiento(id_cuenta) ONLINE;`) porque en producción permite construir la estructura de índice sin adquirir un bloqueo exclusivo que impida las operaciones DML (`INSERT`, `UPDATE`, `DELETE`) simultáneas que realicen otros usuarios sobre la tabla `MOVIMIENTO` ([solucionar](lab8/evidencia/casos/20261219T203712Z_C03_solucionar.txt), [validar](lab8/evidencia/casos/20261219T204122Z_C03_validar.txt), [observar](lab8/evidencia/casos/20261219T204142Z_C03_observar.txt)).

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

- **Saldo esperado:** 1 300 € (saldo inicial 1 000 € + 3 ingresos concurrentes de 100 €).
- **Saldo obtenido:** 1 100 € (se perdieron 2 de los 3 ingresos por concurrencia desprotegida).

```text
  Tiempo   Sesión 1 (I1)          Sesión 2 (I2)          Sesión 3 (I3)          Estado Cuenta 400 en BD
  ------   --------------------   --------------------   --------------------   -----------------------
  t=0.2s   Lee saldo: 1000 €                                                     Saldo en BD = 1000 €
  t=0.6s                          Lee saldo: 1000 €                              Saldo en BD = 1000 €
  t=1.0s                                                 Lee saldo: 1000 €     Saldo en BD = 1000 €
  t=1.2s   Escribe: 1100 € (COMMIT)                                              Saldo en BD = 1100 €
  t=1.6s                          Escribe: 1100 € (COMMIT)                       Saldo en BD = 1100 € (Pisa a I1)
  t=2.0s                                                 Escribe: 1100 € (COMMIT) Saldo en BD = 1100 € (Pisa a I2)
```
Las tres sesiones leyeron 1 000 € sin bloquear la fila. Al calcular `v_saldo + 100` fuera de la base de datos y escribir un valor absoluto (`1100`), la última sesión pisa los ingresos de las anteriores sin generar ningún error `ORA-` ni espera ([entender](lab8/evidencia/casos/20261219T204829Z_C04_entender.txt), [diagnosticar](lab8/evidencia/casos/20261219T204852Z_C04_diagnosticar.txt)).

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

| Estrategia | ¿Qué ganas? | ¿Qué pierdes? |
| :--- | :--- | :--- |
| **`SELECT ... FOR UPDATE`** *(Pesimista)* | Garantiza consistencia absoluta al bloquear la fila desde la lectura. | Serializa el acceso a la fila y aumenta la latencia (3 s frente a 2 s). |
| **`UPDATE` Atómico** (`saldo = saldo + x`) | Máxima eficiencia; la BD realiza la suma de forma atómica en un solo paso. | Pierdes flexibilidad si la lógica requiere validaciones complejas antes de escribir. |
| **Control Optimista** (`WHERE version = :v`) | Alta concurrencia sin bloquear filas durante la lectura. | No garantiza ejecución limpia: si la fila cambió (`0 filas`), la app debe reintentar. |

([solucionar](lab8/evidencia/casos/20261219T205041Z_C04_solucionar.txt), [validar](lab8/evidencia/casos/20261219T205108Z_C04_validar.txt), [observar](lab8/evidencia/casos/20261219T205128Z_C04_observar.txt)).

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

La tabla `PAGO_PENDIENTE` estaba retenida por la sesión **SID 207** con `MODULE/ACTION = L8-C09 / cobros` (en estado `INACTIVE` tras reservar los pagos 1 y 2), manteniendo un modo de bloqueo **`RX(3)` (ROW EXCLUSIVE)**. `DDL_LOCK_TIMEOUT` valía **`0`** segundos, por lo que cualquier operación DDL (como el `ALTER TABLE`) fallaba de manera instantánea con el error `ORA-00054` ([entender](lab8/evidencia/casos/20261219T205904Z_C09_entender.txt), [diagnosticar](lab8/evidencia/casos/20261219T210019Z_C09_diagnosticar.txt)).

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

- **Filas del 2.º cobrador (`SKIP LOCKED`):** Cogió las filas **3, 4, 5 y 6** (las disponibles en estado `PENDIENTE`), omitiendo sin esperar las filas 1 y 2 reservadas por la primera sesión.
- **Tiempo de espera del `ALTER TABLE`:** Esperó **5.05 segundos** a que la sesión de cobro finalizara y liberara la tabla, completando la modificación del esquema DDL con éxito.
- **Diferencias:**
  - `NOWAIT`: Solicita el bloqueo e inmediatamente lanza `ORA-00054` si el recurso está ocupado.
  - `WAIT n`: Aguarda hasta $n$ segundos por la liberación; si expira el tiempo, falla lanzando `ORA-00054`.
  - `SKIP LOCKED`: Omite automáticamente las filas que estén bloqueadas por otras transacciones y devuelve solo las libres, eliminando bloqueos y esperas en colas concurrentes ([solucionar](lab8/evidencia/casos/20261219T210100Z_C09_solucionar.txt), [validar](lab8/evidencia/casos/20261219T210117Z_C09_validar.txt), [observar](lab8/evidencia/casos/20261219T210129Z_C09_observar.txt)).

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

| Cuenta | Saldo Inicial | Antes del Arreglo (Rollback Total) | Después del Arreglo (Savepoint) |
| :--- | ---: | ---: | ---: |
| **501 (Origen)** | 1 000 € | 1 000 € | 900 € |
| **502 (Destino)** | 1 000 € | 1 000 € | 1 100 € |
| **503 (Comisión)** | 0 € | 0 € | 0 € *(Comisión pendiente)* |

`ROLLBACK TO SAVEPOINT` deshace únicamente las modificaciones y bloqueos realizados **después** del punto de salvaguarda (`antes_comision`), en este caso el cobro fallido de 2 € en la 503. Deja intactas las operaciones anteriores (el pago de 100 € entre 501 y 502). La transacción sigue abierta porque es una reversión parcial y mantiene su identificador local hasta que se ejecute un `COMMIT` o un `ROLLBACK` total ([entender](lab8/evidencia/casos/20261219T182206Z_C13_entender.txt), [diagnosticar](lab8/evidencia/casos/20261219T182432Z_C13_diagnosticar.txt), [solucionar](lab8/evidencia/casos/20261219T183451Z_C13_solucionar.txt), [validar](lab8/evidencia/casos/20261219T183523Z_C13_validar.txt), [observar](lab8/evidencia/casos/20261219T183730Z_C13_observar.txt)).

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

S2 siguió esperando porque ya había entrado en la cola de encolamiento de la transacción `TX` de S1; en Oracle, una sesión encolada no revalúa la fila, sino que espera a que la transacción bloqueadora finalice por completo (`COMMIT` o `ROLLBACK`). En cambio, S3 inició una consulta nueva (`SELECT ... FOR UPDATE NOWAIT`) **después** del `ROLLBACK TO`, comprobando en tiempo real que el bloqueo de la fila 502 había sido liberado.
La tabla tenía el candado TM en modo **`RX(3)` (ROW EXCLUSIVE)**. `SHARE NOWAIT` dio `ORA-00054` porque el bloqueo compartible `S(4)` es incompatible con `RX(3)`. `ROW SHARE` (`RS(2)`) se otorgó con éxito porque es compatible con `RX(3)` para modificaciones en filas distintas ([diagnosticar](lab8/evidencia/casos/20261219T182432Z_C13_diagnosticar.txt), [observar](lab8/evidencia/casos/20261219T183730Z_C13_observar.txt)).

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

- **READ COMMITTED:** `DIFERENCIA = 500 €` (descuadre provocado por el ingreso de 500 € confirmado entre la 1.ª y 2.ª suma).
- **SERIALIZABLE:** `DIFERENCIA = 0 €` (cuadre perfecto).
- **READ ONLY:** `DIFERENCIA = 0 €` (cuadre perfecto).

Cambia porque en `READ COMMITTED` la consistencia es a nivel de **sentencia**: la 1.ª suma ve los datos al iniciar la 1.ª consulta y la 2.ª suma ve los datos al iniciar la 2.ª (incluyendo los 500 € confirmados en medio). En `SERIALIZABLE` y `READ ONLY`, la consistencia es a nivel de **transacción**: todas las consultas ven la misma foto congelada tomada al inicio del proceso ([entender](lab8/evidencia/casos/20261219T210822Z_C14_entender.txt), [diagnosticar](lab8/evidencia/casos/20261219T210957Z_C14_diagnosticar.txt)).

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

Intentar un `UPDATE` dentro de `READ ONLY` lanzó el error **`ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction`**.
Alargar la transacción obliga a mantener la foto inicial congelada en el Undo (`UNDOTBS1`, `undo_retention = 900`). Si otras sesiones siguen escribiendo y se agotan o sobrescriben los bloques de Undo antes de terminar la transacción, la consulta fallará con el error **`ORA-01555: snapshot too old`** ([diagnosticar](lab8/evidencia/casos/20261219T210957Z_C14_diagnosticar.txt), [solucionar](lab8/evidencia/casos/20261219T211107Z_C14_solucionar.txt), [observar](lab8/evidencia/casos/20261219T211334Z_C14_observar.txt)).

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

- **Configuración inicial:** Tamaño de Undo **10 MB** (en `UNDO_L8`), `AUTOEXTENSIBLE = NO` y `UNDO_RETENTION = 900` s. El informe falló al sobrescribirse el Undo consumido por los 200 lotes con `COMMIT` simultáneos.
- **V$UNDOSTAT:** `MAXQUERYLEN` indica la duración en segundos de la consulta más larga en la franja de 10 minutos. `SSOLDERRCNT` contabiliza el número total de errores `ORA-01555` (*snapshot too old*) ocurridos durante dicho intervalo ([provocar](lab8/evidencia/casos/20261220T072114Z_C05_provocar.txt), [diagnosticar](lab8/evidencia/casos/20261220T072302Z_C05_diagnosticar.txt)).

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

- **Quién sufre / quién provoca:** El error lo sufre el **LECTOR** (el informe largo que intenta leer una foto consistente histórica), y lo provocan los **ESCRITORES** que realizan DMLs con `COMMIT` en lotes muy frecuentes, liberando sus bloques de Undo para ser sobrescritos.
- **`RETENTION GUARANTEE` no es gratis:** Porque sacrificamos la escritura a favor de la lectura. Al prohibir que Oracle sobrescriba bloques de Undo no expirados, si el espacio de Undo se llena, las escrituras nuevas (DML) fallarán con **`ORA-30036`** (sin espacio en Undo) para proteger la lectura consistente ([solucionar](lab8/evidencia/casos/20261220T072404Z_C05_solucionar.txt), [validar](lab8/evidencia/casos/20261220T072542Z_C05_validar.txt), [observar](lab8/evidencia/casos/20261220T072607Z_C05_observar.txt)).

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

La carga masiva de 200,000 filas en `MOVIMIENTO` requería **5,651 bloques de Undo** (`USED_UBLK`), equivalentes a **44.1 MB** de espacio. Cuando falló, el tablespace de Undo (`UNDO_L8`) tenía un tamaño de solo **10 MB** de tamaño fijo (`AUTOEXTENSIBLE = NO`), lanzando el error **`ORA-30036: unable to extend segment`** e incrementando `NOSPACEERRCNT = 1` en `V$UNDOSTAT` ([provocar](lab8/evidencia/casos/20261220T073341Z_C06_provocar.txt), [diagnosticar](lab8/evidencia/casos/20261220T073601Z_C06_diagnosticar.txt), [validar](lab8/evidencia/casos/20261220T073749Z_C06_validar.txt)).

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

Se **perdería la atomicidad**: si la carga falla a mitad de proceso, los lotes confirmados previamente con `COMMIT` quedarán guardados en la base de datos sin posibilidad de hacer un `ROLLBACK` total, dejando los datos en un estado inconsistente a medias. Además, realizar `COMMIT` frecuentes acelera la expiración del Undo y puede provocar errores `ORA-01555` a las consultas de lectura en paralelo. Solo se aceptaría en procesos idempotentes independientes con punto de control para reanudar el procesamiento ([entender](lab8/evidencia/casos/20261220T073454Z_C06_entender.txt), [observar](lab8/evidencia/casos/20261220T073809Z_C06_observar.txt)).

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

- **Cuenta 1:** **1 111 €** (sobrevivió la modificación).
- **Cuenta 2:** **1 000 €** (se deshizo la modificación no confirmada).

La cuenta 1 sobrevive por durabilidad (D de ACID) porque ejecutó `COMMIT` y el proceso `LGWR` escribió sus vectores de Redo en disco antes del colapso de la instancia. La cuenta 2 no sobrevive por atomicidad (A de ACID), ya que su transacción estaba abierta sin confirmar y la recuperación de la caídala deshace de forma automática.

Líneas del Alert Log que lo prueban:
```text
Crash Recovery excluding pdb 2 which was cleanly closed.
Started redo application at
Completed redo application of 0.70MB
Completed crash recovery at
```

([provocar](lab8/evidencia/casos/20261220T074338Z_C12_provocar.txt), [solucionar](lab8/evidencia/casos/20261220T074554Z_C12_solucionar.txt), [validar](lab8/evidencia/casos/20261220T074622Z_C12_validar.txt)).

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

- **Roll Forward (Redo):** Aplica todos los registros de Redo Log desde el último checkpoint para rehacer en memoria/disco todas las modificaciones hasta el segundo exacto de la caída (tanto de transacciones confirmadas como no confirmadas).
- **Rollback (Undo):** Una vez rehecho el trabajo y abierta la base de datos, utiliza los segmentos de Undo para revertir y deshacer todas las transacciones que quedaron abiertas sin `COMMIT`.

No hubo que restaurar nada (sin copias de seguridad de RMAN) porque los ficheros de datos y Redo Logs en disco están intactos (sin daño físico); un simple `STARTUP` ejecuta la recuperación automática de instancia (*Crash Recovery*) ([solucionar](lab8/evidencia/casos/20261220T074554Z_C12_solucionar.txt), [observar](lab8/evidencia/casos/20261220T074645Z_C12_observar.txt)).

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

- **SCN anotado:** `18638331`.
- **Filas de la cuenta 77:** 20 antes del borrado, 0 después del `DELETE` y **20 filas** recuperadas con éxito mediante `SELECT ... AS OF SCN 18638331`.

Se habrían podido recuperar mientras la imagen previa en el Undo se mantuviera sin sobrescribirse, garantizado durante los **900 segundos** (15 min) fijados por `UNDO_RETENTION` ([provocar](lab8/evidencia/casos/20261220T075109Z_C15_provocar.txt), [diagnosticar](lab8/evidencia/casos/20261220T075409Z_C15_diagnosticar.txt), [solucionar](lab8/evidencia/casos/20261220T075444Z_C15_solucionar.txt), [validar](lab8/evidencia/casos/20261220T075522Z_C15_validar.txt)).

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

- **Redo generado por la carga temporal:**
  - Con `TEMP_UNDO_ENABLED = FALSE`: **124,776 bytes**.
  - Con `TEMP_UNDO_ENABLED = TRUE`: solo **280 bytes** (el undo de las tablas temporales se redirige a TEMP, reduciendo drásticamente el Redo).
- **Estado de segmentos al cambiar `UNDO_TABLESPACE`:** El tablespace de undo antiguo (`UNDOTBS1`) pasó a estado **`OFFLINE`** (o `PENDING OFFLINE`), mientras que los segmentos del tablespace nuevo (`UNDO_L8B`) pasaron a estar **`ONLINE`** ([diagnosticar](lab8/evidencia/casos/20261220T075409Z_C15_diagnosticar.txt), [observar](lab8/evidencia/casos/20261220T075546Z_C15_observar.txt)).

## Parte D · Incidente 1 · INC-801
> **Ticket / Síntoma inicial (`incidente8 INC-801 pistas`):**
> **Ticket (Banca, prioridad alta):** «Desde las 11:00 ninguna transferencia de la cuenta 114 termina. La pantalla se queda con el reloj de arena. El resto de cuentas va bien. Un compañero dejó abierta la pantalla de ajustes de esa cuenta antes de irse a una reunión.»

> **Guía de resolución paso a paso (Playbook PB-8 A · Caso C01):**
> 
> 1. **Romper (generar avería):**
>    ```bash
>    incidente8 INC-801 romper
>    ```
> 2. **Ver pistas (leer ticket):**
>    ```bash
>    incidente8 INC-801 pistas
>    ```
> 3. **Verificación inicial (esperado FALLO):**
>    ```bash
>    incidente8 INC-801 verificar
>    ```
> 4. **Diagnosticar (Playbook PB-8 A):**
>    - Herramientas: `t8 bloqueos`, `t8 locks`, `t8 sesiones`
> 5. **Solucionar:**
>    - Aplicar el arreglo mínimo en Terminal 2 (`t8 matar SID` / `max_idle_blocker_time`).
> 6. **Verificar final (esperado OK):**
>    ```bash
>    incidente8 INC-801 verificar
>    ```

- **Síntoma (con números):** Las transferencias sobre la **cuenta 114** se quedan colgadas sin terminar desde media mañana. Hay **3 sesiones activas esperando** un bloqueo de fila en el evento `enq: TX - row lock contention` y el saldo de la cuenta se mantiene atascado en 1 000 € en lugar de los 1 015 € esperados ([romper](lab8/evidencia/incidentes/20261220T081201Z_INC-801_romper.txt), [verificación inicial - FALLO](lab8/evidencia/incidentes/20261220T081302Z_INC-801_verificar.txt)).
- **Pasos del PB-8 seguidos (herramientas y vistas):**
  - *Paso 0 (Clasificar el síntoma):* El síntoma «Las transferencias no terminan» (reloj de arena sin error) nos encamina al **Apartado A (Alguien espera)**.
  - *Herramientas ejecutadas:* Ejecutamos **`t8 bloqueos`**. El árbol de bloqueos reveló que la raíz bloqueadora era la sesión SID **`64,48311`** (usuario `U8`, acción `pantalla`), en estado **`INACTIVE`** tras 414 segundos inactiva. Mantenía retenidas las 3 sesiones activas (SIDs 61, 216 y 221) esperando en `enq: TX - row lock contention` sobre el objeto `CUENTA`.
- **Causa raíz:** Una sesión de usuario (`pantalla`) realizó un `UPDATE` sobre la cuenta 114 y quedó en estado `INACTIVE` sin confirmar (`COMMIT`) ni revertir (`ROLLBACK`). Al estar `MAX_IDLE_BLOCKER_TIME = 0`, la base de datos no liberó la sesión inactiva y paralizó las transferencias concurrentes.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Se ejecutó en SQL*Plus / `FREEPDB1` la orden de finalización inmediata:
  ```sql
  ALTER SYSTEM KILL SESSION '64,48311' IMMEDIATE;
  ```
  *Por qué ese:* Elimina la sesión inactiva bloqueadora, revierte su transacción no confirmada y libera la fila de la cuenta 114, permitiendo que las 3 transferencias en espera procesen y confirmen el saldo a 1 015 €.
- **Verificación (archivo de evidencia con todo OK):** 
  - Inicial ([verificación inicial - FALLO](lab8/evidencia/incidentes/20261220T081302Z_INC-801_verificar.txt)): 3 sesiones colgadas en `enq: TX`, saldo 1000 € y prevención inactiva.
  - Final ([verificación final - OK](lab8/evidencia/incidentes/20261220T082041Z_INC-801_verificar.txt)): todas las comprobaciones devuelven `OK` (0 sesiones esperando, saldo en 1015 € y prevención activa con `MAX_IDLE_BLOCKER_TIME = 5`).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
  Se activó el parámetro de prevención automática de inactivos en 26ai:
  ```sql
  ALTER SYSTEM SET max_idle_blocker_time = 5;
  ```
  *Precio que aceptas:* Se acepta que si un usuario abandona su pantalla con una transacción abierta sin confirmar durante más de 5 minutos, la base de datos terminará su sesión y deshará sus cambios sin guardar, priorizando la operatividad del resto de los usuarios.

## Parte D · Incidente 2 · INC-804
> **Ticket / Síntoma inicial (`incidente8 INC-804 pistas`):**
> **Ticket (Contabilidad, prioridad alta):** «Desde que sistemas "optimizó" la base de datos, el informe de cierre falla con ORA-01555 mientras los lotes de movimientos están en marcha. Los informes de cierre duran hasta 34 minutos.»

> **Guía de resolución paso a paso (Playbook PB-8 E · Caso C05):**
> 
> 1. **Romper (generar avería):**
>    ```bash
>    incidente8 INC-804 romper
>    ```
> 2. **Ver pistas (leer ticket):**
>    ```bash
>    incidente8 INC-804 pistas
>    ```
> 3. **Verificación inicial (esperado FALLO):**
>    ```bash
>    incidente8 INC-804 verificar
>    ```
> 4. **Diagnosticar (Playbook PB-8 E):**
>    - Herramientas: `t8 undo`, `t8 parametros`, `V$UNDOSTAT`
> 5. **Solucionar:**
>    - Ajustar tamaño del tablespace de Undo o retención (`undo_retention` / AUTOEXTEND).
> 6. **Verificar final (esperado OK):**
>    ```bash
>    incidente8 INC-804 verificar
>    ```

- **Síntoma (con números):** El informe de cierre falla con `ORA-01555: snapshot too old` tras 1 fila procesada. Los informes duran hasta 34 minutos (**2 040 segundos**), pero `UNDO_RETENTION` está configurado en solo **300 segundos** (5 min) y el tablespace de Undo de la PDB (`UNDO_L8`) tiene un tamaño fijo de 10 MB sin autoextensión (`AUTOEXTENSIBLE = NO`) ([romper](lab8/evidencia/incidentes/20261220T082422Z_INC-804_romper.txt), [verificación inicial - FALLO](lab8/evidencia/incidentes/20261220T082554Z_INC-804_verificar.txt)).
- **Pasos del PB-8 seguidos (herramientas y vistas):**
  - *Paso 0 (Clasificar el síntoma):* El error `ORA-01555` se clasifica en el **Apartado E (El lector)**.
  - *Herramientas ejecutadas:*
    - **`t8 undo`**: Confirmó `undo_tablespace = UNDO_L8` de 10 MB (`AUTOEXTENSIBLE = NO`) y en `V$UNDOSTAT` (franja 08:15-08:25) registró **`ORA_01555 = 1`** con 6 449 bloques consumidos.
    - **`t8 parametros`**: Confirmó `undo_retention = 300` segundos (5 minutos) y `undo_tablespace = UNDO_L8`, insuficiente frente a los 2 040 segundos del informe.
- **Causa raíz:** `UNDO_RETENTION` está configurado en solo 300 segundos mientras que los informes duran hasta 34 minutos (2 040 s). Al tener el tablespace de Undo un tamaño fijo de 10 MB sin autoextensión (`AUTOEXTENSIBLE = NO`), las transacciones de escritura masivas concurrentes sobrescriben los bloques de Undo antes de que el informe de lectura consistente finalice, provocando la falla con `ORA-01555`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Se ejecutaron en SQL*Plus / `FREEPDB1` las órdenes para habilitar la autoextensión del datafile de Undo y fijar la retención por encima del tiempo del informe:
  ```sql
  ALTER SYSTEM SET undo_retention = 2400;

  DECLARE v VARCHAR2(400);
  BEGIN
    FOR f IN (SELECT file_name FROM dba_data_files WHERE tablespace_name = (SELECT UPPER(value) FROM v$parameter WHERE name = 'undo_tablespace')) LOOP
      v := 'ALTER DATABASE DATAFILE ''' || f.file_name || ''' AUTOEXTEND ON NEXT 50M MAXSIZE 2G';
      EXECUTE IMMEDIATE v;
    END LOOP;
  END;
  /
  ```
  *Por qué ese:* Garantiza que `undo_retention` (2400 s) cubra holgadamente la duración del informe (2040 s) y que el tablespace de Undo de la PDB tenga espacio autoextensible para crecer sin que los escritores sobrescriban los bloques no expirados.
- **Verificación (archivo de evidencia con todo OK):** 
  - Inicial ([verificación inicial - FALLO](lab8/evidencia/incidentes/20261220T082554Z_INC-804_verificar.txt)): fallaba con `ORA-01555`, `UNDO_RETENTION = 300` s y `AUTOEXTENSIBLE = NO`.
  - Final ([verificación final - OK](lab8/evidencia/incidentes/20261220T082955Z_INC-804_verificar.txt)): todas las comprobaciones devuelven `OK` (el informe lee 200,000 filas sin fallar con los lotes en marcha, `UNDO_RETENTION = 2400` s y Undo autoextensible).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
  Ajustar `UNDO_RETENTION` por encima de la consulta más larga (`MAXQUERYLEN` en `V$UNDOSTAT`) y mantener el tablespace de Undo autoextensible.
  *Precio que aceptas:* Se acepta reservar mayor espacio en disco en la PDB para el tablespace de Undo con el objetivo de proteger las lecturas consistentes de larga duración.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

Los casos relacionados con **concurrencia y bloqueos** (como C01 - sesión bloqueadora, C02 - interbloqueo y C04 - actualización perdida) son los que más se parecen a situaciones de entornos reales o prácticas de desarrollo. Son especialmente relevantes porque en su mayoría no se tratan de fallos de código o de sintaxis, sino de problemas de **diseño y gestión de transacciones**. Ahora comprendería la importancia fundamental del control de concurrencia: evitaría dejar transacciones abiertas durante el tiempo de reflexión del usuario, usaría bloqueos pesimistas (`SELECT ... FOR UPDATE`), operaciones atómicas o parámetros de prevención automática como `MAX_IDLE_BLOCKER_TIME = 5` para salvaguardar la operatividad del sistema.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No he realizado ninguno de los casos opcionales sin estrella (C07, C08, C10 o C11) por falta de tiempo en este laboratorio, priorizando completar al 100% todos los casos evaluables ★ y la resolución completa de los dos incidentes asignados (INC-801 e INC-804).
