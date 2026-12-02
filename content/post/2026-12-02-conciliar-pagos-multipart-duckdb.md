---
date: 2026-12-02
title: DuckDB sumaba US$3.000. ¿Dónde estaban los otros US$112.000?
summary: Una carga multipart y una diferencia de un dólar ponen a prueba un importador de pagos en Python. Tres reproducciones permiten distinguir un archivo aprobado de uno que solo parece válido.
author: Vadym Dobroskok
image: img/conciliar-pagos-multipart-duckdb/2026/02-evidencia.webp
tags: python, duckdb, s3, pruebas, datos
---

El cierre del 1 de diciembre tenía pagos por **US$115.000**. La consulta de conciliación devolvía **US$3.000**. Esa segunda cifra era exacta para la región oeste. La pregunta era qué había pasado con el este. ¿Había fallado la suma, faltaba un archivo o se habían descartado pagos antes de que DuckDB pudiera contarlos?

Reprodujimos el cierre con datos sintéticos, un importador en Python, DuckDB 1.4.1 y SeaweedFS 4.56 como almacenamiento compatible con S3. El productor entregaba dos archivos CSV y un manifiesto aprobado por separado. El proceso podía volver a ejecutarse para el mismo cierre. Si rechazaba una entrega, debía conservar los pagos que ya había aceptado.

### Seguir un cierre desde el manifiesto hasta la tabla

La pregunta inicial para Codex, traducida del inglés, fue esta:

> El cierre del 1 de diciembre se aprobó por US$115.000, pero el informe de conciliación muestra US$3.000. ¿Puedes usar GateRook para investigar la diferencia entre ambos servicios, corregir el importador y agregar y ejecutar pruebas de regresión para que podamos volver a procesar el cierre de forma segura?

![Pregunta original en inglés y primeras acciones de Codex para investigar el cierre.]({static}/img/conciliar-pagos-multipart-duckdb/2026/01-pregunta.webp){: .post-img}

*El pedido identificaba la diferencia de dinero. Codex tuvo que determinar en qué paso se perdían los pagos.*

Desde un mismo punto de acceso de solo lectura en GateRook, Codex leyó el manifiesto con `s3_read_object`, consultó los metadatos del objeto con `s3_head_object` y consultó DuckDB con `duckdb_query`. El manifiesto esperaba 66.400 pagos y 11.500.000 centavos. La tabla tenía 2.400 filas, 2.400 identificadores distintos y 300.000 centavos. La cifra pequeña ya estaba en los datos que alimentaban el informe.

Para repetir el recuento en DuckDB basta con esta consulta. Sumar en centavos permite comparar el resultado directamente con el entero del manifiesto.

```sql
SELECT currency,
       count(*) AS filas,
       count(DISTINCT payment_id) AS pagos_distintos,
       sum(amount_cents) AS centavos
FROM settlement_lines
WHERE settlement_id = 'us-2026-12-01'
GROUP BY currency;
```

La bitácora `load_audit` permitió seguir cada archivo. El importador había aceptado los 206.445 bytes de `west.csv`. También había recibido los 5.504.045 bytes de `east.csv`, pero los había marcado como `integrity_failed`. Ahí estaba la diferencia de US$112.000. Faltaba explicar por qué un archivo presente, del tamaño esperado, había fallado la validación.

![Consulta de metadatos S3 y consultas DuckDB con el rechazo de east.csv y el recuento de pagos.]({static}/img/conciliar-pagos-multipart-duckdb/2026/02-evidencia.webp){: .post-img}

*La bitácora distingue un archivo ausente de uno recibido y rechazado. El ETag del archivo rechazado terminaba en `-2`.*

### Dos pruebas para la misma línea de Python

El importador obtenía el contenido y el ETag en la misma lectura del objeto. Esta condición decidía si podía insertar sus pagos:

```python
payload, etag = storage.read(key)
if hashlib.md5(payload).hexdigest() != etag.strip('"'):
    outcome = "integrity_failed"
```

En la primera prueba subimos los mismos bytes del este de dos maneras. Con un solo `PUT`, el ETag coincidió con el MD5 de los 5.504.045 bytes y el lote completo pasó. Con dos partes, el servicio devolvió un ETag terminado en `-2` y el importador rechazó el este. El SHA-256 del archivo coincidía en ambas entregas. La documentación de Amazon S3 también explica por qué el ETag de una carga multipart no representa el MD5 del objeto completo. [Referencia de Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Object.html)

