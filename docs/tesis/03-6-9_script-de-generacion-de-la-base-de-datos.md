<!-- Generado por tools/docx_a_conocimiento.py desde el .docx. No editar a mano: editar el Word y regenerar. -->

### 3.6.9 Script de generación de la base de datos

El script de generación se organiza en diez archivos que se ejecutan en orden numérico, porque cada uno depende de las tablas creadas por los anteriores. Se probó en PostgreSQL 16 sobre una base vacía. Las 24 tablas se crearon sin errores y se verificó que la base rechaza la modificación de un valor crudo, una revisión sin justificación, una corrección sin valor nuevo, una medición duplicada, una segunda versión activa del modelo y una declaratoria por pronóstico sin pronóstico asociado. La ejecución completa se hace con el comando psql -f sobre cada archivo o con el archivo de orquestación del repositorio.

A los diez archivos se suman dos más. El script 11 crea un rol de PostgreSQL por servicio, agrega el rol de aplicación SIMULADOR y da al rol COORDINADOR el permiso consultar\_red que requiere el CU-04. El script 12 crea la tabla informe\_archivo y se aplica en el Sprint 5. Una única herramienta del repositorio aplica los scripts pendientes en orden en todos los entornos, que son el local, la integración continua y la nube, registra cada script con su resumen SHA-256 y se detiene si uno ya aplicado cambió.

Cada servicio se conecta con un rol propio de PostgreSQL que solo puede escribir sus tablas, de modo que cada tabla tiene un único servicio que la escribe. Ningún rol puede modificar ni borrar registro\_auditoria, y así se verifica el RNF-18.

> Script completo en [`db/01_tipos.sql`](../../db/01_tipos.sql).

> Script completo en [`db/02_seguridad.sql`](../../db/02_seguridad.sql).

> Script completo en [`db/03_red.sql`](../../db/03_red.sql).

> Script completo en [`db/04_simulacion.sql`](../../db/04_simulacion.sql).

> Script completo en [`db/05_datos.sql`](../../db/05_datos.sql).

> Script completo en [`db/06_pronostico.sql`](../../db/06_pronostico.sql).

> Script completo en [`db/07_normativo.sql`](../../db/07_normativo.sql).

> Script completo en [`db/08_difusion.sql`](../../db/08_difusion.sql).

> Script completo en [`db/09_vistas_indices.sql`](../../db/09_vistas_indices.sql).

> Script completo en [`db/10_datos_iniciales.sql`](../../db/10_datos_iniciales.sql).
