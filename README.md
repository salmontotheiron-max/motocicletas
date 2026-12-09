# Observatorio del mercado de automoción en España

## Estado de la integración MATRABA

La integración MATRABA está incorporada en `main` y utiliza snapshots mensuales de microdatos DGT. El workflow `.github/workflows/actualizar-matraba.yml` descarga, valida, archiva y procesa las capturas; publica los agregados cuando se ejecuta en modo `actualizar` o mediante el calendario programado. El dashboard `index.html` está integrado en `main` y consume los agregados publicados en `public/data`; su alcance y filtros se describen en la sección «Dashboard conectado a MATRABA».

### Ámbito del observatorio

El informe de motocicletas y ciclomotores mantiene separados los códigos `COD_TIPO`:

- `50`: Motocicleta de 2 ruedas sin sidecar.
- `51`: Motocicleta con sidecar.
- `52`: Motocarro.
- `53`: Automóvil de 3 ruedas.
- `54`: Cuadriciclo pesado.
- `90`: Ciclomotor de 2 ruedas.
- `91`: Ciclomotor de 3 ruedas.
- `92`: Cuadriciclo ligero.

Los códigos ajenos a este catálogo se excluyen de los dos informes. No se infieren categorías para códigos desconocidos.

### Modelo de captura mensual

El descargador `descargar_matraba_mensual.py` consulta el mes actual y el anterior, salvo que se indiquen meses concretos mediante `--month YYYY-MM` (opción repetible).

La URL mensual utiliza el mes sin cero inicial en la ruta y seis cifras en el nombre del ZIP. Se validan:

- Integridad del ZIP mediante CRC.
- Existencia de exactamente un TXT.
- Cabecera mensual de 79 bytes.
- Longitud de 714 bytes por registro.
- Validez de la fecha `FEC_PROCESO` de cada registro.

No se exige que `FEC_PROCESO` coincida con el mes del fichero. No se exige un volumen mínimo y no se eliminan registros duplicados automáticamente. Un HTTP 404 se registra como `no_disponible_en_barrido`; los errores de red, HTTP y estructura se mantienen diferenciados.

Cada ZIP se conserva con su SHA-256 en un nombre de archivo que identifica el periodo y la versión. El inventario `public/data/capturas_mensuales.json` mantiene el histórico de ejecuciones, fechas de captura, estados, tamaños, hashes y recuentos.

### Archivo de fuentes

Los ZIP originales se archivan como activos de **GitHub Releases** del repositorio. El repositorio es público, por lo que esos activos también son públicos. No se incorporan los ZIP al historial normal de Git.

Cada ejecución crea un Release de barrido. Un ZIP con el mismo nombre/hash que ya esté archivado no se vuelve a subir. Los ZIP históricos de Releases se recuperan antes de procesar, para que los agregados puedan reconstruirse con las fuentes conservadas.

### Procesamiento mensual

El procesador `procesar_matraba_mensual.py` selecciona una única versión por mes: la última captura válida registrada en el inventario. Las versiones anteriores se conservan como evidencia y no se suman entre sí.

Para matriculaciones nuevas y usadas (`CLAVE_TRAMITE=1`) se usa `FEC_MATRICULA`; `IND_NUEVO_USADO` distingue la condición del vehículo al matricularse. Las transferencias (`CLAVE_TRAMITE=2`) se fechan por `FEC_TRAMITE`. En el agregado territorial, las matriculaciones nuevas se agrupan por provincia de matriculación (`COD_PROVINCIA_MAT`), las matriculaciones usadas por domicilio registral (`COD_PROVINCIA_VEH`) y las transferencias se mantienen como operación separada. Son universos y dimensiones distintos y no deben sumarse como una única distribución territorial. Si la fecha de referencia de un registro es posterior a `FEC_PROCESO`, se excluye el registro y se anota en la auditoría; no se sustituye por `FEC_PROCESO`. Los registros sin fecha de referencia válida tampoco se incorporan al recuento correspondiente. `FEC_PROCESO` se utiliza como control de coherencia y no para asignar el periodo.

Salidas:

- `public/data/matriculaciones_nuevos_usados_por_tipo.csv`: matriculaciones por periodo, código de tipo y nuevo/usado.
- `public/data/matriculaciones_motocicletas_por_provincia.csv`: motocicletas (códigos 50 y 51) por periodo y provincia. En nuevos se utiliza `COD_PROVINCIA_MAT`; en usados, `COD_PROVINCIA_VEH`. Los códigos no catalogados se conservan y se etiquetan, no se descartan.
- `matriculaciones_motocicletas_cruce_provincias_nuevas.csv`: cruce exploratorio por periodo entre provincia de matriculación (`COD_PROVINCIA_MAT`) y provincia del domicilio registrado del vehículo (`COD_PROVINCIA_VEH`) para motocicletas nuevas. No identifica necesariamente la residencia efectiva del comprador.
- `public/data/tipo_operacion.csv`: operaciones por periodo y clave de trámite.
- `public/data/manifest.json`: fuente seleccionada por periodo, SHA-256, tamaño, registros y rango de fechas de proceso.
- `public/data/periodos.json`: periodos con fuente mensual procesada.
- `public/data/resumen.json`: totales, exclusiones y criterios de procesamiento.
- `public/data/capturas_mensuales.json`: inventario acumulado de barridos y descargas.
- `public/data/ranking_motocicletas_provincia.csv`: ranking acumulado por provincia, con recuento, peso porcentual, puesto y número de periodos con datos. Mantiene separados nuevos (provincia de matriculación) y usados (provincia de domicilio del vehículo).
- `public/data/evolucion_motocicletas_provincia.csv`: evolución mensual provincial, con recuentos y peso porcentual dentro de cada ámbito y mes.
- `public/data/resumen_territorial.json`: totales, número de provincias, concentración de las cinco y diez primeras, periodos disponibles y trazabilidad de códigos provinciales vacíos.
- `public/data/informe_dispersion_provincias.json`: resumen nacional de coincidencia y dispersión, evolución mensual, ranking provincial, principales flujos, seguimiento de Segovia y validación de totales.
- `public/data/dispersion_provincias_mensual.csv`: evolución mensual de matriculaciones en la misma provincia, en otra provincia y con domicilio no informado.
- `public/data/dispersion_provincias_ranking.csv`: ranking por provincia de matriculación, con volúmenes y porcentaje de domicilios externos sobre domicilios conocidos.
- `public/data/dispersion_provincias_flujos.csv`: flujos interprovinciales ordenados por volumen.
- `public/data/dispersion_balance_provincial.csv`: salidas, entradas y saldo neto interprovincial por provincia, con indicadores relativos sobre el volumen de matriculaciones.
- `public/data/dispersion_corredores_estabilidad.csv`: estabilidad y simetría de cada corredor dirigido, con meses activos, persistencia, peso sobre salidas del origen, pesos mensuales, flujo inverso, simetría y evolución mensual.
- `public/data/matriz_dispersion_provincias.csv`: matriz completa de combinaciones entre provincias de matriculación y domicilio, incluidos los pares con cero registros.

El script `generar_informe_provincial.py` produce estas tres salidas a partir del CSV provincial. La generación se ejecuta en el workflow mensual y queda cubierta por pruebas automatizadas. Los códigos provinciales vacíos se identifican expresamente; no se asigna una provincia por inferencia. El código `NA` se conserva como Navarra. El script `generar_informe_dispersion.py` cruza el CSV de matriculación y domicilio de vehículos nuevos con el agregado provincial, exige coincidencia exacta de los totales y genera el resumen, evolución, ranking, flujos, matriz de dispersión y balance interprovincial por provincia. El balance incorpora las salidas (matriculadas en la provincia y domiciliadas fuera), las entradas (domiciliadas en la provincia y matriculadas fuera) y el saldo neto (entradas menos salidas), tanto en número de registros como en porcentaje del volumen de matriculaciones de la provincia. Los flujos solo se calculan cuando ambos códigos provinciales están informados y son distintos; los porcentajes relativos usan como denominador las matriculaciones de la provincia. La matriz se presenta en formato largo y contiene todas las combinaciones de las provincias presentes en ambas dimensiones, también las que tienen recuento cero. El informe se regenera en cada ejecución mensual y sus salidas quedan incluidas en los artefactos piloto y en la publicación de agregados.

Los rankings absolutos no se interpretan como tasas de penetración ni como intensidad de mercado por habitante. Si en una fase posterior se incorpora una fuente oficial y comparable de población o parque de motocicletas, podrán añadirse indicadores relativos sin sustituir los recuentos originales.

Las cifras elevadas de una provincia, incluida Segovia, no se corrigen ni se descartan por su magnitud. Se conservan cuando proceden de los microdatos DGT y superan las validaciones de integridad. Su interpretación contextual se separa de la validación del dato.

