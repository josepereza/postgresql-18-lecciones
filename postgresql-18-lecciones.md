**PostgreSQL 18**

Guía práctica completa - lecciones compiladas y actualizadas

*Tienda de electrónica · SQL · Administración · PL/pgSQL · Rendimiento*

Edición: noviembre de 2026

| **Contenido:** Compilación de las lecciones disponibles en esta conversación. La numeración original se conserva; no aparece una lección 20 en el hilo disponible. |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|

| **Uso recomendado:** Ejecuta los ejemplos en una base de pruebas PostgreSQL 18. Los objetos lN\_\* están pensados para evitar colisiones entre lecciones. |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|

# Índice temático

Actualización incluida: lecciones 30-60 sobre concurrencia, bloqueos,
eventos, serialización, seguridad avanzada, observabilidad, mantenimiento y SQL avanzado. La
numeración 20 no aparece en el historial disponible y no se inventa.

**Arquitectura, administración y monitorización**

> [<u>Lección 1: Arquitectura y rendimiento: entrada/salida asíncrona
> (AIO)</u>](#lección-1--arquitectura-y-rendimiento-entradasalida-asíncrona-aio)
>
> [<u>Lección 13: Monitorización con
> pg_stat_activity</u>](#lección-13--monitorización-con-pg_stat_activity)
>
> [<u>Lección 14: MVCC, VACUUM y
> ANALYZE</u>](#lección-14--mvcc-vacuum-y-analyze)
>
> [<u>Lección 15: Transacciones, SAVEPOINT y RETURNING
> old/new</u>](#lección-15--transacciones-savepoint-y-returning-oldnew)
>
> [<u>Lección 23: Particionamiento por fecha y partition
> pruning</u>](#lección-23--particionamiento-por-fecha-y-partition-pruning)
>
> [<u>Lección 48: Monitorizar tuplas muertas y comprobar VACUUM</u>](#lección-48--monitorizar-tuplas-muertas-y-comprobar-vacuum)

**Consultas SQL, JOIN, subconsultas y CTE**

> [<u>Lección 2: INNER JOIN y relaciones entre
> tablas</u>](#lección-2--inner-join-y-relaciones-entre-tablas)
>
> [<u>Lección 3: LEFT JOIN, NULL y
> COALESCE</u>](#lección-3--left-join-null-y-coalesce)
>
> [<u>Lección 4: Subconsultas correlacionadas con
> EXISTS</u>](#lección-4--subconsultas-correlacionadas-con-exists)
>
> [<u>Lección 5: CTE con WITH para dividir consultas
> complejas</u>](#lección-5--cte-con-with-para-dividir-consultas-complejas)
>
> [<u>Lección 29: CTE recursiva para
> jerarquías</u>](#lección-29--cte-recursiva-para-jerarquías)
>
> [<u>Lección 41: Sincronizar inventario con MERGE ... RETURNING</u>](#lección-41--sincronizar-inventario-con-merge--returning)
>
> [<u>Lección 47: LEFT JOIN LATERAL para el mejor detalle por pedido</u>](#lección-47--left-join-lateral-para-el-mejor-detalle-por-pedido)
>
> [<u>Lección 50: Informes con GROUPING SETS y subtotales</u>](#lección-50--informes-con-grouping-sets-y-subtotales)
>
> [<u>Lección 58: El último pedido por cliente con DISTINCT ON</u>](#lección-58--el-último-pedido-por-cliente-con-distinct-on)

**Funciones de ventana**

> [<u>Lección 6: ROW_NUMBER(), RANK() y PARTITION
> BY</u>](#lección-6--row_number-rank-y-partition-by)
>
> [<u>Lección 7: Marcos ROWS y
> acumulados</u>](#lección-7--marcos-rows-y-acumulados)
>
> [<u>Lección 24: Marcos GROUPS y
> EXCLUDE</u>](#lección-24--marcos-groups-y-exclude)
>
> [<u>Lección 45: Ventanas móviles por tiempo con RANGE</u>](#lección-45--ventanas-móviles-por-tiempo-con-range)
>
> [<u>Lección 51: LAST_VALUE y el marco completo de la partición</u>](#lección-51--last_value-y-el-marco-completo-de-la-partición)

**Índices, EXPLAIN y rendimiento**

> [<u>Lección 8: Índices B-tree y lectura básica de
> EXPLAIN</u>](#lección-8--índices-b-tree-y-lectura-básica-de-explain)
>
> [<u>Lección 21: EXPLAIN ANALYZE: estimado vs
> real</u>](#lección-21--explain-analyze-estimado-vs-real)
>
> [<u>Lección 44: Índices parciales y consultas cubiertas</u>](#lección-44--índices-parciales-y-consultas-cubiertas)
>
> [<u>Lección 52: B-tree skip scan en PostgreSQL 18</u>](#lección-52--b-tree-skip-scan-en-postgresql-18)
>
> [<u>Lección 53: INCLUDE, Index Only Scan y mapa de visibilidad</u>](#lección-53--include-index-only-scan-y-mapa-de-visibilidad)
>
> [<u>Lección 59: Estadísticas multicolumna con CREATE STATISTICS</u>](#lección-59--estadísticas-multicolumna-con-create-statistics)

**Roles, permisos y seguridad**

> [<u>Lección 9: Roles, permisos y mínimo
> privilegio</u>](#lección-9--roles-permisos-y-mínimo-privilegio)
>
> [<u>Lección 22: Row-Level Security (RLS) en un
> SaaS</u>](#lección-22--row-level-security-rls-en-un-saas)
>
> [<u>Lección 42: Permisos futuros con ALTER DEFAULT PRIVILEGES</u>](#lección-42--permisos-futuros-con-alter-default-privileges)
>
> [<u>Lección 46: Privilegios por columna y SET ROLE</u>](#lección-46--privilegios-por-columna-y-set-role)
>
> [<u>Lección 54: Membresías de rol con INHERIT y SET</u>](#lección-54--membresías-de-rol-con-inherit-y-set)

**PL/pgSQL: funciones, procedimientos y triggers**

> [<u>Lección 10: Funciones PL/pgSQL</u>](#lección-10--funciones-plpgsql)
>
> [<u>Lección 11: Procedimientos almacenados con
> CALL</u>](#lección-11--procedimientos-almacenados-con-call)
>
> [<u>Lección 12: Triggers para controlar el
> stock</u>](#lección-12--triggers-para-controlar-el-stock)
>
> [<u>Lección 43: Triggers por sentencia con tablas de
> transición</u>](#lección-43--triggers-por-sentencia-con-tablas-de-transición)
>
> [<u>Lección 49: Operaciones atómicas con GET DIAGNOSTICS y EXCEPTION</u>](#lección-49--operaciones-atómicas-con-get-diagnostics-y-exception)
>
> [<u>Lección 55: Funciones tabulares con RETURNS TABLE y RETURN QUERY</u>](#lección-55--funciones-tabulares-con-returns-table-y-return-query)
>
> [<u>Lección 56: Procedimientos por lotes con COMMIT AND CHAIN</u>](#lección-56--procedimientos-por-lotes-con-commit-and-chain)
>
> [<u>Lección 57: Auditoría con TG_OP, OLD, NEW y WHEN</u>](#lección-57--auditoría-con-tg_op-old-new-y-when)

**Funciones y modelado específicos de PostgreSQL 18**

> [<u>Lección 16: Columnas generadas
> virtuales</u>](#lección-16--columnas-generadas-virtuales)
>
> [<u>Lección 17: UUIDv7: identificadores ordenables por
> tiempo</u>](#lección-17--uuidv7-identificadores-ordenables-por-tiempo)
>
> [<u>Lección 18: Periodos sin solapamiento con WITHOUT
> OVERLAPS</u>](#lección-18--periodos-sin-solapamiento-con-without-overlaps)
>
> [<u>Lección 19: Claves foráneas temporales con
> PERIOD</u>](#lección-19--claves-foráneas-temporales-con-period)
>
> [<u>Lección 25: COPY tolerante a errores:
> REJECT_LIMIT</u>](#lección-25--copy-tolerante-a-errores-reject_limit)
>
> [<u>Lección 26: Vistas materializadas para
> informes</u>](#lección-26--vistas-materializadas-para-informes)
>
> [<u>Lección 27: Búsquedas Unicode con
> casefold()</u>](#lección-27--búsquedas-unicode-con-casefold)
>
> [<u>Lección 28: Búsqueda aproximada con
> pg_trgm</u>](#lección-28--búsqueda-aproximada-con-pg_trgm)

**Concurrencia, bloqueos y eventos**

> [<u>Lección 30: Colas de trabajo con FOR UPDATE SKIP LOCKED</u>](#lección-30--colas-de-trabajo-con-for-update-skip-locked)
>
> [<u>Lección 31: Diagnóstico de bloqueos con pg_stat_activity y pg_locks</u>](#lección-31--diagnóstico-de-bloqueos-con-pg_stat_activity-y-pg_locks)
>
> [<u>Lección 32: Avisos en tiempo real con LISTEN, NOTIFY y triggers</u>](#lección-32--avisos-en-tiempo-real-con-listen-notify-y-triggers)
>
> [<u>Lección 33: Patrón transactional outbox</u>](#lección-33--patrón-transactional-outbox)
>
> [<u>Lección 34: Aislamiento SERIALIZABLE y reintentos</u>](#lección-34--aislamiento-serializable-y-reintentos)
>
> [<u>Lección 60: Bloqueos consultivos transaccionales</u>](#lección-60--bloqueos-consultivos-transaccionales)

**Seguridad avanzada y APIs de base de datos**

> [<u>Lección 35: API segura con SECURITY DEFINER</u>](#lección-35--api-segura-con-security-definer)

**Observabilidad y rendimiento avanzado**

> [<u>Lección 36: Memoria de planificación y ejecución con EXPLAIN</u>](#lección-36--memoria-de-planificación-y-ejecución-con-explain)
>
> [<u>Lección 37: Encontrar consultas costosas con pg_stat_statements</u>](#lección-37--encontrar-consultas-costosas-con-pg_stat_statements)
>
> [<u>Lección 38: Medir ANALYZE y detectar estadísticas desactualizadas</u>](#lección-38--medir-analyze-y-detectar-estadísticas-desactualizadas)
>
> [<u>Lección 39: E/S por sesión con pg_stat_get_backend_io()</u>](#lección-39--es-por-sesión-con-pg_stat_get_backend_io)
>
> [<u>Lección 40: WAL generado por sesión con pg_stat_get_backend_wal()</u>](#lección-40--wal-generado-por-sesión-con-pg_stat_get_backend_wal)

# Arquitectura, administración y monitorización

Este bloque agrupa las lecciones relacionadas para estudiar el tema de
forma progresiva.

## Lección 1 · Arquitectura y rendimiento: entrada/salida asíncrona (AIO)

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

PostgreSQL 18 incorpora una infraestructura de E/S asíncrona que permite
solapar varias operaciones de lectura. El parámetro io_method controla
el método de E/S y permite usar worker, sync o io_uring cuando está
disponible.

### Ejemplo ejecutable

SHOW server_version;  
SHOW io_method;  
SHOW effective_io_concurrency;  
  
SELECT name, setting, unit, context  
FROM pg_settings  
WHERE name IN ('io_method','io_workers','effective_io_concurrency')  
ORDER BY name;

### Resultado esperado

| **Comprobación:** Debes ver una versión 18.x. io_method mostrará el método activo; el valor exacto depende de cómo se haya compilado y configurado el servidor. |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Explica qué diferencia práctica hay entre un método síncrono y uno
asíncrono cuando PostgreSQL necesita leer muchos bloques del
almacenamiento.

### Solución explicada

En el método síncrono una operación espera a que termine la anterior. En
AIO PostgreSQL puede emitir varias solicitudes y aprovechar mejor el
dispositivo, reduciendo tiempos muertos. La mejora real depende del
almacenamiento y del plan de ejecución.

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18: nueva infraestructura AIO y parámetros asociados. No toda consulta se acelera automáticamente. |
|---------------------------------------------------------------------------------------------------------------------------------------|

## Lección 13 · Monitorización con pg_stat_activity

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

pg_stat_activity muestra una fila por proceso de servidor y permite ver
usuario, aplicación, estado, consulta y eventos de espera.

### Ejemplo ejecutable

SET application_name='tienda_monitor';  
  
SELECT
pid,datname,usename,application_name,state,wait_event_type,wait_event  
FROM pg_stat_activity  
WHERE pid=pg_backend_pid();  
  
SELECT pid,usename,now()-query_start AS
duracion,wait_event_type,wait_event  
FROM pg_stat_activity  
WHERE state='active' AND pid\<\>pg_backend_pid()  
ORDER BY query_start;

### Resultado esperado

| **Comprobación:** Tu sesión debe aparecer con application_name = tienda_monitor. Los demás resultados dependen de la actividad real del servidor. |
|---------------------------------------------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Cuenta cuántos procesos bloquean tu sesión.

### Solución explicada

SELECT cardinality(pg_blocking_pids(pg_backend_pid()));

### PostgreSQL 18

| **Versión:** pg_stat_activity no es nuevo. PostgreSQL 18 añade funciones/vistas relacionadas con NUMA cuando el servidor lo soporta. |
|--------------------------------------------------------------------------------------------------------------------------------------|

## Lección 14 · MVCC, VACUUM y ANALYZE

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

MVCC conserva versiones de filas para mantener consistencia entre
transacciones. VACUUM permite reutilizar versiones muertas y ANALYZE
actualiza estadísticas.

### Ejemplo ejecutable

CREATE TEMP TABLE l14_productos(id int PRIMARY KEY,stock int);  
INSERT INTO l14_productos SELECT n,n%20 FROM generate_series(1,10000)
n;  
DELETE FROM l14_productos WHERE id\<=8000;  
VACUUM (ANALYZE) l14_productos;  
SELECT COUNT(\*) AS filas FROM l14_productos;  
SELECT reltuples::bigint FROM pg_class WHERE
oid='l14_productos'::regclass;

### Resultado esperado

| **Comprobación:** COUNT(\*) = 2000. reltuples será aproximadamente 2000 después de ANALYZE. |
|---------------------------------------------------------------------------------------------|

### Ejercicio práctico

Elimina stock=0, ejecuta VACUUM ANALYZE y comprueba cuántas filas
quedan.

### Solución explicada

Quedarán 1900 filas. VACUUM normal no suele reducir el archivo en disco;
deja el espacio reutilizable.

### PostgreSQL 18

| **Versión:** MVCC y VACUUM son históricos. PostgreSQL 18 habilita checksums de páginas por defecto en clústeres nuevos creados con initdb. |
|--------------------------------------------------------------------------------------------------------------------------------------------|

## Lección 48 · Monitorizar tuplas muertas y comprobar VACUUM

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Un `UPDATE` no sobrescribe físicamente una fila: MVCC crea una versión
nueva y deja la anterior como tupla muerta cuando ya no es visible. La
vista `pg_stat_user_tables` permite vigilar estimaciones como
`n_live_tup`, `n_dead_tup` y las fechas de `VACUUM` y `ANALYZE`.

### Datos mínimos y ejemplo ejecutable

```sql
DROP TABLE IF EXISTS l48_pedidos;

CREATE TABLE l48_pedidos (
    pedido_id  integer PRIMARY KEY,
    cliente_id integer NOT NULL,
    estado     text NOT NULL
               CHECK (estado IN ('pendiente', 'enviado'))
);

INSERT INTO l48_pedidos
SELECT g, ((g - 1) % 100) + 1, 'pendiente'
FROM generate_series(1, 1000) AS g;

ANALYZE l48_pedidos;

UPDATE l48_pedidos
SET estado = 'enviado'
WHERE pedido_id <= 200;

ANALYZE l48_pedidos;

SELECT count(*) AS total,
       count(*) FILTER (WHERE estado = 'enviado') AS enviados,
       count(*) FILTER (WHERE estado = 'pendiente') AS pendientes
FROM l48_pedidos;
```

### Resultado exacto de los datos

| total | enviados | pendientes |
|---:|---:|---:|
| 1000 | 200 | 800 |

Consulta ahora las estadísticas:

```sql
SELECT pg_stat_clear_snapshot();

SELECT relname,
       n_live_tup,
       n_dead_tup,
       round(100.0 * n_dead_tup /
             NULLIF(n_live_tup + n_dead_tup, 0), 2) AS pct_muertas,
       last_analyze IS NOT NULL AS analizada,
       last_vacuum
FROM pg_stat_user_tables
WHERE relname = 'l48_pedidos';
```

### Resultado esperado de la monitorización

Debe aparecer una fila para `l48_pedidos`, con `analizada = true`, unas
1000 filas vivas y alrededor de 200 muertas; el porcentaje orientativo es
16,67 %. `last_vacuum` será normalmente `NULL` antes del ejercicio. Estas
cifras son estimaciones acumuladas: pueden tardar aproximadamente un
segundo en actualizarse y no deben compararse como si fueran un `count(*)`
exacto.

### Ejercicio práctico

1. Ejecuta mantenimiento manual sobre la tabla.
2. Comprueba que PostgreSQL registró el `VACUUM` y que la estimación de
   tuplas muertas disminuyó.
3. Consulta el límite nuevo de PostgreSQL 18 para el umbral de autovacuum.

### Solución explicada paso a paso

```sql
-- Paso 1. Debe ejecutarse fuera de BEGIN/COMMIT.
VACUUM (ANALYZE) l48_pedidos;

-- Paso 2. Descarta una posible instantánea estadística anterior.
SELECT pg_stat_clear_snapshot();

SELECT relname,
       n_live_tup,
       n_dead_tup,
       last_vacuum IS NOT NULL AS vacuum_manual_registrado,
       vacuum_count,
       analyze_count
FROM pg_stat_user_tables
WHERE relname = 'l48_pedidos';

-- Paso 3. Parámetro incorporado en PostgreSQL 18.
SHOW autovacuum_vacuum_max_threshold;
```

Resultado esperado: `vacuum_manual_registrado = true`, `vacuum_count >= 1`
y `n_dead_tup` normalmente igual o muy próximo a 0. `n_live_tup` seguirá
cerca de 1000 porque `VACUUM` retira versiones antiguas, no los pedidos
vigentes. El valor predeterminado de
`autovacuum_vacuum_max_threshold` es `100000000`; un administrador puede
cambiarlo globalmente o por tabla.

### PostgreSQL 18 y buenas prácticas

`pg_stat_user_tables`, MVCC, `VACUUM` y `ANALYZE` ya existían antes de
PostgreSQL 18. La novedad de la versión 18 es
`autovacuum_vacuum_max_threshold`: limita el umbral calculado como el
mínimo entre ese máximo y
`autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor * filas`.

- No desactives autovacuum como solución habitual.
- No lances `VACUUM FULL` automáticamente: reescribe la tabla y necesita
  un bloqueo más fuerte.
- No tomes decisiones por una sola lectura; observa tendencias y
  transacciones largas que puedan impedir la limpieza.
- `VACUUM` no puede ejecutarse dentro de un bloque de transacción.

## Lección 15 · Transacciones, SAVEPOINT y RETURNING old/new

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

BEGIN/COMMIT agrupan operaciones. SAVEPOINT permite deshacer solo una
parte. PostgreSQL 18 amplía RETURNING para exponer valores old/new
explícitamente.

### Ejemplo ejecutable

CREATE TEMP TABLE l15_productos(id int PRIMARY KEY,nombre text,stock
int);  
INSERT INTO l15_productos VALUES (1,'Teclado',5);  
BEGIN;  
SAVEPOINT antes;  
UPDATE l15_productos  
SET stock=stock-2  
WHERE id=1 AND stock\>=2  
RETURNING nombre,old.stock AS anterior,new.stock AS nuevo;  
ROLLBACK TO SAVEPOINT antes;  
SELECT \* FROM l15_productos;  
COMMIT;

### Resultado esperado

| **Comprobación:** RETURNING muestra 5 -\> 3, pero después del ROLLBACK TO SAVEPOINT el stock vuelve a 5. |
|----------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Crea una transacción que inserte un pedido, descuente stock y luego la
cancele completamente.

### Solución explicada

Usa BEGIN, realiza las operaciones y termina con ROLLBACK. Ningún cambio
debe permanecer.

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18: referencias old/new explícitas en RETURNING para DML. |
|----------------------------------------------------------------------------------------------|

## Lección 23 · Particionamiento por fecha y partition pruning

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

El particionamiento divide físicamente una tabla grande. El pruning
elimina del plan las particiones imposibles según el filtro.

### Ejemplo ejecutable

CREATE TABLE l23_pedidos(id int,fecha date,total numeric(10,2),PRIMARY
KEY(id,fecha)) PARTITION BY RANGE(fecha);  
CREATE TABLE l23_2026_01 PARTITION OF l23_pedidos FOR VALUES FROM
('2026-01-01') TO ('2026-02-01');  
CREATE TABLE l23_2026_02 PARTITION OF l23_pedidos FOR VALUES FROM
('2026-02-01') TO ('2026-03-01');  
INSERT INTO l23_pedidos VALUES
(1,'2026-01-10',100),(2,'2026-02-10',200);  
EXPLAIN (COSTS OFF) SELECT \* FROM l23_pedidos WHERE
fecha\>='2026-02-01' AND fecha\<'2026-03-01';

### Resultado esperado

| **Comprobación:** El plan debe considerar solo la partición l23_2026_02 cuando enable_partition_pruning=on. |
|-------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Añade una partición de marzo e inserta un pedido del 5 de marzo.

### Solución explicada

Crea FOR VALUES FROM ('2026-03-01') TO ('2026-04-01'); inserta en la
tabla padre y verifica tableoid.

### PostgreSQL 18

| **Versión:** El particionamiento ya existía; PostgreSQL 18 mejora planificación/costes para tablas con muchas particiones. |
|----------------------------------------------------------------------------------------------------------------------------|

# Consultas SQL, JOIN, subconsultas y CTE

Este bloque agrupa las lecciones relacionadas para estudiar el tema de
forma progresiva.

## Lección 2 · INNER JOIN y relaciones entre tablas

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

INNER JOIN combina filas que tienen coincidencia en ambas tablas. Es la
base para reconstruir la información normalizada de clientes, pedidos,
productos y líneas.

### Ejemplo ejecutable

CREATE TEMP TABLE l2_clientes(cliente_id int PRIMARY KEY,nombre text);  
CREATE TEMP TABLE l2_pedidos(pedido_id int PRIMARY KEY,cliente_id int
REFERENCES l2_clientes);  
CREATE TEMP TABLE l2_lineas(pedido_id int REFERENCES l2_pedidos,producto
text,cantidad int,precio numeric(10,2));  
INSERT INTO l2_clientes VALUES (1,'Ana'),(2,'Luis');  
INSERT INTO l2_pedidos VALUES (101,1),(102,2);  
INSERT INTO l2_lineas VALUES
(101,'Teclado',2,50),(101,'Ratón',1,25),(102,'Monitor',1,300);  
  
SELECT c.nombre,p.pedido_id,SUM(l.cantidad\*l.precio) AS total  
FROM l2_pedidos p  
JOIN l2_clientes c ON c.cliente_id=p.cliente_id  
JOIN l2_lineas l ON l.pedido_id=p.pedido_id  
GROUP BY c.nombre,p.pedido_id  
ORDER BY p.pedido_id;

### Resultado esperado

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Comprobación:</strong> Ana | 101 | 125.00<br />
Luis | 102 | 300.00</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### Ejercicio práctico

Añade una columna con el número total de unidades de cada pedido.

### Solución explicada

Añade SUM(l.cantidad) AS unidades al SELECT. Como ya agrupamos por
pedido, la suma se calcula dentro de cada pedido.

### PostgreSQL 18

| **Versión:** JOIN y claves foráneas no son novedades de PostgreSQL 18. |
|------------------------------------------------------------------------|

## Lección 3 · LEFT JOIN, NULL y COALESCE

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

LEFT JOIN conserva todas las filas de la tabla izquierda aunque no
exista coincidencia. COALESCE permite sustituir NULL por un valor
alternativo, por ejemplo 0.

### Ejemplo ejecutable

CREATE TEMP TABLE l3_clientes(id int PRIMARY KEY,nombre text);  
CREATE TEMP TABLE l3_pedidos(id int PRIMARY KEY,cliente_id int
REFERENCES l3_clientes,total numeric(10,2));  
INSERT INTO l3_clientes VALUES (1,'Ana'),(2,'Luis'),(3,'Marta');  
INSERT INTO l3_pedidos VALUES (101,1,125),(102,2,300);  
  
SELECT c.nombre,COUNT(p.id) AS pedidos,COALESCE(SUM(p.total),0) AS
total  
FROM l3_clientes c  
LEFT JOIN l3_pedidos p ON p.cliente_id=c.id  
GROUP BY c.id,c.nombre  
ORDER BY c.id;

### Resultado esperado

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Comprobación:</strong> Ana | 1 | 125.00<br />
Luis | 1 | 300.00<br />
Marta | 0 | 0</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### Ejercicio práctico

Muestra todos los productos y sus unidades vendidas, incluyendo
productos nunca vendidos con 0.

### Solución explicada

Coloca productos a la izquierda, usa LEFT JOIN con líneas de pedido y
COALESCE(SUM(cantidad),0).

### PostgreSQL 18

| **Versión:** LEFT JOIN y COALESCE son conceptos consolidados anteriores a PostgreSQL 18. |
|------------------------------------------------------------------------------------------|

## Lección 4 · Subconsultas correlacionadas con EXISTS

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

EXISTS responde si la subconsulta produce al menos una fila. Es muy útil
para “clientes con pedidos” o “productos nunca vendidos”.

### Ejemplo ejecutable

CREATE TEMP TABLE l4_clientes(id int PRIMARY KEY,nombre text);  
CREATE TEMP TABLE l4_pedidos(id int PRIMARY KEY,cliente_id int
REFERENCES l4_clientes);  
INSERT INTO l4_clientes VALUES (1,'Ana'),(2,'Luis'),(3,'Marta');  
INSERT INTO l4_pedidos VALUES (101,1),(102,2);  
  
SELECT c.nombre  
FROM l4_clientes c  
WHERE EXISTS (  
SELECT 1 FROM l4_pedidos p  
WHERE p.cliente_id=c.id  
)  
ORDER BY c.id;

### Resultado esperado

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Comprobación:</strong> Ana<br />
Luis</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### Ejercicio práctico

Devuelve los clientes que no han realizado pedidos.

### Solución explicada

Cambia EXISTS por NOT EXISTS. Marta será el único resultado.

### PostgreSQL 18

| **Versión:** EXISTS y NOT EXISTS no son novedades de PostgreSQL 18. |
|---------------------------------------------------------------------|

## Lección 5 · CTE con WITH para dividir consultas complejas

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Una CTE da nombre a un resultado intermedio durante una consulta. Mejora
la legibilidad y permite reutilizar cálculos como totales por pedido.

### Ejemplo ejecutable

CREATE TEMP TABLE l5_lineas(pedido_id int,cantidad int,precio
numeric(10,2));  
INSERT INTO l5_lineas VALUES
(101,2,50),(101,1,25),(102,1,300),(103,1,80);  
  
WITH totales AS (  
SELECT pedido_id,SUM(cantidad\*precio) AS total  
FROM l5_lineas  
GROUP BY pedido_id  
)  
SELECT pedido_id,total  
FROM totales  
WHERE total \> (SELECT AVG(total) FROM totales)  
ORDER BY pedido_id;

### Resultado esperado

| **Comprobación:** 102 \| 300.00 |
|---------------------------------|

### Ejercicio práctico

Devuelve el pedido con el menor total utilizando la misma CTE.

### Solución explicada

Ordena total ASC y usa LIMIT 1, o compara con MIN(total).

### PostgreSQL 18

| **Versión:** Las CTE existen desde versiones antiguas. PostgreSQL puede integrar CTE no materializadas en el plan cuando es seguro. |
|-------------------------------------------------------------------------------------------------------------------------------------|

## Lección 29 · CTE recursiva para jerarquías

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

WITH RECURSIVE permite recorrer árboles de profundidad variable:
categorías, organigramas o dependencias. Conviene protegerse contra
ciclos.

### Ejemplo ejecutable

CREATE TEMP TABLE l29_cat(id int PRIMARY KEY,nombre text,padre_id int
REFERENCES l29_cat);  
INSERT INTO l29_cat VALUES
(1,'Electrónica',NULL),(2,'Ordenadores',1),(3,'Accesorios',1),(4,'Portátiles',2),(5,'Teclados',3),(6,'Ratones',3);  
  
WITH RECURSIVE arbol AS (  
SELECT id,nombre,padre_id,0 nivel,ARRAY\[id\] ruta FROM l29_cat WHERE
padre_id IS NULL  
UNION ALL  
SELECT c.id,c.nombre,c.padre_id,a.nivel+1,a.ruta\|\|c.id  
FROM l29_cat c JOIN arbol a ON c.padre_id=a.id  
WHERE NOT c.id=ANY(a.ruta)  
)  
SELECT repeat(' ',nivel)\|\|nombre AS categoria,nivel,ruta  
FROM arbol ORDER BY ruta;

### Resultado esperado

| **Comprobación:** Electrónica -\> Ordenadores -\> Portátiles; Electrónica -\> Accesorios -\> Teclados/Ratones. |
|----------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Obtén todas las subcategorías de Accesorios y suma el stock de sus
productos.

### Solución explicada

Usa una CTE recursiva que empiece en id=3 y JOIN final con productos;
suma el stock de todas las categorías alcanzadas.

### PostgreSQL 18

| **Versión:** Las CTE recursivas y CYCLE ya existían. PostgreSQL 18 mejora observabilidad de nodos relacionados en EXPLAIN. |
|----------------------------------------------------------------------------------------------------------------------------|

## Lección 41 · Sincronizar inventario con MERGE ... RETURNING

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

`MERGE` compara una fuente con una tabla destino y decide, fila por fila, si
debe insertar, actualizar, eliminar o no hacer nada. PostgreSQL 18 permite
añadir `RETURNING`, usar `merge_action()` y consultar explícitamente los valores
`OLD` y `NEW`. Así podemos sincronizar inventario y saber en la misma sentencia
qué ocurrió.

### Datos mínimos

```sql
DROP TABLE IF EXISTS l41_importacion;
DROP TABLE IF EXISTS l41_productos;

CREATE TABLE l41_productos (
    sku     text PRIMARY KEY,
    nombre  text NOT NULL,
    precio  numeric(10,2) NOT NULL,
    stock   integer NOT NULL CHECK (stock >= 0)
);

CREATE TABLE l41_importacion (
    sku     text PRIMARY KEY,
    nombre  text NOT NULL,
    precio  numeric(10,2) NOT NULL,
    stock   integer NOT NULL CHECK (stock >= 0)
);

INSERT INTO l41_productos VALUES
    ('T-100', 'Teclado', 79.00, 5),
    ('R-200', 'Ratón',   39.00, 10);

INSERT INTO l41_importacion VALUES
    ('T-100', 'Teclado mecánico', 89.00, 8),
    ('M-300', 'Monitor 27',       249.00, 4);
```

### Ejemplo ejecutable

```sql
MERGE INTO l41_productos AS p
USING l41_importacion AS i
ON p.sku = i.sku
WHEN MATCHED THEN
    UPDATE SET nombre = i.nombre,
               precio = i.precio,
               stock = i.stock
WHEN NOT MATCHED THEN
    INSERT (sku, nombre, precio, stock)
    VALUES (i.sku, i.nombre, i.precio, i.stock)
RETURNING merge_action() AS accion,
          new.sku,
          old.precio AS precio_anterior,
          new.precio AS precio_nuevo,
          old.stock AS stock_anterior,
          new.stock AS stock_nuevo;
```

### Resultado esperado

El orden de las filas no está garantizado, pero el contenido será:

| accion | sku | precio_anterior | precio_nuevo | stock_anterior | stock_nuevo |
|---|---|---:|---:|---:|---:|
| UPDATE | T-100 | 79.00 | 89.00 | 5 | 8 |
| INSERT | M-300 | NULL | 249.00 | NULL | 4 |

Para una inserción no existe una fila anterior, por eso los campos `OLD` son
`NULL`.

### Ejercicio práctico

Recibe una segunda importación: el ratón desaparece del catálogo porque llega
con stock cero, mientras que se incorpora un portátil nuevo. Resuélvelo con un
solo `MERGE` y muestra la acción efectuada.

### Solución explicada paso a paso

1. Sustituye los datos de importación.

```sql
TRUNCATE l41_importacion;

INSERT INTO l41_importacion VALUES
    ('R-200', 'Ratón',    39.00, 0),
    ('P-400', 'Portátil', 899.00, 2);
```

2. Coloca primero la condición específica que elimina stock cero. Las cláusulas
`WHEN` se evalúan en el orden escrito y se ejecuta como máximo una acción por
fila candidata.

```sql
MERGE INTO l41_productos AS p
USING l41_importacion AS i
ON p.sku = i.sku
WHEN MATCHED AND i.stock = 0 THEN
    DELETE
WHEN MATCHED THEN
    UPDATE SET nombre = i.nombre,
               precio = i.precio,
               stock = i.stock
WHEN NOT MATCHED AND i.stock > 0 THEN
    INSERT (sku, nombre, precio, stock)
    VALUES (i.sku, i.nombre, i.precio, i.stock)
RETURNING merge_action() AS accion,
          COALESCE(old.sku, new.sku) AS sku,
          old.stock AS stock_anterior,
          new.stock AS stock_nuevo;
```

Resultado esperado, en cualquier orden:

| accion | sku | stock_anterior | stock_nuevo |
|---|---|---:|---:|
| DELETE | R-200 | 10 | NULL |
| INSERT | P-400 | NULL | 2 |

3. Comprueba el inventario final.

```sql
SELECT sku, nombre, precio, stock
FROM l41_productos
ORDER BY sku;
```

Resultado esperado:

| sku | nombre | precio | stock |
|---|---|---:|---:|
| M-300 | Monitor 27 | 249.00 | 4 |
| P-400 | Portátil | 899.00 | 2 |
| T-100 | Teclado mecánico | 89.00 | 8 |

### Buena práctica

Asegura que cada fila de la fuente coincida como máximo con una fila destino;
una clave primaria en `sku` evita ambigüedades. No uses `MERGE` para ocultar
reglas de negocio difíciles de revisar: mantén las condiciones específicas
antes que las generales y prueba siempre los casos de inserción, actualización
y eliminación.

### PostgreSQL 18: novedad frente a concepto existente

- `MERGE` ya existía en versiones anteriores de PostgreSQL.
- PostgreSQL 18 añade `MERGE ... RETURNING` y `merge_action()`, que devuelve
  `INSERT`, `UPDATE` o `DELETE` para cada fila procesada.
- PostgreSQL 18 permite usar `OLD` y `NEW` explícitamente en `RETURNING` para
  comparar el valor anterior con el nuevo.

Documentación oficial: [MERGE](https://www.postgresql.org/docs/18/sql-merge.html),
[funciones auxiliares de MERGE](https://www.postgresql.org/docs/18/functions-merge-support.html)
y [RETURNING](https://www.postgresql.org/docs/18/dml-returning.html).

## Lección 47 · LEFT JOIN LATERAL para el mejor detalle por pedido

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Obtener la línea de mayor importe de cada pedido mediante una subconsulta que
puede utilizar el `pedido_id` de la fila que está procesando.

`LATERAL` hace que una subconsulta situada en `FROM` pueda referirse a las
tablas escritas antes que ella. Se evalúa para cada fila de esas tablas.

### Datos mínimos

La tercera compra todavía no tiene líneas para mostrar por qué usamos
`LEFT JOIN LATERAL` en vez de un `JOIN LATERAL` interno.

```sql
DROP TABLE IF EXISTS l47_lineas_pedido;
DROP TABLE IF EXISTS l47_pedidos;

CREATE TABLE l47_pedidos (
    pedido_id integer PRIMARY KEY,
    cliente text NOT NULL
);

CREATE TABLE l47_lineas_pedido (
    linea_id integer PRIMARY KEY,
    pedido_id integer NOT NULL
        REFERENCES l47_pedidos(pedido_id),
    producto text NOT NULL,
    cantidad integer NOT NULL CHECK (cantidad > 0),
    precio_unitario numeric(10,2) NOT NULL
        CHECK (precio_unitario >= 0)
);

INSERT INTO l47_pedidos VALUES
    (101, 'Ana'),
    (102, 'Bruno'),
    (103, 'Carla');

INSERT INTO l47_lineas_pedido VALUES
    (1, 101, 'Teclado', 2, 50.00),
    (2, 101, 'Ratón',   1, 30.00),
    (3, 102, 'Monitor', 1, 200.00),
    (4, 102, 'Cable',   3, 10.00);
```

### Línea más valiosa de cada pedido

```sql
SELECT p.pedido_id,
       p.cliente,
       mejor.producto,
       coalesce(mejor.subtotal, 0) AS mayor_subtotal
FROM l47_pedidos AS p
LEFT JOIN LATERAL (
    SELECT l.producto,
           l.cantidad * l.precio_unitario AS subtotal
    FROM l47_lineas_pedido AS l
    WHERE l.pedido_id = p.pedido_id
    ORDER BY subtotal DESC, l.linea_id
    LIMIT 1
) AS mejor ON true
ORDER BY p.pedido_id;
```

Resultado esperado:

| pedido_id | cliente | producto | mayor_subtotal |
|---:|---|---|---:|
| 101 | Ana | Teclado | 100.00 |
| 102 | Bruno | Monitor | 200.00 |
| 103 | Carla | NULL | 0 |

La subconsulta usa `p.pedido_id`, algo que no sería posible en ese punto sin
`LATERAL`. Para cada pedido:

1. busca únicamente sus líneas;
2. calcula el subtotal;
3. las ordena de mayor a menor;
4. conserva una con `LIMIT 1`.

`ON true` indica que no hace falta otra condición de unión: la correlación ya
está dentro de la subconsulta. Al ser un `LEFT JOIN`, Carla permanece en el
resultado aunque su subconsulta no devuelva filas.

### Ejercicio práctico

Devuelve las dos líneas más valiosas de cada pedido. Conserva también los
pedidos sin líneas.

### Solución paso a paso

1. Mantén la correlación `l.pedido_id = p.pedido_id`.
2. Cambia `LIMIT 1` por `LIMIT 2`.
3. Incluye `linea_id` como segundo criterio para obtener un orden estable en
   caso de empate.

```sql
SELECT p.pedido_id,
       p.cliente,
       top_lineas.producto,
       coalesce(top_lineas.subtotal, 0) AS subtotal
FROM l47_pedidos AS p
LEFT JOIN LATERAL (
    SELECT l.producto,
           l.cantidad * l.precio_unitario AS subtotal,
           l.linea_id
    FROM l47_lineas_pedido AS l
    WHERE l.pedido_id = p.pedido_id
    ORDER BY subtotal DESC, l.linea_id
    LIMIT 2
) AS top_lineas ON true
ORDER BY p.pedido_id,
         top_lineas.subtotal DESC NULLS LAST,
         top_lineas.linea_id;
```

Resultado esperado:

| pedido_id | cliente | producto | subtotal |
|---:|---|---|---:|
| 101 | Ana | Teclado | 100.00 |
| 101 | Ana | Ratón | 30.00 |
| 102 | Bruno | Monitor | 200.00 |
| 102 | Bruno | Cable | 30.00 |
| 103 | Carla | NULL | 0 |

### Matices y buenas prácticas

- Usa `LEFT JOIN LATERAL` cuando deban conservarse filas cuyo cálculo lateral
  no produzca resultados. Un `CROSS JOIN LATERAL` o `JOIN LATERAL` interno
  eliminaría el pedido vacío.
- Añade un criterio de desempate al usar `ORDER BY ... LIMIT`.
- Para muchos pedidos, este patrón se beneficia de un índice que permita
  localizar rápidamente sus líneas:

```sql
CREATE INDEX l47_lineas_pedido_id_idx
ON l47_lineas_pedido (pedido_id);
```

- Revisa el plan con `EXPLAIN (ANALYZE, BUFFERS)` en datos reales. Una
  subconsulta lateral puede ejecutarse repetidamente, una vez por cada fila de
  la tabla izquierda.
- Para obtener un único máximo global no necesitas `LATERAL`; úsalo cuando el
  cálculo dependa de cada fila anterior.

### PostgreSQL 18: novedad frente a concepto existente

- `LATERAL` no es una novedad de PostgreSQL 18. PostgreSQL incorporó la opción
  estándar SQL en la versión 9.3.
- PostgreSQL 18 mantiene la evaluación por cada fila de la fuente izquierda.
- La documentación actual recomienda especialmente `LEFT JOIN LATERAL` cuando
  deben conservarse filas aunque la subconsulta no produzca resultados.

Documentación oficial: [expresiones de tabla y LATERAL](https://www.postgresql.org/docs/18/queries-table-expressions.html),
[SELECT](https://www.postgresql.org/docs/18/sql-select.html)
y [notas de PostgreSQL 9.3](https://www.postgresql.org/docs/9.3/release-9-3.html).

## Lección 50 · Informes con GROUPING SETS y subtotales

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Crear en una sola consulta un informe con:

- ventas por cliente y categoría;
- subtotal de cada cliente;
- total general.

`GROUPING SETS` evita ejecutar varias consultas y unirlas con `UNION ALL`.
Repasaremos además `JOIN` y una CTE para separar el cálculo base del informe.

### Datos mínimos reproducibles

```sql
DROP TABLE IF EXISTS l50_lineas;
DROP TABLE IF EXISTS l50_pedidos;
DROP TABLE IF EXISTS l50_productos;
DROP TABLE IF EXISTS l50_clientes;

CREATE TABLE l50_clientes (
    cliente_id integer PRIMARY KEY,
    nombre text NOT NULL
);

CREATE TABLE l50_productos (
    producto_id integer PRIMARY KEY,
    nombre text NOT NULL,
    categoria text NOT NULL
);

CREATE TABLE l50_pedidos (
    pedido_id integer PRIMARY KEY,
    cliente_id integer NOT NULL REFERENCES l50_clientes
);

CREATE TABLE l50_lineas (
    pedido_id integer REFERENCES l50_pedidos,
    producto_id integer REFERENCES l50_productos,
    cantidad integer NOT NULL CHECK (cantidad > 0),
    precio_unitario numeric(10,2) NOT NULL,
    PRIMARY KEY (pedido_id, producto_id)
);

INSERT INTO l50_clientes VALUES
    (1, 'Ana'),
    (2, 'Luis');

INSERT INTO l50_productos VALUES
    (1, 'Teclado', 'Periféricos'),
    (2, 'SSD',     'Almacenamiento'),
    (3, 'Monitor', 'Pantallas'),
    (4, 'Cable',   'Accesorios');

INSERT INTO l50_pedidos VALUES
    (101, 1),
    (102, 2);

INSERT INTO l50_lineas VALUES
    (101, 1, 2,  50.00),
    (101, 2, 1,  80.00),
    (102, 3, 1, 300.00),
    (102, 4, 2,  10.00);
```

### Consulta principal

```sql
WITH ventas AS (
    SELECT c.nombre AS cliente,
           pr.categoria,
           l.cantidad * l.precio_unitario AS importe
    FROM l50_lineas AS l
    JOIN l50_pedidos AS pe
      ON pe.pedido_id = l.pedido_id
    JOIN l50_clientes AS c
      ON c.cliente_id = pe.cliente_id
    JOIN l50_productos AS pr
      ON pr.producto_id = l.producto_id
)
SELECT CASE
           WHEN GROUPING(cliente) = 1 THEN 'TOTAL GENERAL'
           ELSE cliente
       END AS cliente,
       CASE
           WHEN GROUPING(cliente) = 1 THEN 'TODAS'
           WHEN GROUPING(categoria) = 1 THEN 'TOTAL CLIENTE'
           ELSE categoria
       END AS categoria,
       GROUPING(cliente, categoria) AS nivel,
       sum(importe) AS total
FROM ventas
GROUP BY GROUPING SETS (
    (cliente, categoria),
    (cliente),
    ()
)
ORDER BY GROUPING(cliente),
         cliente NULLS LAST,
         GROUPING(categoria),
         categoria NULLS LAST;
```

### Resultado esperado

| cliente | categoria | nivel | total |
|---|---|---:|---:|
| Ana | Almacenamiento | 0 | 80.00 |
| Ana | Periféricos | 0 | 100.00 |
| Ana | TOTAL CLIENTE | 1 | 180.00 |
| Luis | Accesorios | 0 | 20.00 |
| Luis | Pantallas | 0 | 300.00 |
| Luis | TOTAL CLIENTE | 1 | 320.00 |
| TOTAL GENERAL | TODAS | 3 | 500.00 |

Los conjuntos significan:

- `(cliente, categoria)`: detalle, con `nivel = 0`;
- `(cliente)`: subtotal por cliente, con `nivel = 1`;
- `()`: total general, con `nivel = 3`.

`GROUPING()` es más seguro que comprobar `IS NULL`: un dato real también
podría contener `NULL`, mientras que la máscara identifica qué expresiones no
forman parte del conjunto que produjo la fila.

### Ejercicio práctico

Añade totales por categoría para todos los clientes. Deben aparecer también
los niveles `2`, sin perder los detalles, subtotales de cliente ni el total
general.

### Solución paso a paso

1. Añade el conjunto `(categoria)`.
2. Cuando falta `cliente`, etiqueta la fila como `TODOS LOS CLIENTES`.
3. Ordena por la máscara `nivel` para comprobar los cuatro tipos de fila.

```sql
WITH ventas AS (
    SELECT c.nombre AS cliente,
           pr.categoria,
           l.cantidad * l.precio_unitario AS importe
    FROM l50_lineas AS l
    JOIN l50_pedidos AS pe
      ON pe.pedido_id = l.pedido_id
    JOIN l50_clientes AS c
      ON c.cliente_id = pe.cliente_id
    JOIN l50_productos AS pr
      ON pr.producto_id = l.producto_id
), informe AS (
    SELECT cliente,
           categoria,
           GROUPING(cliente, categoria) AS nivel,
           sum(importe) AS total
    FROM ventas
    GROUP BY GROUPING SETS (
        (cliente, categoria),
        (cliente),
        (categoria),
        ()
    )
)
SELECT CASE
           WHEN nivel IN (2, 3) THEN
               CASE WHEN nivel = 3
                    THEN 'TOTAL GENERAL'
                    ELSE 'TODOS LOS CLIENTES'
               END
           ELSE cliente
       END AS cliente,
       CASE
           WHEN nivel = 1 THEN 'TOTAL CLIENTE'
           WHEN nivel = 3 THEN 'TODAS'
           ELSE categoria
       END AS categoria,
       nivel,
       total
FROM informe
ORDER BY nivel, cliente NULLS LAST, categoria NULLS LAST;
```

Las cuatro filas nuevas de nivel `2` deben ser:

| cliente | categoria | nivel | total |
|---|---|---:|---:|
| TODOS LOS CLIENTES | Accesorios | 2 | 20.00 |
| TODOS LOS CLIENTES | Almacenamiento | 2 | 80.00 |
| TODOS LOS CLIENTES | Pantallas | 2 | 300.00 |
| TODOS LOS CLIENTES | Periféricos | 2 | 100.00 |

El resultado completo contiene 11 filas: cuatro detalles, dos subtotales por
cliente, cuatro totales por categoría y un total general de `500.00`.

### Buenas prácticas

- Usa `GROUPING()` para distinguir subtotales de valores `NULL` reales.
- Elige solo los conjuntos necesarios: `CUBE` genera todas las combinaciones y
  puede producir muchas filas.
- `ROLLUP(cliente, categoria)` es un atajo para los tres conjuntos usados en
  la consulta principal, pero `GROUPING SETS` hace explícita la intención.
- Revisa el plan y el volumen antes de usar agrupaciones complejas en tablas
  grandes.

### PostgreSQL 18: novedad frente a concepto existente

`GROUPING SETS`, `ROLLUP`, `CUBE` y `GROUPING()` no son novedades de
PostgreSQL 18: PostgreSQL los incorporó en la versión 9.5. PostgreSQL 18
mantiene estas operaciones y documenta `GROUPING()` como una máscara de bits;
la expresión situada más a la derecha corresponde al bit menos significativo.

Documentación oficial: [GROUPING SETS, CUBE y ROLLUP](https://www.postgresql.org/docs/18/queries-table-expressions.html),
[función GROUPING](https://www.postgresql.org/docs/18/functions-aggregate.html)
y [documentación de PostgreSQL 9.5](https://www.postgresql.org/docs/9.5/queries-table-expressions.html).

## Lección 58 · El último pedido por cliente con DISTINCT ON

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Obtener una sola fila por cliente: la de su pedido más reciente. Usaremos
`DISTINCT ON`, una forma compacta y específica de PostgreSQL de resolver el
patrón «la mejor fila de cada grupo».

Repaso breve: `LEFT JOIN` conserva también a los clientes que todavía no
tienen pedidos.

### Datos mínimos reproducibles

```sql
DROP TABLE IF EXISTS l58_pedidos;
DROP TABLE IF EXISTS l58_clientes;

CREATE TABLE l58_clientes (
    cliente_id integer PRIMARY KEY,
    nombre text NOT NULL
);

CREATE TABLE l58_pedidos (
    pedido_id integer PRIMARY KEY,
    cliente_id integer NOT NULL REFERENCES l58_clientes,
    fecha date NOT NULL,
    estado text NOT NULL CHECK (estado IN ('pendiente', 'pagado')),
    total numeric(10,2) NOT NULL CHECK (total >= 0)
);

INSERT INTO l58_clientes VALUES
    (1, 'Ana'),
    (2, 'Bruno'),
    (3, 'Carla');

INSERT INTO l58_pedidos VALUES
    (101, 1, DATE '2026-01-10', 'pagado',    300.00),
    (102, 1, DATE '2026-02-15', 'pendiente', 450.00),
    (103, 2, DATE '2026-03-01', 'pagado',    200.00),
    (104, 2, DATE '2026-03-01', 'pagado',    250.00);
```

### Consulta principal

```sql
SELECT DISTINCT ON (c.cliente_id)
       c.cliente_id,
       c.nombre,
       p.pedido_id,
       p.fecha,
       p.estado,
       p.total
FROM l58_clientes AS c
LEFT JOIN l58_pedidos AS p
  ON p.cliente_id = c.cliente_id
ORDER BY c.cliente_id,
         p.fecha DESC NULLS LAST,
         p.pedido_id DESC;
```

### Resultado esperado

| cliente_id | nombre | pedido_id | fecha | estado | total |
|---:|---|---:|---|---|---:|
| 1 | Ana | 102 | 2026-02-15 | pendiente | 450.00 |
| 2 | Bruno | 104 | 2026-03-01 | pagado | 250.00 |
| 3 | Carla | NULL | NULL | NULL | NULL |

`DISTINCT ON (c.cliente_id)` conserva la primera fila de cada cliente después
de ordenar. Por eso:

1. `ORDER BY` comienza con la misma expresión, `c.cliente_id`;
2. `p.fecha DESC` coloca primero el pedido más reciente;
3. `p.pedido_id DESC` resuelve empates de fecha de forma determinista: para
   Bruno gana el pedido `104`;
4. `NULLS LAST` deja detrás la fila sin pedido de Carla dentro de su grupo.

Sin un orden suficiente, PostgreSQL puede elegir una fila impredecible del
grupo. El desempate es importante incluso si hoy las fechas parecen únicas.

### Ejercicio práctico

Devuelve el último pedido **pagado** de cada cliente, manteniendo a quienes no
tienen ninguno pagado. Ana debe mostrar el pedido `101`, no el pendiente
`102`; Carla debe seguir apareciendo.

### Solución paso a paso

1. Conserva el `LEFT JOIN` para no perder clientes.
2. Añade `p.estado = 'pagado'` a la condición `ON`. Si se coloca en `WHERE`,
   la fila de Carla, cuyo estado es `NULL`, queda eliminada.
3. Mantén el mismo orden determinista por fecha e identificador.

```sql
SELECT DISTINCT ON (c.cliente_id)
       c.cliente_id,
       c.nombre,
       p.pedido_id,
       p.fecha,
       p.estado,
       p.total
FROM l58_clientes AS c
LEFT JOIN l58_pedidos AS p
  ON p.cliente_id = c.cliente_id
 AND p.estado = 'pagado'
ORDER BY c.cliente_id,
         p.fecha DESC NULLS LAST,
         p.pedido_id DESC;
```

Resultado esperado:

| cliente_id | nombre | pedido_id | fecha | estado | total |
|---:|---|---:|---|---|---:|
| 1 | Ana | 101 | 2026-01-10 | pagado | 300.00 |
| 2 | Bruno | 104 | 2026-03-01 | pagado | 250.00 |
| 3 | Carla | NULL | NULL | NULL | NULL |

### ¿Cuándo usarlo?

- `DISTINCT ON` es muy conciso para obtener una fila por grupo en PostgreSQL.
- `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)` es más portable y
  resulta más flexible si necesitas las primeras `N` filas de cada grupo.
- Para datos grandes, un índice como
  `(cliente_id, fecha DESC, pedido_id DESC)` puede ayudar, pero comprueba el
  plan real con `EXPLAIN (ANALYZE, BUFFERS)`.

### Buenas prácticas

- Haz que las expresiones de `DISTINCT ON` coincidan con las expresiones
  iniciales de `ORDER BY`.
- Añade siempre un criterio de desempate único.
- No confundas `DISTINCT ON` con `GROUP BY`: aquí se conserva una fila real,
  con todas sus columnas, en vez de calcular una agregación.
- En un `LEFT JOIN`, coloca en `ON` los filtros de la tabla derecha que no
  deban eliminar las filas sin coincidencia.

### PostgreSQL 18: novedad frente a concepto existente

`DISTINCT ON` **no es una novedad de PostgreSQL 18** y no forma parte del
estándar SQL. PostgreSQL 18 mantiene esta extensión: conserva la primera fila
de cada grupo, exige que sus expresiones coincidan con las expresiones
iniciales de `ORDER BY` y advierte que el resultado es impredecible si el
orden no determina qué fila debe ir primero.

Documentación oficial: [SELECT y DISTINCT ON](https://www.postgresql.org/docs/18/sql-select.html),
[listas SELECT y eliminación de duplicados](https://www.postgresql.org/docs/18/queries-select-lists.html)
y [ordenación de filas](https://www.postgresql.org/docs/18/queries-order.html).

# Funciones de ventana

Este bloque agrupa las lecciones relacionadas para estudiar el tema de
forma progresiva.

## Lección 6 · ROW_NUMBER(), RANK() y PARTITION BY

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Las funciones de ventana calculan sobre varias filas sin colapsarlas.
ROW_NUMBER asigna una secuencia única; RANK conserva empates y deja
huecos.

### Ejemplo ejecutable

CREATE TEMP TABLE l6_pedidos(id int PRIMARY KEY,cliente text,total
numeric(10,2));  
INSERT INTO l6_pedidos VALUES
(101,'Ana',125),(102,'Luis',300),(103,'Ana',80),(104,'Ana',125),(105,'Luis',120);  
  
SELECT id,cliente,total,  
ROW_NUMBER() OVER(PARTITION BY cliente ORDER BY total DESC,id) AS pos,  
RANK() OVER(PARTITION BY cliente ORDER BY total DESC) AS rango  
FROM l6_pedidos  
ORDER BY cliente,pos;

### Resultado esperado

| **Comprobación:** Ana: 125 -\> pos 1/rango 1; 125 -\> pos 2/rango 1; 80 -\> pos 3/rango 3. Luis: 300 -\> 1; 120 -\> 2. |
|------------------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Obtén solo el pedido de mayor importe de cada cliente.

### Solución explicada

Calcula ROW_NUMBER() en una CTE y filtra pos = 1 en la consulta
exterior.

### PostgreSQL 18

| **Versión:** Las funciones de ventana no son nuevas en PostgreSQL 18. |
|-----------------------------------------------------------------------|

## Lección 7 · Marcos ROWS y acumulados

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

El marco delimita qué filas de una partición utiliza la función de
ventana. ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW produce
acumulados.

### Ejemplo ejecutable

CREATE TEMP TABLE l7_ventas(id int,fecha date,total numeric(10,2));  
INSERT INTO l7_ventas VALUES
(1,'2026-10-15',100),(2,'2026-10-16',150),(3,'2026-10-17',80),(4,'2026-10-18',220);  
  
SELECT id,fecha,total,  
SUM(total) OVER(ORDER BY fecha,id ROWS BETWEEN UNBOUNDED PRECEDING AND
CURRENT ROW) AS acumulado,  
ROUND(AVG(total) OVER(ORDER BY fecha,id ROWS BETWEEN 2 PRECEDING AND
CURRENT ROW),2) AS media3  
FROM l7_ventas  
ORDER BY fecha,id;

### Resultado esperado

| **Comprobación:** Acumulado: 100, 250, 330, 550. Media móvil de 3: 100, 125, 110, 150. |
|----------------------------------------------------------------------------------------|

### Ejercicio práctico

Calcula un acumulado independiente para cada cliente.

### Solución explicada

Añade PARTITION BY cliente dentro de OVER(...).

### PostgreSQL 18

| **Versión:** ROWS, RANGE y GROUPS ya existían antes de PostgreSQL 18. |
|-----------------------------------------------------------------------|

## Lección 24 · Marcos GROUPS y EXCLUDE

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

GROUPS cuenta grupos de pares con el mismo ORDER BY. EXCLUDE permite
quitar la fila actual, sus pares o el grupo completo del marco.

### Ejemplo ejecutable

CREATE TEMP TABLE l24_pedidos(id int,cliente text,fecha date,total
numeric(10,2));  
INSERT INTO l24_pedidos VALUES
(101,'Ana','2026-01-01',100),(102,'Ana','2026-01-01',50),(103,'Ana','2026-01-02',80),(104,'Ana','2026-01-03',120);  
  
SELECT id,fecha,total,  
COALESCE(SUM(total) OVER(  
PARTITION BY cliente ORDER BY fecha  
GROUPS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW  
EXCLUDE GROUP  
),0) AS anteriores  
FROM l24_pedidos  
ORDER BY fecha,id;

### Resultado esperado

| **Comprobación:** Para 1 de enero -\> 0; 2 de enero -\> 150; 3 de enero -\> 230. |
|----------------------------------------------------------------------------------|

### Ejercicio práctico

Compara GROUPS BETWEEN 1 PRECEDING AND CURRENT ROW con ROWS BETWEEN 1
PRECEDING AND CURRENT ROW.

### Solución explicada

GROUPS incluye el grupo completo de la fecha anterior; ROWS solo una
fila física anterior.

### PostgreSQL 18

| **Versión:** GROUPS y EXCLUDE existen desde antes; PostgreSQL 18 mejora rendimiento/observabilidad de algunos agregados de ventana. |
|-------------------------------------------------------------------------------------------------------------------------------------|

## Lección 45 · Ventanas móviles por tiempo con RANGE

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Calcular las ventas de los últimos siete días naturales aunque existan días
sin pedidos. La diferencia esencial es:

- `ROWS` cuenta filas físicas anteriores.
- `RANGE` compara el valor de ordenación, en este caso una fecha.

### Datos mínimos

La tabla es independiente de las lecciones anteriores. Hay huecos entre las
fechas precisamente para que la diferencia resulte visible.

```sql
DROP TABLE IF EXISTS l45_pedidos;

CREATE TABLE l45_pedidos (
    pedido_id integer PRIMARY KEY,
    fecha timestamp NOT NULL,
    total numeric(10,2) NOT NULL CHECK (total >= 0)
);

INSERT INTO l45_pedidos (pedido_id, fecha, total) VALUES
    (1, '2026-11-01 10:00', 100.00),
    (2, '2026-11-02 11:00',  50.00),
    (3, '2026-11-05 12:00', 200.00),
    (4, '2026-11-10 09:00',  80.00),
    (5, '2026-11-11 14:00', 120.00);
```

### Ventana de siete días naturales

Primero agregamos por día; después aplicamos la función de ventana. Para
incluir el día actual y los seis anteriores usamos `INTERVAL '6 days'`.

```sql
WITH ventas_diarias AS (
    SELECT date_trunc('day', fecha) AS dia,
           sum(total) AS total_dia
    FROM l45_pedidos
    GROUP BY date_trunc('day', fecha)
)
SELECT dia::date,
       total_dia,
       sum(total_dia) OVER (
           ORDER BY dia
           RANGE BETWEEN INTERVAL '6 days' PRECEDING
                     AND CURRENT ROW
       ) AS total_7_dias
FROM ventas_diarias
ORDER BY dia;
```

Resultado esperado:

| dia | total_dia | total_7_dias |
|---|---:|---:|
| 2026-11-01 | 100.00 | 100.00 |
| 2026-11-02 | 50.00 | 150.00 |
| 2026-11-05 | 200.00 | 350.00 |
| 2026-11-10 | 80.00 | 280.00 |
| 2026-11-11 | 120.00 | 400.00 |

Para el 10 de noviembre, el marco empieza el día 4: entran las ventas del 5 y
del 10, pero ya no las del 1 ni las del 2. `RANGE` utiliza la distancia
temporal, no el número de filas disponibles.

### Ejercicio práctico

Calcula, para cada fecha:

1. las ventas de los últimos **tres días naturales**;
2. las ventas de las últimas **tres filas con ventas**.

Compara especialmente el resultado del 10 de noviembre.

### Solución paso a paso

1. Tres días naturales significan el día actual más dos días anteriores:
   `RANGE ... INTERVAL '2 days' PRECEDING`.
2. Tres filas significan la fila actual y las dos anteriores:
   `ROWS ... 2 PRECEDING`.
3. Ambas ventanas pueden calcularse en la misma consulta.

```sql
WITH ventas_diarias AS (
    SELECT date_trunc('day', fecha) AS dia,
           sum(total) AS total_dia
    FROM l45_pedidos
    GROUP BY date_trunc('day', fecha)
)
SELECT dia::date,
       total_dia,
       sum(total_dia) OVER (
           ORDER BY dia
           RANGE BETWEEN INTERVAL '2 days' PRECEDING
                     AND CURRENT ROW
       ) AS ultimos_3_dias,
       sum(total_dia) OVER (
           ORDER BY dia
           ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ) AS ultimas_3_filas
FROM ventas_diarias
ORDER BY dia;
```

Resultado esperado:

| dia | total_dia | ultimos_3_dias | ultimas_3_filas |
|---|---:|---:|---:|
| 2026-11-01 | 100.00 | 100.00 | 100.00 |
| 2026-11-02 | 50.00 | 150.00 | 150.00 |
| 2026-11-05 | 200.00 | 200.00 | 350.00 |
| 2026-11-10 | 80.00 | 80.00 | 330.00 |
| 2026-11-11 | 120.00 | 200.00 | 400.00 |

El 10 de noviembre no hubo ventas el 8 ni el 9, por lo que el total natural de
tres días es solo `80`. En cambio, `ROWS` retrocede hasta las filas del 5 y del
2 de noviembre y obtiene `50 + 200 + 80 = 330`.

### Matices y buenas prácticas

- Agrega primero por día si puede haber varios pedidos en una misma fecha. Así
  evitas tratar cada pedido como si fuera un día distinto.
- Con un desplazamiento, `RANGE` exige exactamente una expresión en el
  `ORDER BY` de la ventana.
- Para columnas `date` o `timestamp`, el desplazamiento de `RANGE` se expresa
  normalmente como `interval`.
- Decide si “últimos siete días” incluye el día actual: en ese caso el límite
  inferior es seis días antes, no siete.
- Para informes grandes, un índice sobre `fecha` puede ayudar a filtrar el
  periodo inicial, aunque la agregación y la ventana todavía requieren trabajo.

### PostgreSQL 18: novedad frente a concepto existente

- Las funciones de ventana no son nuevas en PostgreSQL 18.
- Los desplazamientos `RANGE ... PRECEDING/FOLLOWING`, `GROUPS` y las opciones
  `EXCLUDE` se incorporaron en PostgreSQL 11 como parte del soporte de marcos
  definido por SQL:2011.
- PostgreSQL 18 conserva esta sintaxis; para ordenar por fechas o marcas de
  tiempo, la documentación admite un `interval` como desplazamiento.

Documentación oficial: [expresiones y marcos de ventana](https://www.postgresql.org/docs/18/sql-expressions.html),
[funciones de ventana](https://www.postgresql.org/docs/18/functions-window.html)
y [novedades de PostgreSQL 11](https://www.postgresql.org/docs/11/release-11.html).

## Lección 51 · LAST_VALUE y el marco completo de la partición

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Comparar cada pedido con el pedido más reciente del mismo cliente y evitar una
trampa habitual: `LAST_VALUE()` trabaja sobre el **marco**, no necesariamente
sobre toda la partición.

Con `ORDER BY`, el marco predeterminado termina en la fila actual y sus pares.
Por eso, si el orden es único, `LAST_VALUE(total)` sin un marco explícito suele
devolver el total de la propia fila.

### Datos mínimos reproducibles

```sql
DROP TABLE IF EXISTS l51_pedidos;

CREATE TABLE l51_pedidos (
    pedido_id integer PRIMARY KEY,
    cliente text NOT NULL,
    fecha date NOT NULL,
    total numeric(10,2) NOT NULL CHECK (total >= 0)
);

INSERT INTO l51_pedidos VALUES
    (101, 'Ana',  '2026-01-10', 100.00),
    (102, 'Ana',  '2026-01-20', 150.00),
    (103, 'Ana',  '2026-02-05', 120.00),
    (201, 'Luis', '2026-01-15', 200.00),
    (202, 'Luis', '2026-02-01', 180.00);
```

### Ver el problema y corregirlo

```sql
SELECT cliente,
       pedido_id,
       fecha,
       total,
       last_value(total) OVER (
           PARTITION BY cliente
           ORDER BY fecha, pedido_id
       ) AS ultimo_con_marco_predeterminado,
       last_value(total) OVER (
           PARTITION BY cliente
           ORDER BY fecha, pedido_id
           ROWS BETWEEN UNBOUNDED PRECEDING
                    AND UNBOUNDED FOLLOWING
       ) AS ultimo_total_cliente
FROM l51_pedidos
ORDER BY cliente, fecha, pedido_id;
```

### Resultado esperado

| cliente | pedido_id | fecha | total | último predeterminado | último del cliente |
|---|---:|---|---:|---:|---:|
| Ana | 101 | 2026-01-10 | 100.00 | 100.00 | 120.00 |
| Ana | 102 | 2026-01-20 | 150.00 | 150.00 | 120.00 |
| Ana | 103 | 2026-02-05 | 120.00 | 120.00 | 120.00 |
| Luis | 201 | 2026-01-15 | 200.00 | 200.00 | 180.00 |
| Luis | 202 | 2026-02-01 | 180.00 | 180.00 | 180.00 |

El marco corregido comienza en la primera fila y termina en la última de la
partición. Así, todas las filas de Ana ven `120.00` como último total y las de
Luis ven `180.00`.

Podemos calcular directamente la diferencia:

```sql
SELECT cliente,
       pedido_id,
       total,
       total - last_value(total) OVER (
           PARTITION BY cliente
           ORDER BY fecha, pedido_id
           ROWS BETWEEN UNBOUNDED PRECEDING
                    AND UNBOUNDED FOLLOWING
       ) AS diferencia_con_ultimo
FROM l51_pedidos
ORDER BY cliente, fecha, pedido_id;
```

| cliente | pedido_id | total | diferencia_con_ultimo |
|---|---:|---:|---:|
| Ana | 101 | 100.00 | -20.00 |
| Ana | 102 | 150.00 | 30.00 |
| Ana | 103 | 120.00 | 0.00 |
| Luis | 201 | 200.00 | 20.00 |
| Luis | 202 | 180.00 | 0.00 |

### Ejercicio práctico

Obtén una sola fila por cliente con el total de su primer pedido, el total del
último y la evolución entre ambos.

### Solución paso a paso

1. Define una ventana nombrada para no repetir el marco.
2. Usa `FIRST_VALUE()` y `LAST_VALUE()` sobre la misma ventana completa.
3. Usa `DISTINCT` porque los valores calculados son iguales en todas las filas
   de cada cliente.

```sql
WITH evolucion AS (
    SELECT cliente,
           first_value(total) OVER periodo AS primer_total,
           last_value(total)  OVER periodo AS ultimo_total
    FROM l51_pedidos
    WINDOW periodo AS (
        PARTITION BY cliente
        ORDER BY fecha, pedido_id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND UNBOUNDED FOLLOWING
    )
)
SELECT DISTINCT cliente,
       primer_total,
       ultimo_total,
       ultimo_total - primer_total AS cambio
FROM evolucion
ORDER BY cliente;
```

Resultado esperado:

| cliente | primer_total | ultimo_total | cambio |
|---|---:|---:|---:|
| Ana | 100.00 | 120.00 | 20.00 |
| Luis | 200.00 | 180.00 | -20.00 |

### Buenas prácticas y matices

- Añade un desempate estable, como `pedido_id`, si varias filas tienen la
  misma fecha.
- No confundas partición y marco: la partición contiene todas las filas del
  cliente; el marco puede contener solo una parte de ellas.
- `UNBOUNDED FOLLOWING` obliga al marco a llegar hasta la última fila.
- PostgreSQL no implementa `IGNORE NULLS` para `FIRST_VALUE`, `LAST_VALUE`,
  `LAG` o `LEAD`; usa siempre el comportamiento `RESPECT NULLS`.
- Para obtener solo el último pedido también podrías usar `DISTINCT ON` o una
  subconsulta lateral; el marco es útil cuando quieres conservar cada fila y
  compararla con el final.

### PostgreSQL 18: novedad frente a concepto existente

`FIRST_VALUE`, `LAST_VALUE` y el marco predeterminado no son novedades de
PostgreSQL 18; la documentación de PostgreSQL 8.4 ya describía este
comportamiento. PostgreSQL 18 mantiene la misma semántica y sigue sin admitir
la opción estándar `IGNORE NULLS` para estas funciones.

Documentación oficial: [funciones de ventana](https://www.postgresql.org/docs/18/functions-window.html),
[sintaxis de marcos](https://www.postgresql.org/docs/18/sql-expressions.html)
y [documentación de PostgreSQL 8.4](https://www.postgresql.org/docs/8.4/functions-window.html).

# Índices, EXPLAIN y rendimiento

Este bloque agrupa las lecciones relacionadas para estudiar el tema de
forma progresiva.

## Lección 8 · Índices B-tree y lectura básica de EXPLAIN

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Un índice puede reducir las filas y bloques que PostgreSQL necesita
visitar, pero el planificador decide si usarlo. EXPLAIN muestra el plan
estimado.

### Ejemplo ejecutable

CREATE TEMP TABLE l8_pedidos(id int PRIMARY KEY,cliente_id int,fecha
date,total numeric(10,2));  
INSERT INTO l8_pedidos  
SELECT n,((n-1)%500)+1,DATE
'2026-01-01'+(n%365),(10+n%990)::numeric(10,2)  
FROM generate_series(1,20000) n;  
ANALYZE l8_pedidos;  
  
CREATE INDEX l8_cliente_fecha_idx ON l8_pedidos(cliente_id,fecha);  
EXPLAIN (ANALYZE, BUFFERS)  
SELECT id,fecha,total  
FROM l8_pedidos  
WHERE cliente_id=42 AND fecha\>=DATE '2026-07-01'  
ORDER BY fecha;

### Resultado esperado

| **Comprobación:** El plan puede usar Index Scan o Bitmap Index/Heap Scan. El plan exacto depende de estadísticas y costes. |
|----------------------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

¿Qué índice crearías para búsquedas frecuentes solo por fecha?

### Solución explicada

CREATE INDEX ... ON l8_pedidos(fecha); aunque PostgreSQL 18 puede
considerar skip scan en ciertos índices multicolumna, no sustituye
siempre a un índice específico.

### PostgreSQL 18

| **Versión:** PostgreSQL 18 añade B-tree skip scan, útil en algunos casos donde falta una condición sobre la primera columna del índice. |
|-----------------------------------------------------------------------------------------------------------------------------------------|

## Lección 21 · EXPLAIN ANALYZE: estimado vs real

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

EXPLAIN ANALYZE ejecuta la consulta y permite comparar rows estimadas
con actual rows, además de tiempo, loops, buffers y memoria de
planificación.

### Ejemplo ejecutable

CREATE TEMP TABLE l21_pedidos(id int PRIMARY KEY,cliente_id int,fecha
date,total numeric(10,2));  
INSERT INTO l21_pedidos  
SELECT n,(n%100)+1,DATE '2026-01-01'+(n%365),(20+n%500)::numeric(10,2)  
FROM generate_series(1,100000) n;  
ANALYZE l21_pedidos;  
CREATE INDEX l21_cliente_fecha_idx ON l21_pedidos(cliente_id,fecha);  
EXPLAIN (ANALYZE, BUFFERS, MEMORY)  
SELECT COUNT(\*),SUM(total) FROM l21_pedidos  
WHERE cliente_id=42 AND fecha\>=DATE '2026-06-01' AND fecha\<DATE
'2026-07-01';

### Resultado esperado

| **Comprobación:** Debe aparecer un plan real. El nodo puede ser Index Scan o Bitmap. Compara rows vs actual rows y buffers. |
|-----------------------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Analiza cliente 73 durante septiembre y compara el plan.

### Solución explicada

Cambia cliente y rango de fechas. La combinación cliente_id+fecha puede
usar el mismo índice multicolumna.

### PostgreSQL 18

| **Versión:** PostgreSQL 18 mejora la observabilidad de EXPLAIN, incluida información adicional de memoria y búsquedas en índices. |
|-----------------------------------------------------------------------------------------------------------------------------------|

## Lección 44 · Índices parciales y consultas cubiertas

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Acelerar la consulta frecuente de pedidos pendientes sin mantener un índice
para los miles de pedidos ya entregados. Combinaremos:

- un **índice parcial**, que guarda únicamente las filas interesantes;
- `INCLUDE`, que añade columnas de salida sin convertirlas en claves de
  búsqueda;
- `EXPLAIN (ANALYZE, BUFFERS)`, para comprobar el plan real.

### Datos mínimos reproducibles

```sql
DROP TABLE IF EXISTS l44_pedidos;

CREATE TABLE l44_pedidos (
    pedido_id integer PRIMARY KEY,
    creado_en timestamp NOT NULL,
    estado text NOT NULL
        CHECK (estado IN ('pendiente', 'pagado', 'entregado')),
    total numeric(10,2) NOT NULL
);

INSERT INTO l44_pedidos (pedido_id, creado_en, estado, total)
SELECT g,
       timestamp '2026-01-01 00:00' + g * interval '1 minute',
       CASE
           WHEN g > 9990 THEN 'pendiente'
           WHEN g > 9900 THEN 'pagado'
           ELSE 'entregado'
       END,
       (g / 100.0)::numeric(10,2)
FROM generate_series(1, 10000) AS s(g);

ANALYZE l44_pedidos;
```

La tabla contiene 10 pedidos pendientes, 90 pagados y 9900 entregados.

### Crear el índice parcial

```sql
CREATE INDEX l44_pedidos_pendientes_fecha_idx
ON l44_pedidos (creado_en DESC)
INCLUDE (pedido_id, total)
WHERE estado = 'pendiente';

VACUUM (ANALYZE) l44_pedidos;
```

El índice solo contiene las 10 filas pendientes. `creado_en DESC` ayuda con el
orden y `INCLUDE` guarda `pedido_id` y `total` para que PostgreSQL pueda
resolver la consulta usando únicamente el índice cuando el mapa de visibilidad
lo permita.

### Comprobar el plan

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, SUMMARY OFF)
SELECT pedido_id, creado_en, total
FROM l44_pedidos
WHERE estado = 'pendiente'
ORDER BY creado_en DESC
LIMIT 3;
```

Fragmento esperado del plan; los tiempos y buffers exactos pueden variar:

```text
Limit
  ->  Index Only Scan using l44_pedidos_pendientes_fecha_idx
        on l44_pedidos
        Heap Fetches: 0
```

Comprueba también el resultado:

```sql
SELECT pedido_id, creado_en, total
FROM l44_pedidos
WHERE estado = 'pendiente'
ORDER BY creado_en DESC
LIMIT 3;
```

| pedido_id | creado_en | total |
|---:|---|---:|
| 10000 | 2026-01-07 22:40:00 | 100.00 |
| 9999 | 2026-01-07 22:39:00 | 99.99 |
| 9998 | 2026-01-07 22:38:00 | 99.98 |

### Ejercicio práctico

Crea otro índice parcial para obtener rápidamente los dos pedidos pagados más
recientes. La consulta debe devolver `pedido_id`, `creado_en` y `total` sin
necesitar esas tres columnas como claves de búsqueda.

### Solución paso a paso

1. Usa `creado_en` como clave porque filtra el orden y el límite.
2. Incluye las columnas que solo se devuelven.
3. Repite exactamente el predicado de la consulta.

```sql
CREATE INDEX l44_pedidos_pagados_fecha_idx
ON l44_pedidos (creado_en DESC)
INCLUDE (pedido_id, total)
WHERE estado = 'pagado';

VACUUM (ANALYZE) l44_pedidos;

EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, SUMMARY OFF)
SELECT pedido_id, creado_en, total
FROM l44_pedidos
WHERE estado = 'pagado'
ORDER BY creado_en DESC
LIMIT 2;

SELECT pedido_id, creado_en, total
FROM l44_pedidos
WHERE estado = 'pagado'
ORDER BY creado_en DESC
LIMIT 2;
```

Resultado esperado:

| pedido_id | creado_en | total |
|---:|---|---:|
| 9990 | 2026-01-07 22:30:00 | 99.90 |
| 9989 | 2026-01-07 22:29:00 | 99.89 |

### Matices y buenas prácticas

- PostgreSQL solo puede usar un índice parcial si reconoce que el `WHERE` de
  la consulta implica el predicado del índice. Escribe el predicado de forma
  coherente.
- Una consulta preparada con un parámetro genérico como `estado = $1` puede no
  demostrar durante la planificación que necesita el subconjunto del índice.
- `INCLUDE` puede evitar accesos a la tabla, pero aumenta el tamaño del índice.
  No incluyas columnas anchas sin medir.
- `VACUUM` se usa aquí para favorecer un `Index Only Scan` reproducible. En una
  tabla con muchas escrituras puede haber `Heap Fetches` mayores que cero.
- No desactives `enable_seqscan` como solución permanente: deja que el
  planificador compare costes y revisa estadísticas y selectividad.

### PostgreSQL 18: novedad frente a concepto existente

- Los índices parciales son anteriores a PostgreSQL 18; ya aparecían en la
  documentación de PostgreSQL 10.
- `INCLUDE` se incorporó en PostgreSQL 11, no en PostgreSQL 18.
- PostgreSQL 18 mantiene estas capacidades y permite verificar su uso con
  `EXPLAIN`; la elección concreta del plan depende de los datos y estadísticas.

Documentación oficial: [índices parciales](https://www.postgresql.org/docs/18/indexes-partial.html),
[consultas cubiertas e Index Only Scan](https://www.postgresql.org/docs/18/indexes-index-only-scans.html)
y [uso de EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html).

## Lección 52 · B-tree skip scan en PostgreSQL 18

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Comprobar una novedad de PostgreSQL 18: un índice B-tree multicolumna puede
resultar útil aunque la consulta no filtre la primera columna.

Con un índice `(categoria, precio)`, las versiones anteriores aprovechaban
mejor una condición sobre `categoria`. PostgreSQL 18 puede realizar varias
búsquedas internas —una por cada categoría— para encontrar un precio muy
selectivo. Esta optimización se denomina **skip scan**.

### Datos mínimos reproducibles

Crearemos 30 000 productos, repartidos entre solo tres categorías. Cada precio
entero de `1.00` a `10000.00` aparece exactamente una vez por categoría.

```sql
DROP TABLE IF EXISTS l52_productos;

CREATE TABLE l52_productos (
    producto_id integer PRIMARY KEY,
    categoria text NOT NULL,
    precio numeric(10,2) NOT NULL CHECK (precio > 0)
);

INSERT INTO l52_productos (producto_id, categoria, precio)
SELECT g,
       CASE (g - 1) % 3
           WHEN 0 THEN 'Portátiles'
           WHEN 1 THEN 'Monitores'
           ELSE 'Accesorios'
       END,
       (((g - 1) / 3) + 1)::numeric(10,2)
FROM generate_series(1, 30000) AS g;

CREATE INDEX l52_categoria_precio_idx
ON l52_productos (categoria, precio)
INCLUDE (producto_id);

VACUUM (ANALYZE) l52_productos;
```

`categoria` es la primera clave, pero la consulta siguiente filtra únicamente
por la segunda:

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)
SELECT categoria, producto_id, precio
FROM l52_productos
WHERE precio = 9999.00;
```

### Plan esperado

En PostgreSQL 18 es razonable obtener un fragmento parecido a este:

```text
Index Only Scan using l52_categoria_precio_idx on l52_productos
  Index Cond: (precio = 9999.00)
  Heap Fetches: 0
  Index Searches: 3
```

`Index Searches: 3` indica que PostgreSQL hizo búsquedas equivalentes a:

```text
categoria = 'Accesorios' AND precio = 9999.00
categoria = 'Monitores'  AND precio = 9999.00
categoria = 'Portátiles' AND precio = 9999.00
```

El plan exacto puede variar según la configuración, estadísticas, caché y
costes. No fuerces el índice para obtener una captura idéntica: el objetivo es
comprobar qué eligió realmente el planificador.

### Resultado exacto de la consulta

```sql
SELECT categoria, producto_id, precio
FROM l52_productos
WHERE precio = 9999.00
ORDER BY categoria;
```

| categoria | producto_id | precio |
|---|---:|---:|
| Accesorios | 29997 | 9999.00 |
| Monitores | 29996 | 9999.00 |
| Portátiles | 29995 | 9999.00 |

### Cuándo resulta útil

El planificador suele considerar skip scan cuando:

- existen pocos valores distintos en las columnas iniciales omitidas;
- el filtro sobre una columna posterior es muy selectivo;
- las estadísticas están actualizadas;
- repetir unas pocas búsquedas cuesta menos que leer toda la tabla o todo el
  índice.

Si hubiera miles de categorías, saltar por todas ellas podría ser más caro que
un `Seq Scan` o que mantener un índice específico sobre `precio`.

### Ejercicio práctico

Busca todos los productos con precio entre `9998.00` y `10000.00`. Comprueba
el número exacto de filas y observa cuántas búsquedas informa `EXPLAIN`.

### Solución paso a paso

1. El intervalo contiene tres precios: 9998, 9999 y 10000.
2. Cada precio aparece en tres categorías: deben resultar nueve filas.
3. `EXPLAIN ANALYZE` permite comprobar el plan ejecutado.

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)
SELECT categoria, producto_id, precio
FROM l52_productos
WHERE precio BETWEEN 9998.00 AND 10000.00;

SELECT count(*) AS productos_en_rango
FROM l52_productos
WHERE precio BETWEEN 9998.00 AND 10000.00;
```

Resultado exacto:

| productos_en_rango |
|---:|
| 9 |

Con estos datos, el plan normalmente puede mostrar un `Index Only Scan` y
alrededor de tres búsquedas, una por categoría. Los tiempos y buffers no son
valores reproducibles entre equipos.

### Buenas prácticas

- No diseñes todos los índices suponiendo que skip scan siempre aparecerá.
- Mantén estadísticas actualizadas con `ANALYZE` o autovacuum.
- Comprueba consultas reales con `EXPLAIN (ANALYZE, BUFFERS)`.
- `INCLUDE (producto_id)` permite cubrir esta consulta, pero aumenta el tamaño
  y el coste de mantenimiento del índice.
- Si las búsquedas solo por `precio` son muy frecuentes, compara este diseño
  con un índice dedicado `(precio)` antes de decidir.

### PostgreSQL 18: novedad frente a concepto existente

Los índices B-tree multicolumna son históricos. Lo nuevo en PostgreSQL 18 es
la optimización **skip scan**, que permite aprovechar restricciones de
columnas posteriores aunque falte una igualdad sobre una o más columnas
iniciales. PostgreSQL 18 también muestra `Index Searches` en
`EXPLAIN ANALYZE`, una ayuda para reconocer este comportamiento.

Documentación oficial: [índices multicolumna y skip scan](https://www.postgresql.org/docs/18/indexes-multicolumn.html),
[EXPLAIN e Index Searches](https://www.postgresql.org/docs/18/using-explain.html)
y [notas de PostgreSQL 18](https://www.postgresql.org/docs/18/release-18.html).

## Lección 53 · INCLUDE, Index Only Scan y mapa de visibilidad

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Entender por qué una columna añadida con `INCLUDE` puede evitar lecturas de la
tabla y comprobarlo con `EXPLAIN (ANALYZE, BUFFERS)`.

En un índice `(sku) INCLUDE (nombre, precio)`, `sku` es la clave utilizada para
buscar y ordenar. `nombre` y `precio` son datos auxiliares guardados en las
hojas del índice: pueden devolverse desde allí, pero no sirven como condiciones
de búsqueda de ese índice.

### Datos mínimos reproducibles

```sql
DROP TABLE IF EXISTS l53_productos;

CREATE TABLE l53_productos (
    producto_id integer PRIMARY KEY,
    sku text NOT NULL,
    nombre text NOT NULL,
    precio numeric(10,2) NOT NULL CHECK (precio > 0)
);

INSERT INTO l53_productos (producto_id, sku, nombre, precio)
SELECT g,
       'SKU-' || to_char(g, 'FM00000'),
       'Producto ' || g,
       (g / 10.0)::numeric(10,2)
FROM generate_series(1, 50000) AS g;

CREATE UNIQUE INDEX l53_sku_cubierto_idx
ON l53_productos (sku)
INCLUDE (nombre, precio);

VACUUM (ANALYZE) l53_productos;
```

El `VACUUM` no se añade para “activar” el índice. Actualiza el mapa de
visibilidad, donde PostgreSQL registra qué páginas contienen únicamente
versiones de filas visibles para todas las transacciones.

### Comprobar el Index Only Scan

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)
SELECT sku, nombre, precio
FROM l53_productos
WHERE sku BETWEEN 'SKU-49991' AND 'SKU-50000';
```

Plan esperado, de forma aproximada:

```text
Index Only Scan using l53_sku_cubierto_idx on l53_productos
  Index Cond: ((sku >= 'SKU-49991') AND (sku <= 'SKU-50000'))
  Heap Fetches: 0
```

`Heap Fetches: 0` significa que PostgreSQL no necesitó visitar la tabla
(*heap*) para esas filas. El índice contenía todas las columnas solicitadas y
el mapa de visibilidad permitió confirmar su visibilidad.

Los costes, tiempos y buffers exactos dependen del equipo. En una tabla muy
pequeña el planificador también puede preferir un `Seq Scan`.

### Resultado exacto

```sql
SELECT count(*) AS productos,
       sum(precio) AS importe
FROM l53_productos
WHERE sku BETWEEN 'SKU-49991' AND 'SKU-50000';
```

| productos | importe |
|---:|---:|
| 10 | 49995.50 |

### Qué ocurre después de modificar una fila

```sql
UPDATE l53_productos
SET precio = 1.00
WHERE sku = 'SKU-49995';

EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)
SELECT sku, nombre, precio
FROM l53_productos
WHERE sku BETWEEN 'SKU-49991' AND 'SKU-50000';
```

La modificación borra el indicador `all-visible` de la página afectada. El
plan puede seguir siendo `Index Only Scan`, pero `Heap Fetches` normalmente
será mayor que cero porque PostgreSQL debe comprobar visibilidad en la tabla.
El número exacto no es estable.

### Ejercicio práctico

Restaura la posibilidad de resolver la consulta sin visitar el *heap* y
comprueba además el nuevo importe total.

### Solución paso a paso

1. Ejecuta `VACUUM` para que PostgreSQL revise las páginas y pueda volver a
   marcar como visibles las que correspondan.
2. Repite `EXPLAIN ANALYZE` y observa `Heap Fetches`.
3. Calcula el total: el precio `4999.50` del producto modificado pasa a `1.00`,
   por lo que se restan `4998.50` del total anterior.

```sql
VACUUM (ANALYZE) l53_productos;

EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)
SELECT sku, nombre, precio
FROM l53_productos
WHERE sku BETWEEN 'SKU-49991' AND 'SKU-50000';

SELECT count(*) AS productos,
       sum(precio) AS importe
FROM l53_productos
WHERE sku BETWEEN 'SKU-49991' AND 'SKU-50000';
```

Resultado exacto después del `UPDATE`:

| productos | importe |
|---:|---:|
| 10 | 44997.00 |

Tras `VACUUM`, es razonable volver a ver `Heap Fetches: 0`, aunque la elección
del plan siempre pertenece al optimizador.

### Buenas prácticas

- Incluye solo columnas realmente necesarias: cada columna aumenta el tamaño
  y el coste de mantenimiento del índice.
- Evita columnas muy anchas como carga auxiliar salvo que exista una ventaja
  medida.
- `INCLUDE` no convierte esas columnas en claves de búsqueda.
- En un índice `UNIQUE`, la unicidad afecta a las claves, no a las columnas
  incluidas.
- Los `Index Only Scan` suelen ser más beneficiosos en tablas que cambian poco
  y conservan muchas páginas `all-visible`.
- Comprueba siempre el plan real; tener un índice cubriente no obliga al
  planificador a utilizarlo.

### PostgreSQL 18: novedad frente a concepto existente

`INCLUDE`, los índices cubrientes, los `Index Only Scan` y el mapa de
visibilidad ya existían antes de PostgreSQL 18. Aquí se comprueba su
comportamiento actual en la versión 18; no deben presentarse como novedades de
esta versión.

Documentación oficial: [Index-Only Scans y covering indexes](https://www.postgresql.org/docs/18/indexes-index-only-scans.html),
[CREATE INDEX e INCLUDE](https://www.postgresql.org/docs/18/sql-createindex.html),
[mapa de visibilidad](https://www.postgresql.org/docs/18/storage-vm.html) y
[VACUUM rutinario](https://www.postgresql.org/docs/18/routine-vacuuming.html).

## Lección 59 · Estadísticas multicolumna con CREATE STATISTICS

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Corregir una estimación equivocada del planificador cuando dos columnas están
correlacionadas. Un índice ayuda a encontrar filas; las estadísticas ayudan al
planificador a calcular cuántas filas encontrará y, por tanto, a elegir un
buen plan.

En esta tienda de demostración, cada cliente está asociado siempre al mismo
usuario comercial. La correlación es intencionadamente perfecta para que la
diferencia sea fácil de observar.

### Datos mínimos reproducibles

```sql
DROP TABLE IF EXISTS l59_pedidos;

CREATE TABLE l59_pedidos (
    pedido_id integer PRIMARY KEY,
    cliente_id integer NOT NULL,
    usuario_id integer NOT NULL,
    total numeric(10,2) NOT NULL
);

INSERT INTO l59_pedidos (pedido_id, cliente_id, usuario_id, total)
SELECT g,
       g % 100,
       g % 100,
       (g % 500 + 1)::numeric(10,2)
FROM generate_series(1, 10000) AS g;

ANALYZE l59_pedidos;
```

Hay 10 000 pedidos y 100 parejas distintas. Cada valor de `cliente_id`
determina completamente el valor de `usuario_id`.

Comprueba primero el resultado real:

```sql
SELECT count(*) AS pedidos
FROM l59_pedidos
WHERE cliente_id = 1
  AND usuario_id = 1;
```

Resultado esperado:

| pedidos |
|---:|
| 100 |

### El problema: el planificador supone independencia

```sql
EXPLAIN (ANALYZE, TIMING OFF, BUFFERS OFF)
SELECT *
FROM l59_pedidos
WHERE cliente_id = 1
  AND usuario_id = 1;
```

La parte importante del plan será aproximadamente:

```text
Seq Scan on l59_pedidos (... rows=1 ...)
  (... actual rows=100 ...)
```

Cada condición selecciona el 1 % de la tabla. Sin conocer la relación entre
las columnas, el planificador multiplica `1 % × 1 %` y estima una fila. En
realidad ambas condiciones describen el mismo conjunto y aparecen 100 filas.
Los costes exactos pueden variar; compara `rows` con `actual rows`.

### Solución con dependencias funcionales

```sql
CREATE STATISTICS l59_cliente_usuario_stats (dependencies)
    ON cliente_id, usuario_id
    FROM l59_pedidos;

ANALYZE l59_pedidos;

EXPLAIN (ANALYZE, TIMING OFF, BUFFERS OFF)
SELECT *
FROM l59_pedidos
WHERE cliente_id = 1
  AND usuario_id = 1;
```

Ahora la parte relevante debería aproximarse a:

```text
Seq Scan on l59_pedidos (... rows=100 ...)
  (... actual rows=100 ...)
```

`CREATE STATISTICS` solo registra qué estadísticas interesan. Es `ANALYZE`
quien lee una muestra de la tabla y las calcula. Por eso hay que ejecutar
`ANALYZE` después de crear el objeto.

### Ejercicio práctico

Comprueba cuántas parejas `(cliente_id, usuario_id)` existen y consigue que el
planificador estime correctamente el número de grupos de esta consulta:

```sql
EXPLAIN (ANALYZE, TIMING OFF, BUFFERS OFF)
SELECT cliente_id, usuario_id, count(*)
FROM l59_pedidos
GROUP BY cliente_id, usuario_id;
```

### Solución paso a paso

1. Comprueba el número real de grupos:

```sql
SELECT count(*) AS grupos
FROM (
    SELECT cliente_id, usuario_id
    FROM l59_pedidos
    GROUP BY cliente_id, usuario_id
) AS combinaciones;
```

Resultado esperado:

| grupos |
|---:|
| 100 |

2. `dependencies` mejora filtros correlacionados, pero no está diseñada para
   estimar el número de grupos. En este ejemplo, el agregado puede mostrar
   aproximadamente `rows=1000` aunque produzca `actual rows=100`.

3. Recrea el objeto añadiendo `ndistinct`, vuelve a analizar y repite el
   `EXPLAIN`:

```sql
DROP STATISTICS l59_cliente_usuario_stats;

CREATE STATISTICS l59_cliente_usuario_stats (dependencies, ndistinct)
    ON cliente_id, usuario_id
    FROM l59_pedidos;

ANALYZE l59_pedidos;

EXPLAIN (ANALYZE, TIMING OFF, BUFFERS OFF)
SELECT cliente_id, usuario_id, count(*)
FROM l59_pedidos
GROUP BY cliente_id, usuario_id;
```

La línea del agregado debería mostrar valores próximos a:

```text
HashAggregate (... rows=100 ...)
  (... actual rows=100 ...)
```

`ndistinct` informa de cuántas combinaciones distintas existen; por eso es
apropiado para estimar agrupaciones de varias columnas.

### Buenas prácticas

- Crea estadísticas extendidas solo para columnas que se consultan juntas y
  presentan una correlación importante.
- Ejecuta `ANALYZE` después de crearlas y deja que autovacuum las actualice
  posteriormente.
- Usa `dependencies` para igualdades entre columnas relacionadas, `ndistinct`
  para estimar grupos y `mcv` para combinaciones frecuentes concretas.
- Compara siempre `rows` y `actual rows` con `EXPLAIN ANALYZE`; una estimación
  correcta no obliga a usar un índice ni garantiza otro tipo de plan.
- Las estadísticas extendidas de PostgreSQL 18 todavía no se emplean para
  estimar la selectividad de condiciones que unen tablas distintas.

### PostgreSQL 18: novedad frente a concepto existente

`CREATE STATISTICS`, `dependencies` y `ndistinct` no son novedades de
PostgreSQL 18: aparecieron en PostgreSQL 10. PostgreSQL 18 mantiene las
estadísticas multivariantes y también admite listas `mcv` y estadísticas sobre
expresiones. `CREATE STATISTICS` es una extensión de PostgreSQL y no forma
parte del estándar SQL.

Documentación oficial: [estadísticas usadas por el planificador](https://www.postgresql.org/docs/18/planner-stats.html),
[CREATE STATISTICS](https://www.postgresql.org/docs/18/sql-createstatistics.html)
y [ejemplos de estadísticas multivariantes](https://www.postgresql.org/docs/18/multivariate-statistics-examples.html).

# Roles, permisos y seguridad

Este bloque agrupa las lecciones relacionadas para estudiar el tema de
forma progresiva.

## Lección 9 · Roles, permisos y mínimo privilegio

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

En PostgreSQL todo son roles. Los roles con LOGIN actúan como usuarios;
los roles NOLOGIN son buenos grupos de permisos.

### Ejemplo ejecutable

BEGIN;  
CREATE ROLE l9_lectura NOLOGIN;  
CREATE ROLE l9_empleado NOLOGIN;  
GRANT l9_lectura TO l9_empleado;  
CREATE SCHEMA l9_tienda;  
CREATE TABLE l9_tienda.productos(id int PRIMARY KEY,nombre text);  
GRANT USAGE ON SCHEMA l9_tienda TO l9_lectura;  
GRANT SELECT ON l9_tienda.productos TO l9_lectura;  
  
SELECT has_table_privilege('l9_empleado','l9_tienda.productos','SELECT')
AS puede_leer,  
has_table_privilege('l9_empleado','l9_tienda.productos','INSERT') AS
puede_insertar;  
ROLLBACK;

### Resultado esperado

| **Comprobación:** puede_leer = true; puede_insertar = false. |
|--------------------------------------------------------------|

### Ejercicio práctico

Crea un grupo de ventas con INSERT, pero sin UPDATE ni DELETE.

### Solución explicada

CREATE ROLE ... NOLOGIN; GRANT INSERT ON ... TO ...; después GRANT el
grupo al rol del empleado.

### PostgreSQL 18

| **Versión:** PostgreSQL 18 añade pg_get_acl() para consultar ACL de objetos de forma más uniforme. |
|----------------------------------------------------------------------------------------------------|

## Lección 22 · Row-Level Security (RLS) en un SaaS

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

RLS filtra filas según políticas dentro de la base de datos. USING
controla qué filas se ven/modifican; WITH CHECK valida nuevas filas.

### Ejemplo ejecutable

CREATE SCHEMA l22;  
CREATE TABLE l22.pedidos(id int PRIMARY KEY,tienda_id int,cliente
text,total numeric(10,2));  
ALTER TABLE l22.pedidos ENABLE ROW LEVEL SECURITY;  
CREATE ROLE l22_tienda_1 NOLOGIN;  
GRANT SELECT,INSERT,UPDATE ON l22.pedidos TO l22_tienda_1;  
GRANT USAGE ON SCHEMA l22 TO l22_tienda_1;  
CREATE POLICY tienda1 ON l22.pedidos TO l22_tienda_1  
USING (tienda_id=1) WITH CHECK (tienda_id=1);

### Resultado esperado

| **Comprobación:** El rol solo puede ver/modificar filas con tienda_id=1 y no puede insertar filas para otra tienda. |
|---------------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Crea una política equivalente para tienda 2.

### Solución explicada

Usa otra política TO l22_tienda_2 con USING/WITH CHECK tienda_id=2.

### PostgreSQL 18

| **Versión:** RLS no es nuevo. PostgreSQL 18 añade OAuth y continúa la transición hacia autenticación más moderna; RLS sigue siendo autorización a nivel de filas. |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## Lección 42 · Permisos futuros con ALTER DEFAULT PRIVILEGES

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Un `GRANT` normal modifica objetos que ya existen. `ALTER DEFAULT PRIVILEGES`
define qué permisos recibirán los objetos que un rol cree en el futuro. Es útil
para que cada tabla nueva de la tienda sea legible por el grupo de informes sin
tener que recordar un nuevo `GRANT` cada vez.

Esta práctica requiere ejecutarse con un usuario que pueda crear roles. Los
roles del ejemplo son `NOLOGIN`: representan un grupo y un usuario de prueba,
pero no permiten conectarse.

### Datos mínimos y ejemplo ejecutable

```sql
DO $bloque$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'l42_lectura') THEN
        CREATE ROLE l42_lectura NOLOGIN;
    END IF;

    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'l42_usuario') THEN
        CREATE ROLE l42_usuario NOLOGIN;
    END IF;
END
$bloque$;

GRANT l42_lectura TO l42_usuario;

DROP SCHEMA IF EXISTS l42_tienda CASCADE;
CREATE SCHEMA l42_tienda;

REVOKE ALL ON SCHEMA l42_tienda FROM PUBLIC;
GRANT USAGE ON SCHEMA l42_tienda TO l42_lectura;

-- Se crea antes de cambiar los privilegios predeterminados.
CREATE TABLE l42_tienda.productos_antiguos (
    producto_id integer PRIMARY KEY,
    nombre      text NOT NULL
);

ALTER DEFAULT PRIVILEGES IN SCHEMA l42_tienda
GRANT SELECT ON TABLES TO l42_lectura;

-- Se crea después: recibirá SELECT automáticamente.
CREATE TABLE l42_tienda.productos (
    producto_id integer PRIMARY KEY,
    nombre      text NOT NULL,
    precio      numeric(10,2) NOT NULL
);

INSERT INTO l42_tienda.productos VALUES
    (1, 'Monitor', 249.00),
    (2, 'Teclado', 79.00);
```

Comprueba los permisos efectivos del usuario, incluida su pertenencia al rol de
grupo:

```sql
SELECT has_schema_privilege(
           'l42_usuario', 'l42_tienda', 'USAGE'
       ) AS puede_usar_esquema,
       has_table_privilege(
           'l42_usuario', 'l42_tienda.productos_antiguos', 'SELECT'
       ) AS lee_tabla_antigua,
       has_table_privilege(
           'l42_usuario', 'l42_tienda.productos', 'SELECT'
       ) AS lee_tabla_nueva,
       has_table_privilege(
           'l42_usuario', 'l42_tienda.productos', 'INSERT'
       ) AS puede_insertar;
```

### Resultado esperado

| puede_usar_esquema | lee_tabla_antigua | lee_tabla_nueva | puede_insertar |
|---|---|---|---|
| true | false | true | false |

La tabla antigua no cambia retroactivamente. La tabla nueva hereda `SELECT`,
pero no `INSERT`, respetando el principio de mínimo privilegio.

### Ejercicio práctico

Concede lectura sobre las tablas que ya existían y verifica además que una
tercera tabla creada después recibe el permiso predeterminado.

### Solución explicada paso a paso

1. Corrige los objetos existentes con un `GRANT` explícito.

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA l42_tienda TO l42_lectura;
```

2. Crea otra tabla después de configurar los permisos predeterminados.

```sql
CREATE TABLE l42_tienda.pedidos (
    pedido_id integer PRIMARY KEY,
    total     numeric(10,2) NOT NULL
);
```

3. Comprueba ambas tablas.

```sql
SELECT has_table_privilege(
           'l42_usuario', 'l42_tienda.productos_antiguos', 'SELECT'
       ) AS antigua_corregida,
       has_table_privilege(
           'l42_usuario', 'l42_tienda.pedidos', 'SELECT'
       ) AS futura_automatica,
       has_table_privilege(
           'l42_usuario', 'l42_tienda.pedidos', 'UPDATE'
       ) AS puede_actualizar;
```

Resultado esperado:

| antigua_corregida | futura_automatica | puede_actualizar |
|---|---|---|
| true | true | false |

### Buena práctica

Concede permisos a roles de grupo (`l42_lectura`) y añade usuarios al grupo;
evita repetir permisos usuario por usuario. Si las tablas las crea otro rol,
configura sus valores predeterminados explícitamente con:

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE rol_propietario
IN SCHEMA l42_tienda
GRANT SELECT ON TABLES TO l42_lectura;
```

El ejecutor debe ser ese propietario, un miembro autorizado del rol o un
administrador con los privilegios necesarios.

### PostgreSQL 18: novedad frente a concepto existente

- `ALTER DEFAULT PRIVILEGES`, roles de grupo y `USAGE` sobre esquemas no son
  novedades de PostgreSQL 18.
- En PostgreSQL 18 sigue siendo esencial recordar que solo afecta a objetos
  futuros y que los valores predeterminados del creador no se obtienen por
  herencia desde otros roles.
- `has_table_privilege()` y `has_schema_privilege()` permiten probar permisos
  efectivos sin depender de la presentación de `\dp` en `psql`.

Documentación oficial: [ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/18/sql-alterdefaultprivileges.html),
[privilegios](https://www.postgresql.org/docs/18/ddl-priv.html)
y [funciones de comprobación](https://www.postgresql.org/docs/18/functions-info.html).

## Lección 46 · Privilegios por columna y SET ROLE

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Crear un rol de inventario que pueda consultar el catálogo y modificar
únicamente el stock. El empleado no podrá leer el coste interno ni actualizar
el nombre o el precio del producto.

El ejemplo debe ejecutarse en una base de pruebas con un usuario que pueda
crear roles. `l46_inventario` es un rol `NOLOGIN`: representa un grupo de
permisos, no una cuenta que se conecte directamente.

### Datos mínimos

```sql
RESET ROLE;

DROP SCHEMA IF EXISTS l46_tienda CASCADE;
DROP ROLE IF EXISTS l46_inventario;

CREATE SCHEMA l46_tienda;

CREATE TABLE l46_tienda.productos (
    producto_id integer PRIMARY KEY,
    nombre text NOT NULL,
    precio numeric(10,2) NOT NULL,
    coste numeric(10,2) NOT NULL,
    stock integer NOT NULL CHECK (stock >= 0)
);

INSERT INTO l46_tienda.productos VALUES
    (1, 'Portátil', 899.00, 600.00, 10),
    (2, 'Monitor',  249.00, 160.00,  6);

CREATE ROLE l46_inventario NOLOGIN;
```

### Conceder el mínimo privilegio

El rol necesita `USAGE` para resolver objetos dentro del esquema. En la tabla
solo recibe lectura de las columnas públicas y actualización de `stock`.

```sql
REVOKE ALL ON SCHEMA l46_tienda FROM PUBLIC;

GRANT USAGE ON SCHEMA l46_tienda TO l46_inventario;

GRANT SELECT (producto_id, nombre, precio, stock)
ON l46_tienda.productos
TO l46_inventario;

GRANT UPDATE (stock)
ON l46_tienda.productos
TO l46_inventario;

GRANT l46_inventario TO CURRENT_USER
WITH INHERIT FALSE, SET TRUE;
```

`INHERIT FALSE` evita utilizar automáticamente esos permisos. `SET TRUE`
permite entrar explícitamente en el rol para probarlo.

### Comprobar permisos sin provocar errores

```sql
SET ROLE l46_inventario;

SELECT current_user;

SELECT has_column_privilege(
           'l46_tienda.productos', 'nombre', 'SELECT'
       ) AS lee_nombre,
       has_column_privilege(
           'l46_tienda.productos', 'coste', 'SELECT'
       ) AS lee_coste,
       has_column_privilege(
           'l46_tienda.productos', 'stock', 'UPDATE'
       ) AS cambia_stock,
       has_column_privilege(
           'l46_tienda.productos', 'precio', 'UPDATE'
       ) AS cambia_precio;
```

Resultados esperados:

| current_user |
|---|
| l46_inventario |

| lee_nombre | lee_coste | cambia_stock | cambia_precio |
|---|---|---|---|
| true | false | true | false |

La consulta permitida no incluye `coste`:

```sql
SELECT producto_id, nombre, precio, stock
FROM l46_tienda.productos
ORDER BY producto_id;
```

| producto_id | nombre | precio | stock |
|---:|---|---:|---:|
| 1 | Portátil | 899.00 | 10 |
| 2 | Monitor | 249.00 | 6 |

### Actualización permitida

```sql
UPDATE l46_tienda.productos
SET stock = stock + 5
WHERE producto_id = 1
RETURNING producto_id, nombre, stock;
```

Resultado esperado:

| producto_id | nombre | stock |
|---:|---|---:|
| 1 | Portátil | 15 |

El `UPDATE` necesita además `SELECT` sobre `stock` para calcular `stock + 5`,
sobre `producto_id` para evaluar el `WHERE` y sobre las columnas usadas en
`RETURNING`. Por eso se concedieron esas lecturas.

```sql
RESET ROLE;
```

### Ejercicio práctico

El responsable de ofertas también debe poder cambiar `precio`, pero no
`nombre`. Amplía el rol, verifica ambos permisos y rebaja el portátil en 50.

### Solución paso a paso

1. Como propietario, concede únicamente la columna nueva.

```sql
GRANT UPDATE (precio)
ON l46_tienda.productos
TO l46_inventario;
```

2. Entra de nuevo en el rol y verifica los permisos.

```sql
SET ROLE l46_inventario;

SELECT has_column_privilege(
           'l46_tienda.productos', 'precio', 'UPDATE'
       ) AS cambia_precio,
       has_column_privilege(
           'l46_tienda.productos', 'nombre', 'UPDATE'
       ) AS cambia_nombre;
```

Resultado esperado:

| cambia_precio | cambia_nombre |
|---|---|
| true | false |

3. Ejecuta la rebaja y vuelve al rol original.

```sql
UPDATE l46_tienda.productos
SET precio = precio - 50
WHERE producto_id = 1
RETURNING producto_id, nombre, precio;

RESET ROLE;
```

Resultado esperado:

| producto_id | nombre | precio |
|---:|---|---:|
| 1 | Portátil | 849.00 |

### Matices y buenas prácticas

- Concede permisos a roles de grupo `NOLOGIN` y añade usuarios a esos roles.
- Un permiso de tabla completa prevalece sobre los permisos de columna. Si ya
  concediste `SELECT ON l46_tienda.productos`, revocar solo `SELECT(coste)` no
  ocultará esa columna: primero debes revocar el permiso de tabla.
- `UPDATE` suele necesitar también `SELECT` sobre las columnas leídas en la
  expresión, el filtro o `RETURNING`.
- Usa `has_column_privilege()` o `information_schema.column_privileges` para
  comprobar permisos sin ejecutar deliberadamente una operación prohibida.
- `RESET ROLE` restaura el contexto de la sesión después de una prueba.

### PostgreSQL 18: novedad frente a concepto existente

- Los privilegios por columna y `SET ROLE` no son novedades de PostgreSQL 18;
  ya estaban disponibles en versiones anteriores, incluida PostgreSQL 10.
- PostgreSQL 18 mantiene las opciones de membresía `INHERIT`, `SET` y `ADMIN`.
  `SET TRUE` controla si un miembro puede ejecutar `SET ROLE`.
- PostgreSQL 18 permite comprobar `SELECT`, `INSERT`, `UPDATE` y `REFERENCES`
  por columna mediante `has_column_privilege()`.

Documentación oficial: [GRANT](https://www.postgresql.org/docs/18/sql-grant.html),
[privilegios](https://www.postgresql.org/docs/18/ddl-priv.html),
[membresía de roles](https://www.postgresql.org/docs/18/role-membership.html)
y [funciones de comprobación](https://www.postgresql.org/docs/18/functions-info.html).

## Lección 54 · Membresías de rol con INHERIT y SET

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Separar dos ideas que suelen confundirse: **heredar automáticamente** los
permisos de un rol y **poder activarlos expresamente** mediante `SET ROLE`.

En PostgreSQL, una membresía puede tener tres opciones independientes:

- `INHERIT`: sus permisos están disponibles sin cambiar de rol;
- `SET`: el miembro puede ejecutar `SET ROLE` para convertirse temporalmente
  en el rol concedido;
- `ADMIN`: el miembro puede conceder o revocar esa membresía a otros roles.

El ejemplo requiere una cuenta con permiso para crear roles. No asignaremos
contraseñas porque es un laboratorio local.

### Datos y roles mínimos

```sql
RESET ROLE;
RESET SESSION AUTHORIZATION;

DROP SCHEMA IF EXISTS l54_tienda CASCADE;
DROP ROLE IF EXISTS l54_app;
DROP ROLE IF EXISTS l54_lector;

CREATE SCHEMA l54_tienda;

CREATE TABLE l54_tienda.pedidos (
    pedido_id integer PRIMARY KEY,
    total numeric(10,2) NOT NULL CHECK (total >= 0)
);

INSERT INTO l54_tienda.pedidos VALUES
    (101, 799.00),
    (102, 1049.00);

CREATE ROLE l54_lector NOLOGIN;
CREATE ROLE l54_app LOGIN;

REVOKE ALL ON SCHEMA l54_tienda FROM PUBLIC;
GRANT USAGE ON SCHEMA l54_tienda TO l54_lector;
GRANT SELECT ON l54_tienda.pedidos TO l54_lector;
```

`l54_lector` agrupa permisos. `l54_app` representa la cuenta que inicia sesión.

### Conceder acceso solo al activarlo

```sql
GRANT l54_lector TO l54_app
WITH INHERIT FALSE, SET TRUE, ADMIN FALSE;
```

Comprobamos la membresía sin provocar errores deliberadamente:

```sql
SELECT pg_has_role('l54_app', 'l54_lector', 'MEMBER') AS es_miembro,
       pg_has_role('l54_app', 'l54_lector', 'USAGE')  AS hereda_permisos,
       pg_has_role('l54_app', 'l54_lector', 'SET')    AS puede_activar;
```

Resultado esperado:

| es_miembro | hereda_permisos | puede_activar |
|---|---|---|
| true | false | true |

`MEMBER` confirma la relación. `USAGE = false` indica que los permisos no
están disponibles automáticamente. `SET = true` confirma que puede activar el
rol.

### Simular la sesión de la aplicación

La siguiente prueba usa `SET SESSION AUTHORIZATION`, por lo que debe ejecutarse
como superusuario en una base de laboratorio:

```sql
SET SESSION AUTHORIZATION l54_app;

SELECT current_user,
       has_table_privilege(
           current_user, 'l54_tienda.pedidos', 'SELECT'
       ) AS puede_leer_directamente;
```

Resultado esperado:

| current_user | puede_leer_directamente |
|---|---|
| l54_app | false |

Ahora la aplicación activa el rol autorizado:

```sql
SET ROLE l54_lector;

SELECT current_user,
       count(*) AS pedidos,
       sum(total) AS importe
FROM l54_tienda.pedidos
GROUP BY current_user;
```

Resultado esperado:

| current_user | pedidos | importe |
|---|---:|---:|
| l54_lector | 2 | 1848.00 |

Después de la prueba:

```sql
RESET ROLE;
RESET SESSION AUTHORIZATION;
```

`RESET ROLE` vuelve al rol de inicio de esa sesión. `RESET SESSION
AUTHORIZATION` devuelve el control a la cuenta administrativa que inició la
prueba.

### Ejercicio práctico

Modifica la membresía para que `l54_app` herede la lectura automáticamente,
pero no pueda ejecutar `SET ROLE l54_lector`. Comprueba las tres propiedades y
lee los pedidos directamente como `l54_app`.

### Solución paso a paso

1. Actualiza las opciones de la membresía existente:

```sql
GRANT l54_lector TO l54_app
WITH INHERIT TRUE, SET FALSE, ADMIN FALSE;
```

2. Comprueba el nuevo estado:

```sql
SELECT pg_has_role('l54_app', 'l54_lector', 'MEMBER') AS es_miembro,
       pg_has_role('l54_app', 'l54_lector', 'USAGE')  AS hereda_permisos,
       pg_has_role('l54_app', 'l54_lector', 'SET')    AS puede_activar;
```

Resultado esperado:

| es_miembro | hereda_permisos | puede_activar |
|---|---|---|
| true | true | false |

3. Simula la cuenta y consulta sin `SET ROLE`:

```sql
SET SESSION AUTHORIZATION l54_app;

SELECT count(*) AS pedidos,
       sum(total) AS importe
FROM l54_tienda.pedidos;

RESET SESSION AUTHORIZATION;
```

Resultado esperado:

| pedidos | importe |
|---:|---:|
| 2 | 1848.00 |

No pruebes `SET ROLE l54_lector` dentro del mismo script: con `SET FALSE`
produciría correctamente un error de permiso.

### Buenas prácticas

- Concede permisos a roles `NOLOGIN` y membresías a las cuentas `LOGIN`.
- Usa `INHERIT FALSE, SET TRUE` para privilegios administrativos que deban
  activarse conscientemente y durante el menor tiempo posible.
- Usa `ADMIN FALSE` salvo que el usuario deba gestionar miembros.
- Comprueba membresías con `pg_has_role()` o con `\drg` en `psql`.
- Ejecuta `RESET ROLE` al terminar una tarea privilegiada.
- No uses `SET SESSION AUTHORIZATION` en la aplicación: aquí solo sirve para
  simular otra identidad durante la prueba administrativa.

### PostgreSQL 18: novedad frente a concepto existente

Las membresías y `SET ROLE` ya existían antes de PostgreSQL 18. Las opciones
por membresía `INHERIT`, `SET` y `ADMIN` tampoco son novedades de la versión
18; esta lección verifica su sintaxis y comportamiento actuales en PostgreSQL
18.

Documentación oficial: [GRANT y opciones de membresía](https://www.postgresql.org/docs/18/sql-grant.html),
[membresía de roles](https://www.postgresql.org/docs/18/role-membership.html),
[SET ROLE](https://www.postgresql.org/docs/18/sql-set-role.html) y
[pg_has_role()](https://www.postgresql.org/docs/18/functions-info.html).

# PL/pgSQL: funciones, procedimientos y triggers

Este bloque agrupa las lecciones relacionadas para estudiar el tema de
forma progresiva.

## Lección 10 · Funciones PL/pgSQL

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Una función puede recibir parámetros, consultar datos y devolver un
valor. SELECT ... INTO asigna el resultado a una variable local.

### Ejemplo ejecutable

CREATE TEMP TABLE l10_lineas(pedido_id int,cantidad int,precio
numeric(10,2));  
INSERT INTO l10_lineas VALUES (101,2,50),(101,1,25),(102,1,300);  
  
CREATE OR REPLACE FUNCTION pg_temp.total_pedido(p_id int)  
RETURNS numeric(12,2) LANGUAGE plpgsql STABLE AS \$\$  
DECLARE v_total numeric(12,2);  
BEGIN  
SELECT COALESCE(SUM(cantidad\*precio),0)::numeric(12,2) INTO v_total  
FROM l10_lineas WHERE pedido_id=p_id;  
RETURN v_total;  
END;\$\$;  
  
SELECT pg_temp.total_pedido(101),pg_temp.total_pedido(999);

### Resultado esperado

| **Comprobación:** 125.00 \| 0.00 |
|----------------------------------|

### Ejercicio práctico

Crea una función total_con_descuento(pedido, porcentaje) que valide
0–100.

### Solución explicada

Usa IF para validar, llama a total_pedido y devuelve ROUND(total \* (1 -
descuento/100), 2).

### PostgreSQL 18

| **Versión:** PL/pgSQL, STABLE, variables y SELECT INTO ya existían antes de PostgreSQL 18. |
|--------------------------------------------------------------------------------------------|

## Lección 11 · Procedimientos almacenados con CALL

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Los procedimientos representan operaciones de negocio y se ejecutan con
CALL. Pueden modificar varias tablas y, en ciertos contextos, controlar
transacciones.

### Ejemplo ejecutable

CREATE TEMP TABLE l11_pedidos(id int PRIMARY KEY,total
numeric(12,2),estado text DEFAULT 'pendiente');  
CREATE TEMP TABLE l11_pagos(id int GENERATED ALWAYS AS IDENTITY PRIMARY
KEY,pedido_id int,importe numeric(12,2));  
INSERT INTO l11_pedidos(id,total) VALUES (101,125),(102,300);  
  
CREATE OR REPLACE PROCEDURE pg_temp.registrar_pago(p_id int,p_importe
numeric)  
LANGUAGE plpgsql AS \$\$  
DECLARE v_total numeric; v_pagado numeric;  
BEGIN  
SELECT total INTO v_total FROM l11_pedidos WHERE id=p_id;  
IF NOT FOUND THEN RAISE EXCEPTION 'Pedido no existe'; END IF;  
SELECT COALESCE(SUM(importe),0) INTO v_pagado FROM l11_pagos WHERE
pedido_id=p_id;  
IF v_pagado+p_importe\>v_total THEN RAISE EXCEPTION 'Pago supera saldo';
END IF;  
INSERT INTO l11_pagos(pedido_id,importe) VALUES(p_id,p_importe);  
IF v_pagado+p_importe=v_total THEN UPDATE l11_pedidos SET
estado='pagado' WHERE id=p_id; END IF;  
END;\$\$;  
CALL pg_temp.registrar_pago(101,125);

### Resultado esperado

| **Comprobación:** El pedido 101 queda con estado pagado. |
|----------------------------------------------------------|

### Ejercicio práctico

Crea un procedimiento para marcar enviado solo si el pedido está pagado.

### Solución explicada

UPDATE ... WHERE id=p_id AND estado='pagado'; IF NOT FOUND THEN RAISE
EXCEPTION ... END IF;

### PostgreSQL 18

| **Versión:** CALL y procedimientos no son novedades de PostgreSQL 18. |
|-----------------------------------------------------------------------|

## Lección 12 · Triggers para controlar el stock

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Un trigger ejecuta una función automáticamente ante
INSERT/UPDATE/DELETE. NEW representa la fila nueva y OLD la fila
anterior.

### Ejemplo ejecutable

CREATE TEMP TABLE l12_productos(id int PRIMARY KEY,nombre text,stock int
CHECK(stock\>=0));  
CREATE TEMP TABLE l12_lineas(id int PRIMARY KEY,producto_id int
REFERENCES l12_productos,cantidad int CHECK(cantidad\>0));  
INSERT INTO l12_productos VALUES (1,'Teclado',5),(2,'Ratón',2);  
  
CREATE OR REPLACE FUNCTION pg_temp.descontar_stock() RETURNS trigger
LANGUAGE plpgsql AS \$\$  
BEGIN  
UPDATE l12_productos  
SET stock=stock-NEW.cantidad  
WHERE id=NEW.producto_id AND stock\>=NEW.cantidad;  
IF NOT FOUND THEN RAISE EXCEPTION 'Stock insuficiente'; END IF;  
RETURN NEW;  
END;\$\$;  
  
CREATE TRIGGER l12_stock_trg BEFORE INSERT ON l12_lineas  
FOR EACH ROW EXECUTE FUNCTION pg_temp.descontar_stock();  
  
INSERT INTO l12_lineas VALUES (1,1,2);  
SELECT \* FROM l12_productos ORDER BY id;

### Resultado esperado

| **Comprobación:** Teclado queda con stock 3; Ratón sigue con 2. |
|-----------------------------------------------------------------|

### Ejercicio práctico

Crea un trigger AFTER DELETE que reponga OLD.cantidad al stock.

### Solución explicada

UPDATE productos SET stock=stock+OLD.cantidad WHERE id=OLD.producto_id;
RETURN OLD;

### PostgreSQL 18

| **Versión:** Triggers, NEW y OLD son funcionalidades anteriores a PostgreSQL 18. |
|----------------------------------------------------------------------------------|

## Lección 43 · Triggers por sentencia con tablas de transición

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Auditar una actualización masiva de existencias con **una sola fila de
auditoría por sentencia SQL**, en vez de ejecutar una función una vez por cada
producto modificado.

### Repaso breve

En la lección 12 usamos `FOR EACH ROW`: `OLD` y `NEW` representaban una fila.
Ahora usaremos `FOR EACH STATEMENT` y dos **tablas de transición**:

- `OLD TABLE`: todas las filas tal como estaban antes del `UPDATE`.
- `NEW TABLE`: todas las filas tal como quedan después del `UPDATE`.

La cláusula `REFERENCING` asigna nombres a esos conjuntos. Dentro de la función
se consultan como tablas temporales de solo lectura.

### Datos mínimos

El bloque es independiente de las lecciones anteriores y puede ejecutarse
completo en PostgreSQL 18:

```sql
DROP TABLE IF EXISTS l43_auditoria_stock;
DROP TABLE IF EXISTS l43_productos;

CREATE TABLE l43_productos (
    producto_id integer PRIMARY KEY,
    nombre text NOT NULL,
    stock integer NOT NULL CHECK (stock >= 0)
);

CREATE TABLE l43_auditoria_stock (
    auditoria_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    filas_afectadas integer NOT NULL,
    cambio_total integer NOT NULL,
    registrado_en timestamptz NOT NULL DEFAULT current_timestamp
);

INSERT INTO l43_productos (producto_id, nombre, stock) VALUES
    (1, 'Teclado', 4),
    (2, 'Ratón', 8),
    (3, 'Monitor', 20);
```

### Función y trigger

```sql
CREATE OR REPLACE FUNCTION l43_registrar_actualizacion_stock()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO l43_auditoria_stock (filas_afectadas, cambio_total)
    SELECT count(*)::integer,
           coalesce(sum(n.stock - o.stock), 0)::integer
    FROM filas_anteriores AS o
    JOIN filas_nuevas AS n USING (producto_id);

    RETURN NULL;
END;
$$;

CREATE TRIGGER l43_stock_actualizado
AFTER UPDATE ON l43_productos
REFERENCING OLD TABLE AS filas_anteriores
            NEW TABLE AS filas_nuevas
FOR EACH STATEMENT
EXECUTE FUNCTION l43_registrar_actualizacion_stock();
```

`RETURN NULL` es adecuado porque PostgreSQL ignora el valor devuelto por un
trigger `AFTER` por sentencia.

### Prueba

Una única sentencia cambia dos productos:

```sql
UPDATE l43_productos
SET stock = stock + 5
WHERE producto_id IN (1, 2);

SELECT producto_id, nombre, stock
FROM l43_productos
ORDER BY producto_id;

SELECT auditoria_id, filas_afectadas, cambio_total
FROM l43_auditoria_stock
ORDER BY auditoria_id;
```

Resultados esperados:

| producto_id | nombre | stock |
|---:|---|---:|
| 1 | Teclado | 9 |
| 2 | Ratón | 13 |
| 3 | Monitor | 20 |

| auditoria_id | filas_afectadas | cambio_total |
|---:|---:|---:|
| 1 | 2 | 10 |

Hay una sola fila de auditoría: el trigger vio las dos filas del `UPDATE` como
un conjunto y sumó `(9 - 4) + (13 - 8) = 10`.

### Ejercicio práctico

Incrementa en 3 unidades el stock de todos los productos cuyo stock actual sea
menor que 10. Después, comprueba la auditoría completa.

### Solución paso a paso

1. Tras la primera prueba, solo `Teclado` tiene stock menor que 10.
2. La siguiente sentencia modifica ese producto, de 9 a 12:

```sql
UPDATE l43_productos
SET stock = stock + 3
WHERE stock < 10;
```

3. Consulta el estado final y las dos operaciones auditadas:

```sql
SELECT producto_id, nombre, stock
FROM l43_productos
ORDER BY producto_id;

SELECT auditoria_id, filas_afectadas, cambio_total
FROM l43_auditoria_stock
ORDER BY auditoria_id;
```

Resultados esperados:

| producto_id | nombre | stock |
|---:|---|---:|
| 1 | Teclado | 12 |
| 2 | Ratón | 13 |
| 3 | Monitor | 20 |

| auditoria_id | filas_afectadas | cambio_total |
|---:|---:|---:|
| 1 | 2 | 10 |
| 2 | 1 | 3 |

### Matiz y buena práctica

Un trigger `FOR EACH STATEMENT` también se ejecuta si la sentencia no modifica
ninguna fila. Esta función registraría entonces `0` filas y un cambio total de
`0`. Para omitir ese registro, añade al principio del cuerpo:

```sql
IF NOT EXISTS (SELECT FROM filas_nuevas) THEN
    RETURN NULL;
END IF;
```

Las tablas de transición requieren un trigger `AFTER` sobre una tabla ordinaria;
en un trigger de `UPDATE` con `REFERENCING` no se admite una lista `UPDATE OF
columna`. Mantén ligera la función: su trabajo forma parte de la misma
transacción y prolonga su duración.

### PostgreSQL 18: novedad frente a concepto existente

- Los triggers por sentencia y las tablas de transición **no son novedades de
  PostgreSQL 18**; ya estaban documentados en PostgreSQL 10.
- PostgreSQL 18 conserva `REFERENCING OLD TABLE` y `NEW TABLE` para que un
  trigger vea el conjunto completo afectado.
- No debe confundirse esto con `RETURNING old.columna` y `new.columna`, ampliado
  en PostgreSQL 18: aquí `OLD TABLE` y `NEW TABLE` pertenecen a la definición
  del trigger.

Documentación oficial: [CREATE TRIGGER](https://www.postgresql.org/docs/18/sql-createtrigger.html),
[comportamiento de los triggers](https://www.postgresql.org/docs/18/trigger-definition.html)
y [funciones trigger en PL/pgSQL](https://www.postgresql.org/docs/18/plpgsql-trigger.html).

## Lección 49 · Operaciones atómicas con GET DIAGNOSTICS y EXCEPTION

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Crear una función de negocio que descuente existencias y añada una línea de
pedido como una sola operación. Usaremos:

- `GET DIAGNOSTICS ... ROW_COUNT` para saber si el `UPDATE` encontró stock;
- `RAISE EXCEPTION` para señalar una condición de negocio;
- un bloque `EXCEPTION` para convertir errores concretos en mensajes útiles;
- la subtransacción implícita del bloque para evitar descuentos parciales.

### Datos mínimos reproducibles

```sql
DROP TABLE IF EXISTS l49_lineas;
DROP TABLE IF EXISTS l49_pedidos;
DROP TABLE IF EXISTS l49_productos;

CREATE TABLE l49_productos (
    producto_id integer PRIMARY KEY,
    nombre text NOT NULL,
    stock integer NOT NULL CHECK (stock >= 0)
);

CREATE TABLE l49_pedidos (
    pedido_id integer PRIMARY KEY
);

CREATE TABLE l49_lineas (
    pedido_id integer REFERENCES l49_pedidos,
    producto_id integer REFERENCES l49_productos,
    cantidad integer NOT NULL CHECK (cantidad > 0),
    PRIMARY KEY (pedido_id, producto_id)
);

INSERT INTO l49_productos VALUES
    (1, 'Teclado', 5),
    (2, 'Ratón', 2);

INSERT INTO l49_pedidos VALUES (101), (102);
```

### Función PL/pgSQL

```sql
CREATE OR REPLACE FUNCTION l49_agregar_linea(
    p_pedido integer,
    p_producto integer,
    p_cantidad integer
)
RETURNS text
LANGUAGE plpgsql
AS $$
DECLARE
    v_filas bigint;
    v_nombre text;
    v_mensaje text;
BEGIN
    IF p_cantidad <= 0 THEN
        RETURN 'ERROR: la cantidad debe ser positiva';
    END IF;

    SELECT nombre
    INTO STRICT v_nombre
    FROM l49_productos
    WHERE producto_id = p_producto;

    UPDATE l49_productos
    SET stock = stock - p_cantidad
    WHERE producto_id = p_producto
      AND stock >= p_cantidad;

    GET DIAGNOSTICS v_filas = ROW_COUNT;

    IF v_filas = 0 THEN
        RAISE EXCEPTION USING
            ERRCODE = 'P0001',
            MESSAGE = 'stock insuficiente';
    END IF;

    INSERT INTO l49_lineas (pedido_id, producto_id, cantidad)
    VALUES (p_pedido, p_producto, p_cantidad);

    RETURN format('OK: %s x %s', p_cantidad, v_nombre);

EXCEPTION
    WHEN no_data_found THEN
        RETURN 'ERROR: producto inexistente';
    WHEN unique_violation THEN
        RETURN 'ERROR: línea duplicada';
    WHEN SQLSTATE 'P0001' THEN
        GET STACKED DIAGNOSTICS v_mensaje = MESSAGE_TEXT;
        RETURN 'ERROR: ' || v_mensaje;
END;
$$;
```

### Prueba y resultados esperados

```sql
SELECT l49_agregar_linea(101, 1, 3) AS resultado;
SELECT l49_agregar_linea(102, 1, 4) AS resultado;
SELECT l49_agregar_linea(101, 1, 1) AS resultado;
```

| llamada | resultado esperado |
|---|---|
| pedido 101, Teclado, cantidad 3 | `OK: 3 x Teclado` |
| pedido 102, Teclado, cantidad 4 | `ERROR: stock insuficiente` |
| pedido 101, Teclado, cantidad 1 | `ERROR: línea duplicada` |

Comprueba el estado final:

```sql
SELECT producto_id, nombre, stock
FROM l49_productos
ORDER BY producto_id;

SELECT pedido_id, producto_id, cantidad
FROM l49_lineas
ORDER BY pedido_id, producto_id;
```

| producto_id | nombre | stock |
|---:|---|---:|
| 1 | Teclado | 2 |
| 2 | Ratón | 2 |

| pedido_id | producto_id | cantidad |
|---:|---:|---:|
| 101 | 1 | 3 |

El tercer intento llegó a descontar temporalmente una unidad, pero el
`INSERT` produjo `unique_violation`. PostgreSQL revirtió todos los cambios del
bloque antes de ejecutar el manejador, por eso el stock del teclado sigue en
2.

### Ejercicio práctico

Registra un ratón en el pedido 102 y después intenta registrar otro en el mismo
pedido. Comprueba el stock y las líneas.

### Solución paso a paso

1. La primera llamada consume una de las dos unidades disponibles.
2. La segunda llamada descuenta temporalmente la última unidad, pero el
   `INSERT` encuentra una línea duplicada y revierte ese descuento.
3. Consulta ambas tablas para verificarlo.

```sql
SELECT l49_agregar_linea(102, 2, 1) AS resultado;
SELECT l49_agregar_linea(102, 2, 1) AS resultado;

SELECT producto_id, stock
FROM l49_productos
WHERE producto_id = 2;

SELECT pedido_id, producto_id, cantidad
FROM l49_lineas
WHERE pedido_id = 102;
```

Resultados esperados:

| primera llamada | segunda llamada | stock del Ratón | línea conservada |
|---|---|---:|---|
| `OK: 1 x Ratón` | `ERROR: línea duplicada` | 1 | `(102, 2, 1)` |

### Buenas prácticas

- Captura condiciones concretas como `unique_violation`; evita `WHEN OTHERS`
  salvo que registres y vuelvas a lanzar los errores inesperados.
- No examines textos de error para tomar decisiones: usa nombres de condición
  o códigos `SQLSTATE`.
- Los bloques con `EXCEPTION` tienen coste adicional. Úsalos alrededor de la
  unidad de trabajo que realmente necesite recuperación.
- En una API real puede ser preferible devolver un tipo estructurado o dejar
  que la aplicación gestione el error, en lugar de devolver texto.

### PostgreSQL 18: novedad frente a concepto existente

`GET DIAGNOSTICS`, `ROW_COUNT`, los manejadores `EXCEPTION` y las
subtransacciones implícitas son anteriores a PostgreSQL 18. PostgreSQL 18 sí
añadió `=>` como sintaxis admitida para argumentos nombrados de cursores en
PL/pgSQL, pero esa novedad no interviene en esta función.

Documentación oficial: [estado de una sentencia y GET DIAGNOSTICS](https://www.postgresql.org/docs/18/plpgsql-statements.html),
[manejo de errores](https://www.postgresql.org/docs/18/plpgsql-control-structures.html),
[RAISE](https://www.postgresql.org/docs/18/plpgsql-errors-and-messages.html)
y [transacciones en PL/pgSQL](https://www.postgresql.org/docs/18/plpgsql-transactions.html).

## Lección 55 · Funciones tabulares con RETURNS TABLE y RETURN QUERY

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Crear una función PL/pgSQL que devuelva varias filas y varias columnas. A
diferencia de una función escalar, que devuelve un solo valor, podremos usarla
en `FROM` como si fuera una tabla.

`RETURNS TABLE` define los nombres y tipos de las columnas de salida.
`RETURN QUERY` ejecuta una consulta y añade todas sus filas al resultado de la
función.

### Datos mínimos reproducibles

```sql
DROP FUNCTION IF EXISTS l55_resumen_clientes(numeric);
DROP TABLE IF EXISTS l55_pedidos;
DROP TABLE IF EXISTS l55_clientes;

CREATE TABLE l55_clientes (
    cliente_id integer PRIMARY KEY,
    nombre text NOT NULL
);

CREATE TABLE l55_pedidos (
    pedido_id integer PRIMARY KEY,
    cliente_id integer NOT NULL REFERENCES l55_clientes,
    total numeric(10,2) NOT NULL CHECK (total >= 0)
);

INSERT INTO l55_clientes VALUES
    (1, 'Ana'),
    (2, 'Bruno'),
    (3, 'Carla');

INSERT INTO l55_pedidos VALUES
    (101, 1, 500.00),
    (102, 1, 250.00),
    (103, 2, 1200.00);
```

Carla no tiene pedidos. El `LEFT JOIN` de la función permitirá conservarla en
el informe cuando el mínimo solicitado sea cero.

### Crear la función tabular

```sql
CREATE OR REPLACE FUNCTION l55_resumen_clientes(
    p_minimo numeric DEFAULT 0
)
RETURNS TABLE (
    cliente_id integer,
    cliente text,
    numero_pedidos bigint,
    total_comprado numeric(12,2)
)
LANGUAGE plpgsql
STABLE
AS $$
BEGIN
    IF p_minimo < 0 THEN
        RAISE EXCEPTION 'El mínimo no puede ser negativo';
    END IF;

    RETURN QUERY
    SELECT c.cliente_id,
           c.nombre,
           count(p.pedido_id),
           coalesce(sum(p.total), 0)::numeric(12,2)
    FROM l55_clientes AS c
    LEFT JOIN l55_pedidos AS p
           ON p.cliente_id = c.cliente_id
    GROUP BY c.cliente_id, c.nombre
    HAVING coalesce(sum(p.total), 0) >= p_minimo
    ORDER BY coalesce(sum(p.total), 0) DESC,
             c.cliente_id;
END;
$$;
```

Usamos alias y nombres cualificados como `c.cliente_id`. Las columnas
declaradas en `RETURNS TABLE` también son variables de salida dentro de
PL/pgSQL; cualificar las columnas de las tablas evita ambigüedades.

`STABLE` informa al planificador de que la función consulta datos, pero no los
modifica, y que mantiene un resultado estable dentro de la misma sentencia.

### Ejecutar la función

```sql
SELECT *
FROM l55_resumen_clientes();
```

Resultado esperado:

| cliente_id | cliente | numero_pedidos | total_comprado |
|---:|---|---:|---:|
| 2 | Bruno | 1 | 1200.00 |
| 1 | Ana | 2 | 750.00 |
| 3 | Carla | 0 | 0.00 |

Como `p_minimo` tiene valor predeterminado `0`, se puede omitir el argumento.
La función devuelve filas, por eso se llama en `FROM` y se escribe `SELECT *`.

### Ejercicio práctico

Obtén únicamente los clientes que hayan comprado al menos `700.00`. Después,
usa la función dentro de otra consulta para quedarte con quienes tengan más de
un pedido.

### Solución paso a paso

1. Pasa `700.00` al parámetro:

```sql
SELECT *
FROM l55_resumen_clientes(700.00);
```

Resultado esperado:

| cliente_id | cliente | numero_pedidos | total_comprado |
|---:|---|---:|---:|
| 2 | Bruno | 1 | 1200.00 |
| 1 | Ana | 2 | 750.00 |

2. Trata el resultado como una tabla y añade otro filtro:

```sql
SELECT cliente, numero_pedidos, total_comprado
FROM l55_resumen_clientes(700.00)
WHERE numero_pedidos > 1;
```

Resultado esperado:

| cliente | numero_pedidos | total_comprado |
|---|---:|---:|
| Ana | 2 | 750.00 |

3. La validación PL/pgSQL rechaza importes negativos:

```sql
SELECT *
FROM l55_resumen_clientes(-1);
```

Resultado esperado:

```text
ERROR: El mínimo no puede ser negativo
```

### Buenas prácticas

- Usa `RETURNS TABLE` cuando los nombres y tipos de salida sean conocidos.
- Cualifica las columnas de las tablas para evitar conflictos con parámetros y
  columnas de salida.
- Declara `STABLE` solo si la función no modifica datos y cumple esa promesa.
- Para una consulta sin validaciones ni lógica procedural, una función
  `LANGUAGE SQL` puede ser más sencilla.
- `RETURN QUERY` añade filas al resultado; no termina inmediatamente la
  función. El código posterior todavía se ejecutaría.
- Evita construir SQL dinámico cuando una consulta con parámetros sea
  suficiente.

### PostgreSQL 18: novedad frente a concepto existente

`RETURNS TABLE`, las funciones que devuelven conjuntos y `RETURN QUERY` son
anteriores a PostgreSQL 18. Esta lección verifica su sintaxis y comportamiento
actuales en PostgreSQL 18; no son novedades de esta versión.

Documentación oficial: [visión general de PL/pgSQL](https://www.postgresql.org/docs/18/plpgsql-overview.html),
[declaraciones y RETURNS TABLE](https://www.postgresql.org/docs/18/plpgsql-declarations.html),
[RETURN QUERY](https://www.postgresql.org/docs/18/plpgsql-control-structures.html)
y [CREATE FUNCTION](https://www.postgresql.org/docs/18/sql-createfunction.html).

## Lección 56 · Procedimientos por lotes con COMMIT AND CHAIN

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Procesar pedidos en lotes y confirmar cada lote por separado desde un
procedimiento PL/pgSQL.

Una función se ejecuta dentro de la transacción de la consulta que la llama y
no puede hacer `COMMIT`. Un procedimiento invocado con `CALL` puede controlar
transacciones en determinados contextos. `COMMIT AND CHAIN` confirma el lote
actual e inicia inmediatamente otra transacción conservando sus
características.

### Datos mínimos reproducibles

```sql
DROP PROCEDURE IF EXISTS l56_procesar_pedidos(integer);
DROP TABLE IF EXISTS l56_historial_lotes;
DROP TABLE IF EXISTS l56_pedidos;

CREATE TABLE l56_pedidos (
    pedido_id integer PRIMARY KEY,
    estado text NOT NULL CHECK (estado IN ('pendiente', 'procesado'))
);

CREATE TABLE l56_historial_lotes (
    lote_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    filas_procesadas integer NOT NULL CHECK (filas_procesadas > 0)
);

INSERT INTO l56_pedidos VALUES
    (101, 'pendiente'),
    (102, 'pendiente'),
    (103, 'pendiente'),
    (104, 'pendiente'),
    (105, 'pendiente');
```

### Crear el procedimiento

```sql
CREATE OR REPLACE PROCEDURE l56_procesar_pedidos(
    p_tamano_lote integer
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_filas integer;
BEGIN
    IF p_tamano_lote <= 0 THEN
        RAISE EXCEPTION 'El tamaño del lote debe ser positivo';
    END IF;

    LOOP
        WITH seleccion AS (
            SELECT pedido_id
            FROM l56_pedidos
            WHERE estado = 'pendiente'
            ORDER BY pedido_id
            LIMIT p_tamano_lote
            FOR UPDATE
        )
        UPDATE l56_pedidos AS p
        SET estado = 'procesado'
        FROM seleccion AS s
        WHERE p.pedido_id = s.pedido_id;

        GET DIAGNOSTICS v_filas = ROW_COUNT;

        EXIT WHEN v_filas = 0;

        INSERT INTO l56_historial_lotes (filas_procesadas)
        VALUES (v_filas);

        COMMIT AND CHAIN;
    END LOOP;
END;
$$;
```

En cada vuelta:

1. la CTE selecciona como máximo `p_tamano_lote` pedidos pendientes;
2. el `UPDATE` procesa únicamente ese grupo;
3. `GET DIAGNOSTICS` obtiene cuántas filas fueron modificadas;
4. se registra el tamaño del lote;
5. `COMMIT AND CHAIN` confirma los cambios y abre la siguiente transacción.

### Ejecutar correctamente

Ejecuta `CALL` como sentencia independiente, con el autocommit normal de
`psql`. No lo encierres entre `BEGIN` y `COMMIT`:

```sql
CALL l56_procesar_pedidos(2);
```

Comprueba los pedidos:

```sql
SELECT pedido_id, estado
FROM l56_pedidos
ORDER BY pedido_id;
```

Resultado esperado:

| pedido_id | estado |
|---:|---|
| 101 | procesado |
| 102 | procesado |
| 103 | procesado |
| 104 | procesado |
| 105 | procesado |

El historial muestra dos lotes de dos filas y uno de una:

```sql
SELECT lote_id, filas_procesadas
FROM l56_historial_lotes
ORDER BY lote_id;
```

| lote_id | filas_procesadas |
|---:|---:|
| 1 | 2 |
| 2 | 2 |
| 3 | 1 |

### Ejercicio práctico

Añade tres pedidos nuevos y procésalos en un lote de tamaño `3`. Comprueba el
número total de pedidos procesados y el nuevo registro del historial.

### Solución paso a paso

1. Inserta los pedidos pendientes:

```sql
INSERT INTO l56_pedidos VALUES
    (106, 'pendiente'),
    (107, 'pendiente'),
    (108, 'pendiente');
```

2. Invoca el procedimiento como sentencia independiente:

```sql
CALL l56_procesar_pedidos(3);
```

3. Comprueba el estado y el historial:

```sql
SELECT estado, count(*) AS pedidos
FROM l56_pedidos
GROUP BY estado;

SELECT lote_id, filas_procesadas
FROM l56_historial_lotes
ORDER BY lote_id;
```

Resultados esperados:

| estado | pedidos |
|---|---:|
| procesado | 8 |

| lote_id | filas_procesadas |
|---:|---:|
| 1 | 2 |
| 2 | 2 |
| 3 | 1 |
| 4 | 3 |

### Restricción importante

Esto no funciona:

```sql
BEGIN;
CALL l56_procesar_pedidos(2);
ROLLBACK;
```

Si `CALL` se ejecuta dentro de un bloque de transacción explícito, el
procedimiento no puede ejecutar `COMMIT` ni `ROLLBACK`. Además, los lotes ya
confirmados no se deshacen si un lote posterior falla.

### Buenas prácticas

- Usa control transaccional interno solo cuando necesites confirmaciones por
  lotes; para una operación atómica normal, deja que la aplicación gestione la
  transacción.
- Haz que cada lote pueda repetirse con seguridad o registra el progreso.
- No ejecutes este `CALL` dentro de `BEGIN ... COMMIT`.
- Un procedimiento `SECURITY DEFINER` no puede controlar transacciones.
- Tampoco puede hacerlo un procedimiento definido con una cláusula `SET`.
- Mantén los lotes suficientemente pequeños para reducir bloqueos, pero no tan
  pequeños que el coste de confirmar cada uno domine el trabajo.

### PostgreSQL 18: novedad frente a concepto existente

Los procedimientos, `CALL` y el control de transacciones desde procedimientos
son anteriores a PostgreSQL 18. `COMMIT AND CHAIN` tampoco es una novedad de
esta versión. La lección verifica sus reglas actuales en PostgreSQL 18.

Documentación oficial: [gestión de transacciones en PL/pgSQL](https://www.postgresql.org/docs/18/plpgsql-transactions.html),
[CALL](https://www.postgresql.org/docs/18/sql-call.html),
[CREATE PROCEDURE](https://www.postgresql.org/docs/18/sql-createprocedure.html)
y [procedimientos definidos por el usuario](https://www.postgresql.org/docs/18/xproc.html).

## Lección 57 · Auditoría con TG_OP, OLD, NEW y WHEN

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Registrar automáticamente las altas, cambios relevantes y eliminaciones del
catálogo de productos. Usaremos una sola función de trigger para distinguir:

- `TG_OP = 'INSERT'`, con la fila nueva en `NEW`;
- `TG_OP = 'UPDATE'`, con las versiones anterior y nueva;
- `TG_OP = 'DELETE'`, con la fila eliminada en `OLD`.

Además, el trigger de actualización solo auditará cambios reales de `precio` o
`stock`; modificar únicamente el nombre no creará ruido en el historial.

### Datos mínimos reproducibles

```sql
DROP TABLE IF EXISTS l57_auditoria_productos;
DROP TABLE IF EXISTS l57_productos;

CREATE TABLE l57_productos (
    producto_id integer PRIMARY KEY,
    nombre text NOT NULL,
    precio numeric(10,2) NOT NULL CHECK (precio >= 0),
    stock integer NOT NULL CHECK (stock >= 0)
);

CREATE TABLE l57_auditoria_productos (
    auditoria_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    operacion text NOT NULL,
    producto_id integer NOT NULL,
    antes jsonb,
    despues jsonb
);
```

Guardamos las imágenes completas de la fila como `jsonb`. Así, la tabla de
auditoría no tiene que repetir todas las columnas del catálogo.

### Función de auditoría

```sql
CREATE OR REPLACE FUNCTION l57_auditar_producto()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO l57_auditoria_productos (
            operacion, producto_id, antes, despues
        )
        VALUES (
            TG_OP, NEW.producto_id, NULL, to_jsonb(NEW)
        );

    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO l57_auditoria_productos (
            operacion, producto_id, antes, despues
        )
        VALUES (
            TG_OP, NEW.producto_id,
            to_jsonb(OLD), to_jsonb(NEW)
        );

    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO l57_auditoria_productos (
            operacion, producto_id, antes, despues
        )
        VALUES (
            TG_OP, OLD.producto_id, to_jsonb(OLD), NULL
        );
    END IF;

    RETURN NULL;
END;
$$;
```

Es un trigger `AFTER`: la operación principal ya se realizó y PostgreSQL
ignora el valor devuelto por la función. `RETURN NULL` es apropiado aquí.

### Crear los triggers

```sql
CREATE TRIGGER l57_auditar_insert_delete
AFTER INSERT OR DELETE ON l57_productos
FOR EACH ROW
EXECUTE FUNCTION l57_auditar_producto();

CREATE TRIGGER l57_auditar_precio_stock
AFTER UPDATE OF precio, stock ON l57_productos
FOR EACH ROW
WHEN (
    OLD.precio IS DISTINCT FROM NEW.precio
    OR OLD.stock IS DISTINCT FROM NEW.stock
)
EXECUTE FUNCTION l57_auditar_producto();
```

`UPDATE OF precio, stock` exige que alguna de esas columnas aparezca en el
`SET`. La condición `WHEN` comprueba además que su valor haya cambiado
realmente. `IS DISTINCT FROM` también compara correctamente valores nulos.

### Prueba completa

```sql
INSERT INTO l57_productos
VALUES (1, 'Portátil', 999.00, 10);

UPDATE l57_productos
SET precio = 899.00,
    stock = 8
WHERE producto_id = 1;

UPDATE l57_productos
SET nombre = 'Portátil Pro'
WHERE producto_id = 1;

UPDATE l57_productos
SET stock = stock
WHERE producto_id = 1;

DELETE FROM l57_productos
WHERE producto_id = 1;
```

Las dos actualizaciones intermedias no generan auditoría: la primera solo
cambia `nombre`; la segunda menciona `stock`, pero conserva el mismo valor.

### Resultado esperado

```sql
SELECT auditoria_id,
       operacion,
       producto_id,
       antes ->> 'precio' AS precio_antes,
       despues ->> 'precio' AS precio_despues,
       antes ->> 'stock' AS stock_antes,
       despues ->> 'stock' AS stock_despues
FROM l57_auditoria_productos
ORDER BY auditoria_id;
```

| auditoria_id | operacion | producto_id | precio_antes | precio_despues | stock_antes | stock_despues |
|---:|---|---:|---:|---:|---:|---:|
| 1 | INSERT | 1 | NULL | 999.00 | NULL | 10 |
| 2 | UPDATE | 1 | 999.00 | 899.00 | 10 | 8 |
| 3 | DELETE | 1 | 899.00 | NULL | 8 | NULL |

### Ejercicio práctico

Inserta un monitor, cambia únicamente su nombre y después reduce su stock de 5
a 4. Comprueba cuántas entradas de auditoría se crean para el producto.

### Solución paso a paso

```sql
INSERT INTO l57_productos
VALUES (2, 'Monitor', 249.00, 5);

UPDATE l57_productos
SET nombre = 'Monitor 27 pulgadas'
WHERE producto_id = 2;

UPDATE l57_productos
SET stock = 4
WHERE producto_id = 2;

SELECT operacion,
       antes ->> 'stock' AS stock_antes,
       despues ->> 'stock' AS stock_despues
FROM l57_auditoria_productos
WHERE producto_id = 2
ORDER BY auditoria_id;
```

Resultado esperado:

| operacion | stock_antes | stock_despues |
|---|---:|---:|
| INSERT | NULL | 5 |
| UPDATE | 5 | 4 |

Se crean dos entradas, no tres: el cambio de `nombre` no cumple el evento
`UPDATE OF precio, stock`.

### Buenas prácticas

- Protege la tabla de auditoría para que la aplicación pueda insertar mediante
  el trigger, pero no borrar o modificar el historial directamente.
- Añade fecha, usuario y un identificador de petición cuando necesites
  trazabilidad operativa completa.
- Define una política de conservación o particionamiento para historiales
  grandes.
- Usa `WHEN` para evitar llamadas innecesarias a la función.
- Recuerda que `UPDATE OF columna` comprueba que la columna aparezca en `SET`;
  no garantiza que el valor sea diferente. Por eso añadimos `WHEN`.
- La auditoría forma parte de la misma transacción: si la operación principal
  se revierte, su entrada de auditoría también se revierte.

### PostgreSQL 18: novedad frente a concepto existente

`TG_OP`, `OLD`, `NEW`, los triggers por columna y la cláusula `WHEN` son
anteriores a PostgreSQL 18. Esta lección verifica su comportamiento actual en
PostgreSQL 18; no son novedades de esta versión.

Documentación oficial: [funciones de trigger PL/pgSQL](https://www.postgresql.org/docs/18/plpgsql-trigger.html),
[CREATE TRIGGER](https://www.postgresql.org/docs/18/sql-createtrigger.html) y
[comportamiento de los triggers](https://www.postgresql.org/docs/18/trigger-definition.html).

# Funciones y modelado específicos de PostgreSQL 18

Este bloque agrupa las lecciones relacionadas para estudiar el tema de
forma progresiva.

## Lección 16 · Columnas generadas virtuales

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Una columna generada virtual se calcula al leer la fila y no almacena
físicamente el valor derivado.

### Ejemplo ejecutable

CREATE TEMP TABLE l16_lineas(  
id int PRIMARY KEY,  
cantidad int,  
precio numeric(10,2),  
descuento numeric(5,2) DEFAULT 0,  
subtotal numeric(12,2) GENERATED ALWAYS AS
(ROUND(cantidad\*precio\*(1-descuento/100),2)) VIRTUAL  
);  
INSERT INTO l16_lineas(id,cantidad,precio,descuento) VALUES
(1,2,50,0),(2,1,25,10);  
SELECT \* FROM l16_lineas ORDER BY id;

### Resultado esperado

| **Comprobación:** Fila 1 subtotal 100.00; fila 2 subtotal 22.50. |
|------------------------------------------------------------------|

### Ejercicio práctico

Añade una columna virtual total_con_impuesto con un factor 1.08.

### Solución explicada

ALTER TABLE ... ADD COLUMN ... GENERATED ALWAYS AS
(ROUND(cantidad\*precio\*(1-descuento/100)\*1.08,2)) VIRTUAL;

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18: columnas generadas VIRTUAL y opción virtual por defecto cuando no se especifica STORED. |
|--------------------------------------------------------------------------------------------------------------------------------|

## Lección 17 · UUIDv7: identificadores ordenables por tiempo

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

UUIDv7 incorpora información temporal y es útil como clave distribuida
con mejor localidad que UUIDv4.

### Ejemplo ejecutable

CREATE TEMP TABLE l17_pedidos(id uuid PRIMARY KEY DEFAULT
uuidv7(),cliente text,total numeric(10,2));  
INSERT INTO l17_pedidos(cliente,total) VALUES
('Ana',125),('Luis',300),('Marta',80);  
SELECT cliente,uuid_extract_version(id) AS
version,uuid_extract_timestamp(id) AS momento  
FROM l17_pedidos  
ORDER BY id;

### Resultado esperado

| **Comprobación:** Todos los UUID tendrán version = 7. Las marcas temporales serán próximas al momento de inserción. |
|---------------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Genera UUIDv7 desplazados -2 days, -1 day y actual; ordénalos por UUID.

### Solución explicada

Usa uuidv7(interval) y ORDER BY id. El orden reflejará aproximadamente
la secuencia temporal.

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18: uuidv7(), uuidv4() y funciones de extracción asociadas. |
|------------------------------------------------------------------------------------------------|

## Lección 18 · Periodos sin solapamiento con WITHOUT OVERLAPS

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

PostgreSQL 18 permite expresar claves temporales que prohíben periodos
solapados para un mismo identificador.

### Ejemplo ejecutable

CREATE EXTENSION IF NOT EXISTS btree_gist;  
CREATE TEMP TABLE l18_precios(  
producto_id int NOT NULL,  
vigencia daterange NOT NULL,  
precio numeric(10,2) NOT NULL,  
PRIMARY KEY(producto_id,vigencia WITHOUT OVERLAPS)  
);  
INSERT INTO l18_precios VALUES  
(1,daterange('2026-01-01','2026-04-01','\[)'),300),  
(1,daterange('2026-04-01','2026-07-01','\[)'),280);  
SELECT \* FROM l18_precios WHERE vigencia @\> DATE '2026-05-15';

### Resultado esperado

| **Comprobación:** Se devuelve el periodo 2026-04-01 a 2026-07-01 con precio 280. |
|----------------------------------------------------------------------------------|

### Ejercicio práctico

Intenta insertar un periodo 2026-03-15 a 2026-05-01 para el mismo
producto.

### Solución explicada

La restricción debe rechazarlo porque se solapa con periodos existentes.

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18: sintaxis WITHOUT OVERLAPS en claves UNIQUE/PRIMARY KEY. |
|------------------------------------------------------------------------------------------------|

## Lección 19 · Claves foráneas temporales con PERIOD

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

PERIOD permite exigir que un intervalo de la tabla hija esté
completamente cubierto por intervalos válidos de la tabla padre.

### Ejemplo ejecutable

CREATE EXTENSION IF NOT EXISTS btree_gist;  
CREATE TEMP TABLE l19_disp(  
producto_id int, periodo daterange NOT NULL,  
PRIMARY KEY(producto_id,periodo WITHOUT OVERLAPS)  
);  
INSERT INTO l19_disp VALUES  
(1,daterange('2026-01-01','2026-04-01','\[)')),(1,daterange('2026-04-01','2026-07-01','\[)'));  
CREATE TEMP TABLE l19_promo(  
id int PRIMARY KEY, producto_id int, periodo daterange,  
FOREIGN KEY(producto_id,PERIOD periodo) REFERENCES
l19_disp(producto_id,PERIOD periodo)  
);  
INSERT INTO l19_promo VALUES
(101,1,daterange('2026-03-01','2026-05-01','\[)'));

### Resultado esperado

| **Comprobación:** La promoción se acepta porque la unión de los periodos padre cubre completamente marzo-mayo. |
|----------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Crea un hueco en disponibilidad e intenta insertar una promoción que lo
atraviese.

### Solución explicada

La clave foránea temporal debe rechazarla con foreign_key_violation.

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18: claves foráneas temporales con PERIOD. |
|-------------------------------------------------------------------------------|

## Lección 25 · COPY tolerante a errores: REJECT_LIMIT

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

COPY puede ignorar errores de conversión con ON_ERROR ignore. PostgreSQL
18 permite limitar cuántas filas erróneas se toleran con REJECT_LIMIT.

### Ejemplo ejecutable

CREATE TEMP TABLE l25_productos(id int PRIMARY KEY,nombre text,precio
numeric(10,2),stock int);  
-- En psql:  
COPY l25_productos(id,nombre,precio,stock) FROM STDIN  
WITH (FORMAT csv,HEADER true,ON_ERROR ignore,REJECT_LIMIT
1,LOG_VERBOSITY silent);  
id,nombre,precio,stock  
1,Monitor,299.90,10  
2,Teclado,no_es_numero,15  
3,Ratón,25.50,30  
\\  
SELECT \* FROM l25_productos ORDER BY id;

### Resultado esperado

| **Comprobación:** Se importan Monitor y Ratón; la fila del Teclado se descarta por error de conversión. |
|---------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Repite con dos errores y REJECT_LIMIT 2.

### Solución explicada

Mientras no se supere el límite, las filas válidas se cargan. CHECK, FK
o duplicados no son errores de conversión ignorables automáticamente.

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18: REJECT_LIMIT y LOG_VERBOSITY silent para COPY con errores ignorables. |
|--------------------------------------------------------------------------------------------------------------|

## Lección 26 · Vistas materializadas para informes

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

Una vista materializada almacena físicamente el resultado de una
consulta. REFRESH recalcula el contenido; CONCURRENTLY permite refrescar
manteniendo lecturas.

### Ejemplo ejecutable

CREATE TABLE l26_lineas(producto text,cantidad int,precio
numeric(10,2));  
INSERT INTO l26_lineas VALUES
('Monitor',3,290),('Teclado',2,50),('Ratón',3,25);  
CREATE MATERIALIZED VIEW l26_resumen AS  
SELECT producto,SUM(cantidad)
unidades,SUM(cantidad\*precio)::numeric(12,2) ventas  
FROM l26_lineas GROUP BY producto;  
CREATE UNIQUE INDEX l26_resumen_uq ON l26_resumen(producto);  
SELECT \* FROM l26_resumen ORDER BY producto;

### Resultado esperado

| **Comprobación:** Monitor, Ratón y Teclado aparecen con sus unidades/ventas agregadas. |
|----------------------------------------------------------------------------------------|

### Ejercicio práctico

Inserta una venta nueva, comprueba que la vista no cambia y ejecuta
REFRESH MATERIALIZED VIEW CONCURRENTLY.

### Solución explicada

Después del REFRESH el resumen se actualiza. CONCURRENTLY exige un
índice UNIQUE adecuado.

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18 relacionada: COPY TO puede usar directamente una vista materializada poblada. |
|---------------------------------------------------------------------------------------------------------------------|

## Lección 27 · Búsquedas Unicode con casefold()

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

casefold() realiza un plegado Unicode más completo que lower(), útil
para equivalencias como Straße y STRASSE.

### Ejemplo ejecutable

SELECT lower('Straße' COLLATE pg_unicode_fast) AS lower_val,  
casefold('Straße' COLLATE pg_unicode_fast) AS folded;  
  
CREATE TEMP TABLE l27_productos(id int PRIMARY KEY,nombre text);  
INSERT INTO l27_productos VALUES (1,'Straße USB-Adapter'),(2,'STRASSE
Netzteil'),(3,'Büro-Monitor');  
SELECT \* FROM l27_productos  
WHERE casefold(nombre COLLATE pg_unicode_fast) LIKE
'%'\|\|casefold('strasse' COLLATE pg_unicode_fast)\|\|'%';

### Resultado esperado

| **Comprobación:** casefold convierte Straße a strasse y la búsqueda encuentra las filas 1 y 2. |
|------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Busca BÜRO sin distinguir mayúsculas/minúsculas.

### Solución explicada

Aplica casefold() tanto a la columna como al parámetro de búsqueda.

### PostgreSQL 18

| **Versión:** Novedad de PostgreSQL 18: casefold() y la intercalación integrada pg_unicode_fast. |
|-------------------------------------------------------------------------------------------------|

## Lección 28 · Búsqueda aproximada con pg_trgm

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

pg_trgm compara trigramas y permite búsquedas parciales o tolerantes a
errores tipográficos. Puede usar índices GIN o GiST.

### Ejemplo ejecutable

CREATE EXTENSION IF NOT EXISTS pg_trgm;  
CREATE TABLE l28_productos(id int PRIMARY KEY,nombre text);  
INSERT INTO l28_productos VALUES (1,'Büro-Monitor'),(2,'Monitor 27
Zoll'),(3,'Monitorkabel HDMI'),(4,'Gaming-Maus');  
CREATE INDEX l28_trgm_idx ON l28_productos USING gin((casefold(nombre
COLLATE pg_unicode_fast)) gin_trgm_ops);  
SELECT id,nombre  
FROM l28_productos  
WHERE word_similarity(casefold('monotor' COLLATE
pg_unicode_fast),casefold(nombre COLLATE pg_unicode_fast))\>=0.40  
ORDER BY id;

### Resultado esperado

| **Comprobación:** Deben aparecer los tres nombres relacionados con monitor; el umbral puede necesitar ajuste con datos reales. |
|--------------------------------------------------------------------------------------------------------------------------------|

### Ejercicio práctico

Compara el plan de LIKE %monitor% con y sin el índice trigramático en
una tabla grande.

### Solución explicada

Usa EXPLAIN (ANALYZE,BUFFERS). En tablas pequeñas un Seq Scan puede
seguir siendo correcto.

### PostgreSQL 18

| **Versión:** pg_trgm no es nuevo; en PostgreSQL 18 se combina bien con casefold() y pg_unicode_fast. |
|------------------------------------------------------------------------------------------------------|

# Apéndice · Ruta de estudio recomendada

Orden sugerido si quieres repetir el curso desde cero:

**Fundamentos SQL:** Lección 2, Lección 3, Lección 4, Lección 5

**Consultas avanzadas:** Lección 29, Lección 41, Lección 47, Lección 50, Lección 58

**Ventanas:** Lección 6, Lección 7, Lección 24, Lección 45, Lección 51

**Rendimiento:** Lección 8, Lección 21, Lección 44, Lección 52, Lección 53, Lección 59

**Seguridad:** Lección 9, Lección 22, Lección 42, Lección 46, Lección 54

**PL/pgSQL:** Lección 10, Lección 11, Lección 12, Lección 43, Lección 49, Lección 55, Lección 56, Lección 57

**Administración:** Lección 1, Lección 13, Lección 14, Lección 15,
Lección 23, Lección 48

**Funciones PostgreSQL 18:** Lección 16, Lección 17, Lección 18, Lección
19, Lección 25, Lección 26, Lección 27, Lección 28

**Jerarquías:** Lección 29

**Concurrencia:** Lección 30, Lección 31, Lección 32, Lección 33, Lección 34, Lección 60

## Buenas prácticas generales

- Prueba primero en una base de desarrollo; EXPLAIN ANALYZE ejecuta
  realmente la sentencia.

- Usa transacciones para cambios que afecten varias tablas.

- No desactives autovacuum globalmente salvo que sepas exactamente por
  qué.

- Concede permisos a roles de grupo y aplica mínimo privilegio.

- No crees índices “por si acaso”: mide con EXPLAIN (ANALYZE, BUFFERS).

- Parametriza entradas de usuario (\$1, \$2, ...) y evita concatenar
  SQL.

- Cuando una característica sea específica de PostgreSQL 18, comprueba
  SHOW server_version antes de probarla.

# Concurrencia, bloqueos y eventos

Bloque avanzado sobre colas de trabajo, bloqueos, notificaciones, outbox
y aislamiento transaccional.

## Lección 30 · Colas de trabajo con FOR UPDATE SKIP LOCKED

↑ Volver al índice

### Idea principal

Cuando varios workers procesan pedidos en paralelo, FOR UPDATE bloquea
la fila elegida y SKIP LOCKED permite que otros workers salten las filas
ya reclamadas. Es un patrón muy útil para colas de trabajo basadas en
tablas.

### Ejemplo ejecutable

DROP TABLE IF EXISTS l30_pedidos;  
CREATE TABLE l30_pedidos (  
pedido_id integer PRIMARY KEY,  
cliente text NOT NULL,  
estado text NOT NULL DEFAULT 'pendiente',  
trabajador text  
);  
INSERT INTO l30_pedidos (pedido_id, cliente) VALUES  
(101,'Ana'),(102,'Luis'),(103,'Marta'),(104,'Elena');  
  
WITH siguiente AS (  
SELECT pedido_id  
FROM l30_pedidos  
WHERE estado='pendiente'  
ORDER BY pedido_id  
FOR UPDATE SKIP LOCKED  
LIMIT 1  
)  
UPDATE l30_pedidos p  
SET estado='procesando', trabajador='worker-a'  
FROM siguiente s  
WHERE p.pedido_id=s.pedido_id  
RETURNING p.pedido_id, p.cliente, p.estado, p.trabajador;

### Resultado esperado

pedido_id \| cliente \| estado \| trabajador  
-----------+---------+-------------+------------  
101 \| Ana \| procesando \| worker-a

### Ejercicio práctico

Reclama el siguiente pedido pendiente para worker-b sin conocer antes su
pedido_id.

### Solución explicada

WITH siguiente AS (  
SELECT pedido_id FROM l30_pedidos  
WHERE estado='pendiente'  
ORDER BY pedido_id  
FOR UPDATE SKIP LOCKED  
LIMIT 1  
)  
UPDATE l30_pedidos p  
SET estado='procesando', trabajador='worker-b'  
FROM siguiente s  
WHERE p.pedido_id=s.pedido_id  
RETURNING p.pedido_id, p.cliente;

Buena práctica: confirma rápido la transacción que reclama el trabajo;
no mantengas el bloqueo mientras haces llamadas HTTP lentas.

### PostgreSQL 18

SKIP LOCKED existe desde versiones anteriores. PostgreSQL 18 añade la
posibilidad de referirse explícitamente a OLD y NEW en RETURNING, útil
para devolver el cambio de estado en una sola sentencia.

## Lección 31 · Diagnóstico de bloqueos con pg_stat_activity y pg_locks

↑ Volver al índice

### Idea principal

Cuando una sesión espera un bloqueo, pg_stat_activity muestra el estado
y pg_blocking_pids() identifica directamente qué PID la bloquea.
pg_locks permite inspeccionar el tipo de bloqueo, si fue concedido y
desde cuándo espera.

### Ejemplo ejecutable

-- Sesión A  
BEGIN;  
UPDATE l31_stock SET stock=stock-1 WHERE producto_id=1;  
  
-- Sesión B  
BEGIN;  
SET LOCAL lock_timeout='30s';  
UPDATE l31_stock SET stock=stock-2 WHERE producto_id=1;  
  
-- Sesión de diagnóstico  
SELECT bloqueada.application_name AS bloqueada,  
bloqueadora.application_name AS bloqueadora,  
bloqueada.wait_event_type,  
bloqueada.wait_event  
FROM pg_stat_activity bloqueada  
CROSS JOIN LATERAL unnest(pg_blocking_pids(bloqueada.pid)) b(pid)  
JOIN pg_stat_activity bloqueadora ON bloqueadora.pid=b.pid;

### Resultado esperado

bloqueada \| bloqueadora \| wait_event_type \| wait_event  
---------------+--------------+-----------------+---------------  
l31_worker_b \| l31_worker_a \| Lock \| transactionid

### Ejercicio práctico

¿Qué regla simple reduce mucho el riesgo de deadlocks cuando debes
bloquear varias filas?

### Solución explicada

Bloquea siempre las filas en un orden estable, por ejemplo:  
SELECT producto_id, stock  
FROM l31_stock  
WHERE producto_id IN (1,2)  
ORDER BY producto_id  
FOR UPDATE;

Buena práctica: si ocurre un deadlock, PostgreSQL cancela una
transacción; la aplicación debe hacer ROLLBACK y reintentar la
transacción completa.

### PostgreSQL 18

pg_stat_activity, pg_locks y pg_blocking_pids() ya existían. PostgreSQL
18 incorpora log_lock_failures para registrar información adicional
cuando fallan ciertas adquisiciones de bloqueo, como NOWAIT.

## Lección 32 · Avisos en tiempo real con LISTEN, NOTIFY y triggers

↑ Volver al índice

### Idea principal

LISTEN mantiene una conexión escuchando un canal; NOTIFY o pg_notify()
envían avisos al confirmar la transacción. Un trigger AFTER INSERT puede
despertar a un proceso NestJS cuando se crea un pedido.

### Ejemplo ejecutable

CREATE OR REPLACE FUNCTION l32_notificar_pedido()  
RETURNS trigger LANGUAGE plpgsql AS \$\$  
BEGIN  
PERFORM pg_notify(  
'pedidos_nuevos',  
json_build_object('pedido_id',NEW.pedido_id,'estado',NEW.estado)::text  
);  
RETURN NEW;  
END; \$\$;  
  
CREATE TRIGGER l32_pedido_insertado  
AFTER INSERT ON l32_pedidos  
FOR EACH ROW EXECUTE FUNCTION l32_notificar_pedido();  
  
-- En otra conexión  
LISTEN pedidos_nuevos;

### Resultado esperado

Al hacer COMMIT de un nuevo pedido, el listener recibe un aviso
asíncrono con un payload JSON. Si la transacción termina con ROLLBACK,
el aviso no se entrega.

### Ejercicio práctico

Crea un segundo canal pedidos_estado que avise solo cuando OLD.estado
sea distinto de NEW.estado.

### Solución explicada

CREATE OR REPLACE FUNCTION l32_notificar_estado()  
RETURNS trigger LANGUAGE plpgsql AS \$\$  
BEGIN  
PERFORM pg_notify('pedidos_estado',  
json_build_object('pedido_id',NEW.pedido_id,  
'anterior',OLD.estado,  
'nuevo',NEW.estado)::text);  
RETURN NEW;  
END; \$\$;  
  
CREATE TRIGGER l32_estado_modificado  
AFTER UPDATE OF estado ON l32_pedidos  
FOR EACH ROW  
WHEN (OLD.estado IS DISTINCT FROM NEW.estado)  
EXECUTE FUNCTION l32_notificar_estado();

Buena práctica: para eventos que no se pueden perder, guarda el evento
en una tabla outbox y usa NOTIFY solo para despertar al worker.

### PostgreSQL 18

LISTEN/NOTIFY no son nuevos en PostgreSQL 18. Su comportamiento
transaccional sigue siendo clave: las notificaciones se entregan tras
COMMIT. No son una cola duradera.

## Lección 33 · Patrón transactional outbox

↑ Volver al índice

### Idea principal

El patrón outbox guarda el pedido y un evento persistente en la misma
transacción. Así, si la aplicación se cae, el evento sigue en PostgreSQL
y puede reintentarse. Los workers pueden reclamar eventos con SKIP
LOCKED.

### Ejemplo ejecutable

CREATE TABLE l33_outbox (  
evento_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,  
tipo text NOT NULL,  
agregado_id integer NOT NULL,  
payload jsonb NOT NULL,  
estado text NOT NULL DEFAULT 'pendiente',  
trabajador text,  
creado_en timestamptz NOT NULL DEFAULT current_timestamp  
);  
  
CREATE OR REPLACE FUNCTION l33_crear_evento_pedido()  
RETURNS trigger LANGUAGE plpgsql AS \$\$  
BEGIN  
INSERT INTO l33_outbox(tipo,agregado_id,payload)  
VALUES ('pedido.creado', NEW.pedido_id,  
jsonb_build_object('pedido_id',NEW.pedido_id,'cliente',NEW.cliente));  
RETURN NEW;  
END; \$\$;

### Resultado esperado

Al insertar un pedido y hacer COMMIT existe también una fila pendiente
en l33_outbox. Si se hace ROLLBACK, no queda ni el pedido ni el evento.

### Ejercicio práctico

Reclama en un solo lote hasta dos eventos pendientes para worker-b.

### Solución explicada

WITH lote AS (  
SELECT evento_id FROM l33_outbox  
WHERE estado='pendiente'  
ORDER BY evento_id  
FOR UPDATE SKIP LOCKED  
LIMIT 2  
)  
UPDATE l33_outbox o  
SET estado='procesando', trabajador='worker-b'  
FROM lote l  
WHERE o.evento_id=l.evento_id  
RETURNING o.evento_id,o.agregado_id,o.estado,o.trabajador;

Buena práctica: el consumidor debe ser idempotente, porque un evento
puede publicarse de nuevo si el proceso falla antes de marcarlo como
procesado.

### PostgreSQL 18

El patrón outbox usa funciones antiguas de PostgreSQL; PostgreSQL 18
aporta RETURNING con referencias explícitas OLD/NEW, que simplifica
auditorías de cambios al reclamar eventos.

## Lección 34 · Aislamiento SERIALIZABLE y reintentos

↑ Volver al índice

### Idea principal

SERIALIZABLE protege reglas que dependen de varias filas y que podrían
romperse aunque las transacciones actualicen filas distintas. PostgreSQL
detecta dependencias peligrosas y aborta una transacción con SQLSTATE
40001.

### Ejemplo ejecutable

BEGIN ISOLATION LEVEL SERIALIZABLE;  
  
WITH inventario AS (  
SELECT SUM(stock) AS stock_total  
FROM l34_stock_almacen  
)  
UPDATE l34_stock_almacen s  
SET stock=0  
FROM inventario i  
WHERE s.almacen_id=1  
AND s.stock\>0  
AND i.stock_total\>1  
RETURNING s.almacen_id,s.almacen,s.stock;  
  
COMMIT;

### Resultado esperado

Si dos transacciones SERIALIZABLE intentan retirar simultáneamente la
última unidad de almacenes distintos, una puede confirmar y la otra
falla con:  
ERROR: could not serialize access due to read/write dependencies among
transactions  
SQLSTATE: 40001

### Ejercicio práctico

¿Qué parte debe reintentarse cuando recibes el error 40001?

### Solución explicada

Debe reintentarse la transacción completa desde BEGIN, incluida la
lógica que decidió qué consultas ejecutar. No basta con repetir solo el
último UPDATE.

Buena práctica: usa backoff corto y aleatorio en los reintentos para
evitar que las mismas transacciones vuelvan a chocar inmediatamente.

### PostgreSQL 18

SERIALIZABLE y Serializable Snapshot Isolation existen desde versiones
anteriores. PostgreSQL 18 mantiene el mismo principio: las transacciones
confirmadas deben equivaler a alguna ejecución serial y los fallos 40001
requieren reintento.

## Lección 60 · Bloqueos consultivos transaccionales

[<u>↑ Volver al índice</u>](#índice-temático)

### Objetivo

Evitar que dos procesos modifiquen simultáneamente el inventario lógico del
mismo producto, usando una clave elegida por la aplicación.

Los bloqueos consultivos, o *advisory locks*, no están asociados
obligatoriamente a una tabla o fila. PostgreSQL gestiona el bloqueo, pero la
aplicación decide qué significa la clave y debe respetar el convenio.

### Datos mínimos reproducibles

Ejecuta este bloque una sola vez:

```sql
DROP TABLE IF EXISTS l60_inventario;

CREATE TABLE l60_inventario (
    producto_id integer PRIMARY KEY,
    nombre text NOT NULL,
    stock integer NOT NULL CHECK (stock >= 0)
);

INSERT INTO l60_inventario VALUES
    (42, 'SSD 1 TB', 10);

SELECT producto_id, nombre, stock
FROM l60_inventario;
```

Resultado esperado:

| producto_id | nombre | stock |
|---:|---|---:|
| 42 | SSD 1 TB | 10 |

### Prueba con dos sesiones

Abre dos terminales `psql` conectadas a la misma base de datos.

#### Sesión A: adquirir el bloqueo y actualizar

```sql
BEGIN;

SELECT pg_advisory_xact_lock(42::bigint);

UPDATE l60_inventario
SET stock = stock + 5
WHERE producto_id = 42
RETURNING producto_id, stock;
```

Resultado del `UPDATE`:

| producto_id | stock |
|---:|---:|
| 42 | 15 |

Deja la transacción abierta. La clave `42` representa el producto `42`.
`pg_advisory_xact_lock` espera hasta obtener el bloqueo y lo conserva hasta
que termine la transacción.

#### Sesión B: intentar sin esperar

Mientras la sesión A sigue abierta, ejecuta:

```sql
BEGIN;

SELECT pg_try_advisory_xact_lock(42::bigint) AS obtuvo_bloqueo;
```

Resultado esperado:

| obtuvo_bloqueo |
|---|
| false |

La variante `pg_try_...` devuelve inmediatamente `false`. La aplicación puede
omitir el trabajo, reprogramarlo o mostrar que otro proceso ya lo ejecuta.

```sql
ROLLBACK;

SELECT stock
FROM l60_inventario
WHERE producto_id = 42;
```

Resultado mientras A todavía no ha confirmado:

| stock |
|---:|
| 10 |

El bloqueo consultivo coordina procesos, pero no modifica la visibilidad MVCC:
la sesión B no ve todavía el valor no confirmado de A.

#### Confirmar A y continuar en B

En la sesión A:

```sql
COMMIT;
```

Ahora, en la sesión B:

```sql
BEGIN;

SELECT pg_try_advisory_xact_lock(42::bigint) AS obtuvo_bloqueo;

UPDATE l60_inventario
SET stock = stock - 2
WHERE producto_id = 42
RETURNING producto_id, stock;

COMMIT;
```

Resultados esperados:

| obtuvo_bloqueo |
|---|
| true |

| producto_id | stock |
|---:|---:|
| 42 | 13 |

Comprobación final:

```sql
SELECT producto_id, stock
FROM l60_inventario;
```

| producto_id | stock |
|---:|---:|
| 42 | 13 |

### Ejercicio práctico

Usa la variante de dos claves para representar el recurso `(60, 42)`, donde
`60` identifica el tipo «inventario» y `42` identifica el producto. Comprueba
el bloqueo en `pg_locks` y demuestra que `ROLLBACK` lo libera.

### Solución paso a paso

1. Inicia una transacción y adquiere el bloqueo sin esperar:

```sql
BEGIN;

SELECT pg_try_advisory_xact_lock(60, 42) AS obtuvo_bloqueo;
```

Resultado:

| obtuvo_bloqueo |
|---|
| true |

2. Observa el bloqueo de esta sesión:

```sql
SELECT locktype,
       mode,
       granted,
       classid,
       objid,
       objsubid
FROM pg_locks
WHERE pid = pg_backend_pid()
  AND locktype = 'advisory';
```

Resultado esperado:

| locktype | mode | granted | classid | objid | objsubid |
|---|---|---|---:|---:|---:|
| advisory | ExclusiveLock | true | 60 | 42 | 2 |

`objsubid = 2` indica que el bloqueo se creó con dos claves `integer`.

3. Finaliza la transacción y comprueba que desaparece automáticamente:

```sql
ROLLBACK;

SELECT count(*) AS bloqueos_propios
FROM pg_locks
WHERE pid = pg_backend_pid()
  AND locktype = 'advisory';
```

Resultado:

| bloqueos_propios |
|---:|
| 0 |

### Bloqueo de sesión frente a bloqueo transaccional

| Variante | Duración | Liberación |
|---|---|---|
| `pg_advisory_lock` | Sesión | `pg_advisory_unlock` o desconexión |
| `pg_advisory_xact_lock` | Transacción | `COMMIT` o `ROLLBACK` |
| `pg_try_advisory_xact_lock` | Transacción | Igual, pero no espera si está ocupado |

Para operaciones cortas de negocio, la variante transaccional suele ser más
segura porque no deja bloqueos vivos después de un error o `ROLLBACK`.

### Buenas prácticas

- Documenta cómo se construyen las claves y evita que dos recursos distintos
  utilicen accidentalmente el mismo número.
- Comprueba siempre el booleano devuelto por las funciones `pg_try_...` antes
  de modificar datos.
- Mantén la transacción corta; no esperes interacción del usuario mientras
  conservas el bloqueo.
- Todos los procesos deben respetar el mismo convenio: PostgreSQL no impide
  que otro proceso actualice la tabla sin solicitar el bloqueo consultivo.
- Usa restricciones `PRIMARY KEY`, `UNIQUE`, `CHECK` y `FOREIGN KEY` para
  integridad. Un bloqueo consultivo coordina trabajo, pero no sustituye esas
  restricciones.
- Los bloqueos consumen memoria compartida y pueden inspeccionarse en
  `pg_locks`; no generes cantidades ilimitadas.

### PostgreSQL 18: novedad frente a concepto existente

Los bloqueos consultivos de sesión y transacción no son una novedad de
PostgreSQL 18; ya aparecen en la documentación de PostgreSQL 9.1. PostgreSQL
18 mantiene claves de un `bigint` o dos `integer`, variantes compartidas y
exclusivas, y funciones `try` que devuelven `false` en lugar de esperar.

Documentación oficial: [bloqueos consultivos](https://www.postgresql.org/docs/18/explicit-locking.html#ADVISORY-LOCKS),
[funciones de bloqueo consultivo](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS)
y [vista pg_locks](https://www.postgresql.org/docs/18/view-pg-locks.html).

# Seguridad avanzada y APIs de base de datos

Patrones para exponer operaciones controladas sin conceder acceso
directo a las tablas.

## Lección 35 · API segura con SECURITY DEFINER

↑ Volver al índice

### Idea principal

SECURITY DEFINER permite que una función se ejecute con los permisos de
su propietario. Así, un rol de aplicación puede ejecutar una operación
de negocio concreta sin recibir UPDATE directo sobre toda la tabla.

### Ejemplo ejecutable

CREATE OR REPLACE FUNCTION l35_tienda.reservar_producto(  
p_producto_id integer,  
p_cantidad integer  
)  
RETURNS TABLE(producto_id integer, stock_anterior integer, stock_nuevo
integer)  
LANGUAGE plpgsql  
SECURITY DEFINER  
SET search_path = pg_catalog, pg_temp  
AS \$\$  
DECLARE v_old integer; v_new integer;  
BEGIN  
IF p_cantidad \<= 0 THEN  
RAISE EXCEPTION 'Cantidad inválida';  
END IF;  
  
UPDATE l35_tienda.productos  
SET stock=stock-p_cantidad  
WHERE productos.producto_id=p_producto_id  
AND stock\>=p_cantidad  
RETURNING WITH (OLD AS antes, NEW AS despues)  
antes.stock, despues.stock INTO v_old, v_new;  
  
IF NOT FOUND THEN RAISE EXCEPTION 'Sin stock'; END IF;  
RETURN QUERY SELECT p_producto_id,v_old,v_new;  
END; \$\$;  
  
REVOKE ALL ON FUNCTION l35_tienda.reservar_producto(integer,integer)
FROM PUBLIC;  
GRANT EXECUTE ON FUNCTION l35_tienda.reservar_producto(integer,integer)
TO l35_api;

### Resultado esperado

El rol l35_api puede ejecutar reservar_producto(), pero un UPDATE
directo sobre l35_tienda.productos devuelve permission denied.

### Ejercicio práctico

Reserva cuatro teclados usando solo el rol de API y comprueba el stock
final.

### Solución explicada

SET ROLE l35_api;  
SELECT \* FROM l35_tienda.reservar_producto(2,4);  
RESET ROLE;  
SELECT producto_id,nombre,stock FROM l35_tienda.productos ORDER BY
producto_id;

Buena práctica: fija un search_path seguro y usa nombres de objetos
totalmente cualificados dentro de funciones SECURITY DEFINER.

### PostgreSQL 18

SECURITY DEFINER no es nuevo. PostgreSQL 18 aporta RETURNING WITH (OLD
AS ..., NEW AS ...), útil para devolver el antes y después sin consultas
adicionales.

# Observabilidad y rendimiento avanzado

Herramientas para medir memoria, buffers y consultas costosas antes de
optimizar.

## Lección 36 · Memoria de planificación y ejecución con EXPLAIN

↑ Volver al índice

### Idea principal

EXPLAIN (MEMORY) muestra memoria del planificador. EXPLAIN ANALYZE
muestra la ejecución real; Sort, WindowAgg, Materialize y CTE pueden
indicar uso de memoria o disco. work_mem se aplica por operación, no
como límite total de una consulta.

### Ejemplo ejecutable

EXPLAIN (  
ANALYZE,  
MEMORY,  
BUFFERS,  
TIMING OFF,  
COSTS OFF  
)  
WITH ventas AS MATERIALIZED (  
SELECT p.producto_id,p.nombre,  
SUM(l.cantidad\*l.precio_unitario)::numeric(12,2) AS ventas  
FROM l36_productos p  
JOIN l36_lineas_pedido l ON l.producto_id=p.producto_id  
GROUP BY p.producto_id,p.nombre  
)  
SELECT nombre,ventas,  
SUM(ventas) OVER (  
ORDER BY ventas DESC  
ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING  
) AS ventas_desde_aqui  
FROM ventas  
ORDER BY ventas DESC;

### Resultado esperado

Busca: Planning Memory, Buffers, Sort Method y, cuando corresponda,
Storage: Memory/Disk. Las cifras exactas dependen del servidor y de los
datos.

### Ejercicio práctico

¿Por qué SHOW work_mem = 4MB no significa que una consulta completa
pueda consumir como máximo 4MB?

### Solución explicada

Porque work_mem es un límite base por operación de sort/hash. Una
consulta puede tener varias operaciones y varias conexiones pueden
ejecutarlas a la vez. Para probar cambios de forma segura usa SET LOCAL
work_mem dentro de una transacción.

Buena práctica: no subas work_mem globalmente sin estimar concurrencia y
comprobar qué nodo concreto derrama a disco.

### PostgreSQL 18

EXPLAIN (MEMORY) apareció antes de PostgreSQL 18. PostgreSQL 18 mejora
la observabilidad de nodos como WindowAgg/materialización/CTE y hace que
BUFFERS se incluya automáticamente con EXPLAIN ANALYZE.

## Lección 37 · Encontrar consultas costosas con pg_stat_statements

↑ Volver al índice

### Idea principal

pg_stat_statements agrega estadísticas de consultas normalizadas: número
de llamadas, tiempo acumulado, tiempo medio, filas, buffers, temporales
y WAL. Sirve para elegir qué consultas merecen un EXPLAIN ANALYZE
detallado.

### Ejemplo ejecutable

SHOW shared_preload_libraries;  
SHOW compute_query_id;  
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;  
  
SELECT  
calls,  
rows,  
ROUND(total_exec_time::numeric,2) AS total_ms,  
ROUND(mean_exec_time::numeric,2) AS media_ms,  
shared_blks_read,  
temp_blks_written,  
LEFT(query,120) AS consulta  
FROM pg_stat_statements  
WHERE dbid=(SELECT oid FROM pg_database WHERE
datname=current_database())  
ORDER BY total_exec_time DESC  
LIMIT 10;

### Resultado esperado

Las consultas que solo cambian literales pueden agruparse bajo una forma
normalizada, por ejemplo:  
SELECT nombre, precio FROM productos WHERE precio \> \$1  
La salida exacta de tiempos, queryid y buffers depende de la carga real.

### Ejercicio práctico

Ejecuta tres COUNT(\*) con distintos límites de stock y comprueba que se
agrupan en una entrada con calls = 3.

### Solución explicada

SELECT COUNT(\*) FROM l37_productos WHERE stock \> 0;  
SELECT COUNT(\*) FROM l37_productos WHERE stock \> 5;  
SELECT COUNT(\*) FROM l37_productos WHERE stock \> 9;  
  
SELECT calls,rows,query  
FROM pg_stat_statements  
WHERE query LIKE 'SELECT COUNT(\*)%l37_productos%stock \>%'  
ORDER BY calls DESC;

Buena práctica: prioriza por impacto total, no solo por tiempo medio;
una consulta rápida ejecutada millones de veces puede ser el verdadero
cuello de botella.

### PostgreSQL 18

pg_stat_statements ya existía. PostgreSQL 18 añade métricas como
parallel_workers_to_launch, parallel_workers_launched y
wal_buffers_full, y mejora el seguimiento de varias clases de
sentencias.

## Lección 38 · Medir ANALYZE y detectar estadísticas desactualizadas

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

El planificador decide entre escaneos, índices y métodos de JOIN usando
estadísticas sobre el número y la distribución de filas. `ANALYZE` las
actualiza; el autovacuum también puede ejecutar `AUTOANALYZE`. La vista
`pg_stat_user_tables` permite comprobar cuándo ocurrió, cuántas veces y,
desde PostgreSQL 18, cuánto tiempo acumulado consumió.

### Datos mínimos y ejemplo ejecutable

```sql
DROP TABLE IF EXISTS l38_productos;

CREATE TABLE l38_productos (
    producto_id integer PRIMARY KEY,
    nombre      text NOT NULL,
    precio      numeric(10,2) NOT NULL,
    stock       integer NOT NULL
);

INSERT INTO l38_productos VALUES
    (1, 'Portátil', 899.00, 4),
    (2, 'Monitor',  249.00, 8),
    (3, 'Teclado',   79.00, 15),
    (4, 'Ratón',      39.00, 20);

ANALYZE l38_productos;
SELECT pg_stat_clear_snapshot();

SELECT relname,
       n_live_tup,
       analyze_count >= 1 AS analizada,
       total_analyze_time >= 0 AS tiempo_registrado
FROM pg_stat_user_tables
WHERE relname = 'l38_productos';
```

### Resultado esperado

| relname | n_live_tup | analizada | tiempo_registrado |
|---|---:|---|---|
| l38_productos | 4 | true | true |

El tiempo exacto no es fijo: depende del servidor. `pg_stat_clear_snapshot()`
evita reutilizar dentro de la transacción una instantánea anterior de las
estadísticas acumuladas.

### Ejercicio práctico

Inserta dos productos sin ejecutar `ANALYZE`. Comprueba primero la estimación
guardada en `pg_class`, actualiza las estadísticas y vuelve a comprobarla.

```sql
INSERT INTO l38_productos VALUES
    (5, 'Webcam',   99.00, 6),
    (6, 'Auriculares', 129.00, 10);

SELECT reltuples::bigint AS filas_estimadas
FROM pg_class
WHERE oid = 'l38_productos'::regclass;
```

Antes de analizar, el resultado esperado es `4`: las dos filas existen, pero
la estimación del catálogo todavía procede del análisis anterior.

### Solución explicada paso a paso

1. Actualiza las estadísticas de la tabla.

```sql
ANALYZE l38_productos;
```

2. Comprueba la nueva estimación.

```sql
SELECT reltuples::bigint AS filas_estimadas
FROM pg_class
WHERE oid = 'l38_productos'::regclass;
```

Resultado esperado: `6`.

3. Comprueba que hubo al menos dos análisis manuales y que el tiempo acumulado
es un valor no negativo.

```sql
SELECT n_live_tup,
       analyze_count >= 2 AS dos_analisis,
       ROUND(total_analyze_time::numeric, 3) AS total_analyze_ms
FROM pg_stat_user_tables
WHERE relname = 'l38_productos';
```

Resultado comprobable: `n_live_tup = 6` y `dos_analisis = true`. El valor de
`total_analyze_ms` varía, pero nunca debe ser negativo.

Para inspeccionar el trabajo realizado puedes ejecutar también:

```sql
ANALYZE (VERBOSE) l38_productos;
```

### Buena práctica

No ejecutes `ANALYZE` continuamente por calendario sin observar la carga.
Revisa `last_analyze`, `last_autoanalyze`, sus contadores y los cambios reales
de datos. Si el autovacuum mantiene estadísticas recientes, un análisis manual
puede ser innecesario.

### PostgreSQL 18: novedad frente a concepto existente

- `ANALYZE`, `pg_class.reltuples`, `last_analyze` y los contadores ya existían.
- PostgreSQL 18 añade `total_vacuum_time`, `total_autovacuum_time`,
  `total_analyze_time` y `total_autoanalyze_time` a `pg_stat_all_tables` y sus
  variantes.
- PostgreSQL 18 amplía `ANALYZE (VERBOSE)` con estadísticas de WAL, CPU y
  lectura media. El tiempo de retraso por coste requiere
  `track_cost_delay_timing`.

Documentación oficial: [ANALYZE](https://www.postgresql.org/docs/18/sql-analyze.html),
[estadísticas acumuladas](https://www.postgresql.org/docs/18/monitoring-stats.html)
y [notas de PostgreSQL 18](https://www.postgresql.org/docs/18/release-18.html).

## Lección 39 · E/S por sesión con pg_stat_get_backend_io()

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

`pg_stat_io` muestra actividad de entrada/salida agregada por tipo de proceso.
PostgreSQL 18 añade `pg_stat_get_backend_io(pid)`, que permite observar cuánto
lee, escribe, amplía o encuentra en caché una sesión concreta. Es útil para
distinguir una consulta lenta por CPU de otra que mueve muchos datos.

### Datos mínimos y ejemplo ejecutable

```sql
DROP TABLE IF EXISTS l39_productos;

CREATE TABLE l39_productos (
    producto_id integer PRIMARY KEY,
    nombre      text NOT NULL,
    precio      numeric(10,2) NOT NULL,
    stock       integer NOT NULL
);

INSERT INTO l39_productos
SELECT n,
       'Producto ' || n,
       (20 + n % 500)::numeric(10,2),
       n % 50
FROM generate_series(1, 5000) AS g(n);

ANALYZE l39_productos;
SELECT pg_backend_pid() AS mi_pid;

SELECT backend_type,
       object,
       context,
       reads,
       read_bytes,
       writes,
       write_bytes,
       hits
FROM pg_stat_get_backend_io(pg_backend_pid())
WHERE object = 'relation'
  AND context = 'normal';
```

### Resultado esperado

Debe aparecer una fila semejante a esta; los números dependen de la sesión:

| backend_type | object | context | reads | read_bytes | writes | write_bytes | hits |
|---|---|---|---:|---:|---:|---:|---:|
| client backend | relation | normal | valor ≥ 0 | valor ≥ 0 | valor ≥ 0 | valor ≥ 0 | valor ≥ 0 |

Comprueba de forma determinista que la función devuelve contadores válidos:

```sql
SELECT COUNT(*) > 0 AS hay_estadisticas,
       bool_and(COALESCE(reads, 0) >= 0
            AND COALESCE(read_bytes, 0) >= 0
            AND COALESCE(writes, 0) >= 0
            AND COALESCE(write_bytes, 0) >= 0) AS contadores_validos
FROM pg_stat_get_backend_io(pg_backend_pid());
```

Resultado esperado:

| hay_estadisticas | contadores_validos |
|---|---|
| true | true |

### Ejercicio práctico

Guarda una fotografía de los contadores, recorre toda la tabla y comprueba si
aumentaron las lecturas o los aciertos de caché de la sesión.

### Solución explicada paso a paso

1. Guarda los valores actuales en una tabla temporal.

```sql
DROP TABLE IF EXISTS l39_io_antes;

CREATE TEMP TABLE l39_io_antes AS
SELECT object, context, reads, read_bytes, hits
FROM pg_stat_get_backend_io(pg_backend_pid());
```

2. Ejecuta una consulta que recorra los productos.

```sql
SELECT SUM(stock) AS stock_total
FROM l39_productos;
```

Resultado esperado: `122500`.

3. Compara la fotografía con los contadores nuevos.

```sql
WITH ahora AS (
    SELECT object, context, reads, read_bytes, hits
    FROM pg_stat_get_backend_io(pg_backend_pid())
)
SELECT COALESCE(SUM(GREATEST(a.reads - b.reads, 0)), 0) AS lecturas_nuevas,
       COALESCE(SUM(GREATEST(a.read_bytes - b.read_bytes, 0)), 0) AS bytes_nuevos,
       COALESCE(SUM(GREATEST(a.hits - b.hits, 0)), 0) AS hits_nuevos,
       COALESCE(SUM(GREATEST(a.reads - b.reads, 0)
                          + GREATEST(a.hits - b.hits, 0)), 0) > 0
           AS hubo_actividad
FROM ahora a
JOIN l39_io_antes b USING (object, context)
WHERE a.object = 'relation'
  AND a.context = 'normal';
```

Resultado comprobable: `hubo_actividad = true`. Si los bloques ya estaban en
memoria, pueden aumentar los `hits` y quedar `lecturas_nuevas = 0`; eso no es
un error, sino una lectura satisfecha por la caché compartida.

### Buena práctica

No interpretes `reads = 0` como «la consulta no leyó nada». Revisa también
`hits`. Para medir tiempos de espera de E/S activa `track_io_timing` solo tras
evaluar su pequeño coste de medición. No reinicies estadísticas globales en un
servidor de producción solo para hacer una prueba.

### PostgreSQL 18: novedad frente a concepto existente

- `pg_stat_io` y `pg_backend_pid()` ya existían.
- PostgreSQL 18 incorpora `pg_stat_get_backend_io(integer)` y
  `pg_stat_reset_backend_stats(integer)` para consultar o reiniciar estadísticas
  de un proceso concreto; el reinicio requiere privilegios elevados por defecto.
- PostgreSQL 18 añade a las estadísticas de E/S los contadores en bytes
  `read_bytes`, `write_bytes` y `extend_bytes`.

Documentación oficial: [sistema de estadísticas acumuladas](https://www.postgresql.org/docs/18/monitoring-stats.html),
[configuración de estadísticas](https://www.postgresql.org/docs/18/runtime-config-statistics.html)
y [notas de PostgreSQL 18](https://www.postgresql.org/docs/18/release-18.html).

## Lección 40 · WAL generado por sesión con pg_stat_get_backend_wal()

[<u>↑ Volver al índice</u>](#índice-temático)

### Idea principal

WAL (*Write-Ahead Log*) registra los cambios antes de que las páginas de datos
se escriban definitivamente. Hace posibles la recuperación tras fallos, la
replicación y las copias físicas. `pg_stat_wal` ofrece datos de todo el clúster;
PostgreSQL 18 añade `pg_stat_get_backend_wal(pid)` para saber cuánto WAL genera
una sesión concreta.

### Datos mínimos y ejemplo ejecutable

```sql
DROP TABLE IF EXISTS l40_lineas_pedido;
DROP TABLE IF EXISTS l40_pedidos;

CREATE TABLE l40_pedidos (
    pedido_id  integer PRIMARY KEY,
    cliente    text NOT NULL,
    creado_en  timestamptz NOT NULL DEFAULT current_timestamp
);

CREATE TABLE l40_lineas_pedido (
    pedido_id       integer NOT NULL REFERENCES l40_pedidos,
    producto        text NOT NULL,
    cantidad        integer NOT NULL CHECK (cantidad > 0),
    precio_unitario numeric(10,2) NOT NULL CHECK (precio_unitario >= 0)
);

SELECT wal_records,
       wal_fpi,
       wal_bytes,
       wal_buffers_full,
       stats_reset
FROM pg_stat_get_backend_wal(pg_backend_pid());
```

### Resultado esperado

La función devuelve una fila. Los valores exactos dependen de todo lo ejecutado
previamente por la conexión:

| wal_records | wal_fpi | wal_bytes | wal_buffers_full | stats_reset |
|---:|---:|---:|---:|---|
| valor ≥ 0 | valor ≥ 0 | valor ≥ 0 | valor ≥ 0 | fecha/hora o NULL |

Comprobación automática:

```sql
SELECT wal_records >= 0 AS registros_validos,
       wal_fpi >= 0 AS fpi_validas,
       wal_bytes >= 0 AS bytes_validos,
       wal_buffers_full >= 0 AS buffers_validos
FROM pg_stat_get_backend_wal(pg_backend_pid());
```

Resultado esperado: las cuatro columnas muestran `true`.

### Ejercicio práctico

Mide si una transacción que crea un pedido y sus líneas aumenta el WAL de tu
sesión.

### Solución explicada paso a paso

1. Guarda los contadores actuales en una tabla temporal.

```sql
DROP TABLE IF EXISTS l40_wal_antes;

CREATE TEMP TABLE l40_wal_antes AS
SELECT wal_records, wal_fpi, wal_bytes, wal_buffers_full
FROM pg_stat_get_backend_wal(pg_backend_pid());
```

2. Crea el pedido y sus líneas dentro de una sola transacción.

```sql
BEGIN;

INSERT INTO l40_pedidos (pedido_id, cliente)
VALUES (401, 'Ana');

INSERT INTO l40_lineas_pedido
    (pedido_id, producto, cantidad, precio_unitario)
VALUES
    (401, 'Teclado', 2, 79.00),
    (401, 'Ratón',   1, 39.00);

COMMIT;
```

3. Comprueba los datos de negocio.

```sql
SELECT p.pedido_id,
       p.cliente,
       SUM(l.cantidad * l.precio_unitario) AS total
FROM l40_pedidos p
JOIN l40_lineas_pedido l USING (pedido_id)
GROUP BY p.pedido_id, p.cliente;
```

Resultado esperado:

| pedido_id | cliente | total |
|---:|---|---:|
| 401 | Ana | 197.00 |

4. Compara el WAL anterior y posterior.

```sql
WITH despues AS (
    SELECT wal_records, wal_fpi, wal_bytes, wal_buffers_full
    FROM pg_stat_get_backend_wal(pg_backend_pid())
)
SELECT d.wal_records - a.wal_records AS registros_nuevos,
       d.wal_bytes - a.wal_bytes AS bytes_nuevos,
       d.wal_fpi - a.wal_fpi AS fpi_nuevas,
       d.wal_records > a.wal_records AS genero_wal
FROM despues d
CROSS JOIN l40_wal_antes a;
```

Resultado comprobable: `genero_wal = true`, con `registros_nuevos > 0` y
`bytes_nuevos > 0`. `fpi_nuevas` puede ser cero: una imagen completa de página
solo se genera cuando las reglas de protección de página lo requieren.

### Buena práctica

Una operación que genera mucho WAL también puede aumentar el uso de disco, el
tráfico hacia réplicas y el volumen de archivado. Compara sesiones antes de
optimizar y no reinicies sus estadísticas en producción sin un motivo claro.
El WAL confirma cambios físicos registrados, pero no sustituye a medir tiempo,
bloqueos y E/S.

### PostgreSQL 18: novedad frente a concepto existente

- WAL, `pg_stat_wal` y sus contadores ya existían.
- PostgreSQL 18 incorpora `pg_stat_get_backend_wal(integer)`, que devuelve los
  contadores WAL de un proceso concreto.
- Las estadísticas de una sesión pueden reiniciarse con
  `pg_stat_reset_backend_stats(integer)`; por defecto esta operación está
  restringida a usuarios con privilegios elevados.
- PostgreSQL 18 mueve el seguimiento de tiempos de E/S de WAL a las filas
  `object = 'wal'` de `pg_stat_io`, controladas por `track_wal_io_timing`.

Documentación oficial: [estadísticas acumuladas](https://www.postgresql.org/docs/18/monitoring-stats.html),
[configuración de estadísticas](https://www.postgresql.org/docs/18/runtime-config-statistics.html)
y [notas de PostgreSQL 18](https://www.postgresql.org/docs/18/release-18.html).

# Mantenimiento de esta guía

Archivo maestro: postgresql-18-lecciones.pdf. La guía debe actualizarse
añadiendo nuevas lecciones en su bloque temático, conservando ejemplos
SQL ejecutables, resultados esperados y ejercicios con solución. La
numeración conserva el historial original; si falta una lección en el
chat, no se inventa.