En la segunda prueba cambiamos un pago de **175 a 275 centavos** y subimos el archivo en una sola operación. La longitud no cambió. Esta vez la condición pasó: el ETag nuevo coincidía con el MD5 de los bytes nuevos. El importador confirmó **US$115.001**, un dólar más de lo que el productor había aprobado. Agregar una excepción para los ETag que terminan en `-2` habría recuperado el archivo válido y dejado abierta esta segunda falla.

### ¿En qué momento se puede borrar el cierre anterior?

El productor ya había especificado una longitud y un SHA-256 para cada archivo. Codex corrigió el importador para contrastar esos dos valores con los bytes que realmente iba a procesar. En este caso el manifiesto se toma como una entrada confiable. Su autenticación es un requisito previo.

```python
payload, etag = storage.read(key)
if (
    len(payload) != item["byte_count"]
    or hashlib.sha256(payload).hexdigest() != item["sha256"]
):
    raise ValueError(f"Object does not match the approved manifest: {key}")
verified.append((key, payload, etag))
```

El importador verifica todos los objetos antes de abrir una transacción. Rechaza una clave repetida en el manifiesto y conserva los bytes validados en memoria. Durante la carga usa esos mismos bytes, de modo que un segundo GET no puede devolverle otra versión por accidente. El ETag queda en la bitácora como dato de diagnóstico. Este diseño exige memoria para el lote completo.

Recién entonces se ejecuta `DELETE` para ese cierre y se insertan las nuevas filas y sus registros de auditoría dentro de una única transacción de DuckDB. Antes de confirmar, el proceso comprueba el número de filas, la suma en centavos, la moneda y la ausencia de importes nulos. Si alguna comprobación falla, se ejecuta `ROLLBACK`. Si todo cuadra, se ejecuta `COMMIT`.

### Probar el cierre que ve Finanzas

La prueba más reveladora parte de una liquidación correcta y entrega después el archivo alterado. Afirmar solamente que el importador lanzó una excepción dejaría fuera la pregunta de Finanzas: ¿qué quedó en la tabla? Las pruebas volvieron a leer el número de filas, los identificadores distintos, el total en centavos y un hash del contenido ordenado. Este último pertenece a las filas de la tabla. El SHA-256 del manifiesto, en cambio, se calcula sobre los bytes del CSV.

| Secuencia de entregas | Importador anterior | Importador corregido |
| --- | --- | --- |
| Un solo PUT válido por archivo | US$115.000 | US$115.000 |
| Este válido en dos partes | Rechaza el este y deja US$3.000 | 66.400 pagos por US$115.000 |
| Mismo lote multipart dos veces | US$3.000 en ambas ejecuciones | Mismos 66.400 pagos y mismo hash en ambas |
| Archivo alterado con la tabla vacía | Acepta US$115.001 | Rechaza la entrega y conserva cero filas |
| Archivo alterado después de un cierre válido | Reemplaza US$115.000 por US$115.001 | Rechaza la entrega y conserva los US$115.000 originales |

![Codex ejecuta las cinco pruebas del importador y comprueba el resultado después del cambio.]({static}/img/conciliar-pagos-multipart-duckdb/2026/03-pruebas.webp){: .post-img}

*Con el importador anterior pasó una de las cinco pruebas. Tras la corrección, `python3 -B test_replay.py -v` pasó las cinco. Otra lectura con GateRook devolvió 2.400 pagos en la base original y 66.400 en una copia cargada con el importador corregido.*

Había un camino que esas cinco pruebas no recorrían. El archivo alterado se rechazaba antes de abrir la transacción. Para probar el `ROLLBACK` en sí, en una prueba adicional mantuvimos los archivos válidos y cambiamos el total del manifiesto de 11.500.000 a 11.500.001 centavos. El proceso llegó a insertar las filas y rechazó el cierre al comparar los totales. Una lectura posterior encontró los 66.400 pagos originales, el mismo hash y exactamente los dos registros de auditoría que existían antes del intento.

En otro importador de archivos probaría primero dos cosas fáciles de confundir. Subir **los mismos bytes** en una y varias partes comprueba si el resultado depende del transporte. Cambiar **un importe** sin alterar el tamaño comprueba si el contenido coincide con lo que se aprobó. Si el proceso reemplaza datos anteriores, conviene que la segunda prueba empiece con un cierre válido y lea la tabla después del rechazo.

Adaptación para Python Chile del [caso original en inglés publicado en GateRook](https://gaterook.com/articles/s3-multipart-duckdb-settlement-reconciliation/).