Si no existe una fuente válida para un periodo, la interfaz debe mostrar **Dato no disponible en DGT**, no un cero. Un cero solo puede mostrarse cuando se ha procesado la fuente correspondiente y no contiene registros de esa categoría. No se exportan campos personales ni identificadores sensibles.

### Ejecución y estado de la automatización

El workflow `.github/workflows/actualizar-matraba.yml` se ejecuta manualmente desde GitHub Actions y ofrece dos modos:

- `piloto` (predeterminado): descarga, archiva y procesa las fuentes; adjunta los resultados al GitHub Release y genera un artefacto de auditoría, pero no sustituye los agregados publicados.
- `actualizar`: además publica los CSV y JSON generados en `public/data`.

Admite una lista opcional de meses separados por comas; por ejemplo, `2026-07,2026-08,2026-09`. Si se deja vacío, consulta el mes actual y el anterior, tanto para matriculaciones como para transferencias.

El calendario está configurado como **barrido diario a las 05:25 UTC**. No es un calendario de publicación mensual en días fijos: el barrido diario permite detectar la primera disponibilidad de cada fichero mensual de la DGT. Las ejecuciones programadas publican los agregados si el procesamiento termina correctamente. GitHub Actions puede iniciar una ejecución con retraso respecto a la hora del cron.

### Estado de verificación de la automatización (08-12-2026)

**Verificado en GitHub Actions y en los datos publicados:**

- La ejecución programada más reciente revisada es la [run #68 del 08-12-2026](https://github.com/salmontotheiron-max/motocicletas/actions/runs/48111518348). Terminó con conclusión `success`.
- En esa ejecución terminaron correctamente las pruebas unitarias, las descargas y validaciones de matriculaciones y transferencias, la recuperación y archivo de ZIP históricos, el procesamiento, la generación de rankings e indicadores territoriales, el informe de dispersión, el informe territorial integrado y la publicación de agregados.
- El inventario y el manifiesto publicados contienen **20 capturas válidas procesadas: 10 de matriculaciones y 10 de transferencias**, correspondientes a enero-octubre de 2026. Se conserva una versión válida seleccionada por periodo y fuente.
- El informe territorial integrado publicado tiene fecha de corte 31-10-2026. Para motocicletas nuevas de códigos 50 y 51 recoge 244.618 matriculaciones y concilia el cruce provincial con el agregado independiente, con diferencia de cero registros.
- En el barrido del 08-12-2026, noviembre y diciembre de 2026 devolvieron HTTP 404 tanto para matriculaciones como para transferencias. Ambos periodos permanecen como `no_disponible_en_barrido`; no deben interpretarse como meses con cero operaciones.
- Los inventarios `public/data/capturas_mensuales.json` y `public/data/capturas_transferencias_mensuales.json` registran la fecha de cada barrido, periodos consultados, estado de descarga, URL, tamaño, número de registros y SHA-256 cuando la fuente está disponible.
- El manifiesto `public/data/manifest.json` identifica las fuentes seleccionadas y sus hashes. Los ZIP originales se conservan como activos de GitHub Releases.
- La ejecución programada publica los agregados y el informe territorial integrado en `main`. El modo manual `piloto` no sustituye los agregados publicados; el modo manual `actualizar` sí lo hace.

**Comprobaciones pendientes:**

- Repetir los barridos hasta que la DGT publique los ficheros de noviembre y diciembre de 2026.
- Verificar los nuevos periodos después de su captura y comprobar que las conciliaciones y los totales se mantienen.
- Revisar en el dashboard el comportamiento de los datos no disponibles y la carga de recursos externos (atlas provincial y CSV de marca/modelo alojado en Cloudflare R2).

## Dashboard conectado a MATRABA

El `index.html` consume directamente los agregados publicados en `public/data`; no utiliza la muestra estática ANESDOR de 2025 ni requiere una API externa.

### Contenido y filtros

- Filtro por periodo mensual o acumulado de todos los periodos disponibles.
- Filtro por provincia.
- Filtro por código 50 (motocicleta de dos ruedas sin sidecar) o 51 (motocicleta con sidecar).
- Indicadores separados de matriculaciones nuevas, matriculaciones de vehículos usados (`IND_NUEVO_USADO=U`) y transferencias (`CLAVE_TRAMITE=2`), con desglose de `COD_POSESION`.
- Evolución mensual, composición por tipo y ranking provincial.
- Tabla de intensidad territorial con población y parque de referencia.
- Exportación CSV del subconjunto filtrado e impresión/guardado en PDF.

### Fuentes consumidas

- `manifest.json` y `periodos.json`: inventario, periodos disponibles y trazabilidad de capturas.
- `matriculaciones_nuevos_usados_por_tipo.csv`: serie mensual nacional por código y condición nuevo/usado.
- `matriculaciones_motocicletas_por_provincia.csv`: distribución provincial y mensual.
- `ranking_motocicletas_provincia.csv`: ranking acumulado publicado.
- `indicadores_intensidad_territorial.csv`: intensidad por población y parque.

Las matriculaciones nuevas se agregan por provincia de matriculación; las matriculaciones de vehículos usados (`CLAVE_TRAMITE=1`, `IND_NUEVO_USADO=U`) por provincia del domicilio registral. Las transferencias (`CLAVE_TRAMITE=2`) se presentan aparte y se clasifican como venta declarada (`COD_POSESION=V`), subasta (`S`) o sin clasificar. El domicilio registral no identifica la provincia física de venta ni acredita el uso habitual. El panel mantiene los universos separados y etiqueta su alcance geográfico. Los indicadores de población/parque corresponden al acumulado publicado y no se recalculan al seleccionar un mes o un único código.

El dashboard debe servirse desde la raíz del sitio para que las rutas relativas `public/data/` resuelvan correctamente. Si un fichero no está disponible o falla la carga, muestra un error explícito; no sustituye ausencias por ceros.


### Indicadores relativos de intensidad territorial

Se incorporan dos referencias oficiales provinciales:

- `public/data/poblacion_provincial_2025.csv`: cifras oficiales de población a 1 de enero de 2025 (INE, declaradas por el Real Decreto 1117/2025).
- `public/data/parque_motocicletas_provincia_2025.csv`: parque de motocicletas a 31 de diciembre de 2025 (DGT, Anuario Estadístico General 2025, tabla 75).
- `public/data/fuentes_referencias_territoriales.json`: fuentes, fechas de referencia y descarga, cobertura y total nacional de control.

El script `generar_indicadores_intensidad.py` genera:

- `indicadores_intensidad_territorial.csv`: matriculaciones nuevas acumuladas por 1.000 habitantes y como porcentaje del parque provincial de referencia.
- `metodologia_indicadores_territoriales.json`: periodos, fórmulas, fuentes y limitaciones.

La cobertura de los dos denominadores debe ser exactamente de 52 territorios (50 provincias y las ciudades autónomas), sin códigos duplicados, nombres incompatibles ni fechas de referencia distintas de las declaradas. El total del parque de motocicletas debe coincidir con 4.510.222 unidades de la tabla 75 de la DGT.

Los indicadores se calculan únicamente para matriculaciones nuevas de motocicletas (códigos 50 y 51), por provincia de matriculación. No se calculan ratios de venta→circulación para matriculaciones usadas ni transferencias: `IND_NUEVO_USADO=U` identifica vehículos usados en un trámite de matriculación, mientras que `CLAVE_TRAMITE=2` identifica transferencias. La DGT no aporta en los campos territoriales validados la provincia física de compraventa; el domicilio registral solo puede usarse como proxy del destino registral. Los flujos acumulados de 2026 se comparan con población de 1-1-2025 y parque de 31-12-2025; por tanto, son indicadores descriptivos de intensidad, no tasas de renovación ni cuotas de mercado.

Se marca `REVISAR` cuando las matriculaciones acumuladas alcanzan el 25% del parque de referencia. El umbral es una señal operativa de revisión, no una anomalía confirmada. No excluye ni corrige registros. En particular, los valores elevados de Segovia se conservan íntegramente.

La generación se ejecuta en el workflow mensual después del agregado provincial, por lo que los dos archivos de salida se publican junto con el resto de datos cuando el workflow actualiza `public/data`.


### Informe territorial integrado recurrente

El script `generar_informe_territorial_integrado.py` construye `informes/informe-territorial-integrado.md` a partir de los CSV y JSON generados en cada ejecución MATRABA. El diagnóstico de dispersión incorpora todas las provincias con más del 20% de domicilios externos, su persistencia mensual, concentración de destinos (principal destino, tres primeros, HHI y número efectivo de destinos) y una advertencia para muestras inferiores a 300 domicilios conocidos. Incluye la serie mensual, concentración provincial, intensidad respecto a población y parque, dispersión entre provincia de matriculación y domicilio del vehículo, balance de entradas/salidas, flujos origen-destino, persistencia y variabilidad mensual de corredores, comparación del flujo inverso y seguimiento de Segovia. El generador verifica que el total de motocicletas nuevas por códigos 50/51 coincide con el cruce provincial y que este ha superado la conciliación con el agregado independiente.

En los barridos programados y en el modo manual `actualizar`, el informe se incorpora al commit junto con `public/data`. En modo `piloto`, se adjunta al artefacto y al GitHub Release, sin actualizar el informe publicado en la rama. La generación está cubierta por pruebas unitarias. Los umbrales se muestran como alertas de revisión, nunca como anomalías confirmadas.


## Auditoría de cobertura de la red comercial por marca

El script `generar_auditoria_cobertura_red.py` genera `evidencias/red_comercial/auditoria_cobertura.csv` y `auditoria_cobertura.json` a partir del inventario de marcas/fuentes y de la última captura. El workflow `capturar-red-comercial.yml` regenera ambos ficheros después de cada barrido.

La matriz clasifica la evidencia de las fuentes, no el tamaño ni la cobertura exhaustiva de la red:

- `verified`: reservado a verificaciones individuales documentadas manualmente; no se asigna por una captura automática.
- `partial`: existe contenido de directorio visible, pero los establecimientos no se han auditado/deduplicado, o el localizador aún no muestra entradas.
- `dynamic_unextractable`: existe un localizador cuyo contenido dinámico no puede auditarse con la captura HTML.
- `not_found`: reservado a una búsqueda manual documentada con alcance, fecha y fuentes consultadas; nunca se infiere por ausencia de captura.
- `pending`: no hay fuente primaria específica o la captura no permite evaluar el directorio.

El recuento de establecimientos verificados se mantiene vacío hasta que haya comprobaciones individuales. La falta de fuente, un error HTTP, un localizador vacío o una web sin contenido extraíble no significan que la marca carezca de red comercial. Los cambios de texto de una página tampoco prueban aperturas, cierres ni cambios de operador.


### Captura técnica reproducible de fuentes

El script \`capturar_fuentes_red_comercial.py\` consulta exclusivamente las URLs HTTPS del inventario vigente y registra hashes SHA-256, extractos limitados y estados HTTP en SQLite. La migración \`migraciones/002_capturas_fuentes.sql\` añade el registro por fuente y captura. La guía \`informes/guia-captura-reproducible-red-comercial.md\` documenta ejecución, límites y salvaguardas. Esta fase no programa barridos periódicos ni transforma cambios de hash en aperturas, cierres o cambios de operador: cualquier interpretación comercial requiere revisión humana.


## Nuevo alcance del cuadro de mando de mercado (13-11-2026)

El dashboard incorpora una vista de matriculaciones nuevas por marca y segmento y un cruce entre provincia de matriculación y domicilio registral del vehículo. El alcance funcional, fórmulas, limitaciones y datos pendientes se documentan en [la especificación del cuadro de mando](informes/especificacion-dashboard-mercado-2026-11-13.md). No se generan informes narrativos por distribuidor como entregable. La provincia de domicilio registral se presenta como proxy territorial, no como localización observada de circulación; las transferencias de usados no se etiquetan como ventas localizadas mientras no se valide el campo provincial de la operación.

La captura mensual de transferencias DGT se gestiona por separado de las matriculaciones mediante `descargar_transferencias_mensual.py`; el procesador publica el desglose por marca/modelo y domicilio registral, sin inferir una provincia de venta que la fuente no contiene.

En transferencias DGT, `COD_POSESION=V` permite aislar registros marcados como venta y `COD_POSESION=S` subastas. La provincia publicada sigue siendo el domicilio registral del vehículo, no el lugar de venta.

El CSV de desglose por marca/modelo conserva las columnas históricas y añade campos semánticos explícitos para evitar confusiones. Incluye registros de matriculación y de transferencia; no debe interpretarse como un CSV exclusivamente de matriculaciones. El campo `COD_POSESION` conserva el valor bruto del TXT DGT, incluidos códigos no catalogados, y la clasificación descriptiva se mantiene en `naturaleza_operacion`. `CLAVE_TRAMITE` (1 matriculación, 2 transferencia), `IND_NUEVO_USADO` (estado del vehículo en su matriculación original), `COD_POSESION` (V venta declarada, S subasta, vacío/no especificado) y `naturaleza_operacion` (clasificación descriptiva derivada de `COD_POSESION` y del tipo de registro). Estos campos son independientes. En particular, `IND_NUEVO_USADO=N` en una transferencia no convierte la operación en una venta de vehículo nuevo; describe su condición en la matriculación original. Las transferencias sin `COD_POSESION` explícito permanecen sin clasificar y no se suman a las ventas declaradas.
