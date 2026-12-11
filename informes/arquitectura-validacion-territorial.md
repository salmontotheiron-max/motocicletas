# Arquitectura de validación territorial

## Política de control

La **validación provincial es el control territorial principal y bloqueante** del proyecto. La **inspección municipal es complementaria y no bloqueante**: aporta granularidad adicional cuando las fuentes oficiales están disponibles, pero su indisponibilidad no invalida una validación provincial correcta.

Esta separación no implica sustituir observaciones municipales por estimaciones provinciales. Los datos provinciales no se desagregan ni se imputan a municipios.

## Control provincial obligatorio

El workflow `.github/workflows/validacion-provincial.yml` debe verificar, como mínimo:

- Descarga de las fuentes históricas y comprobación SHA-256.
- Integridad y procesamiento de los periodos previstos.
- Alcance de motocicletas limitado a `COD_TIPO` 50 y 51.
- Coherencia de los ámbitos: nuevas por provincia de matriculación y usadas por domicilio registral del vehículo.
- Conciliación exacta de los agregados provinciales con los totales generales por periodo y condición.
- Publicación del informe y artefactos de evidencia.

Un fallo de estas comprobaciones mantiene fallida la validación territorial principal.

## Inspección municipal complementaria

El workflow `.github/workflows/inspeccion-fuentes-municipales.yml` puede:

- Inspeccionar la estructura de las fuentes oficiales del INE y la DGT.
- Calcular indicadores municipales cuando ambas fuentes estén disponibles.
- Conciliar el resultado municipal con el artefacto MATRABA provincial del mismo commit.
- Conservar el estado, los logs, los hashes y los resultados como artefacto de auditoría.

Si una fuente municipal devuelve un error HTTP, falla TLS, no está publicada o no puede recuperarse el artefacto provincial, el workflow registra la incidencia y el alcance no verificado. No debe transformar la ausencia en cero ni fabricar un resultado municipal. El workflow se configura como no bloqueante; sus errores técnicos siguen visibles en los pasos y en el artefacto.

La verificación TLS de `curl` permanece habilitada. No se permite usar `--insecure`, `-k` ni mecanismos equivalentes para sortear errores de certificados.

## Interpretación y límites

- Una validación provincial correcta respalda los totales y distribuciones provinciales auditados, no la distribución entre municipios.
- La falta de inspección municipal significa «granularidad municipal no verificada», no «sin actividad».
- No se interpolan, reparten ni estiman recuentos municipales a partir de totales provinciales.
- Se mantienen separados los universos de matriculaciones nuevas, matriculaciones de usados y transferencias, así como sus respectivas dimensiones territoriales.
- Una inspección municipal satisfactoria añade evidencia; nunca sustituye ni relaja los controles provinciales.

## Evidencia provincial existente

El proyecto ya dispone de una validación provincial histórica satisfactoria para enero-septiembre de 2026, con descarga y verificación de nueve ZIP, procesamiento, auditoría de motocicletas nuevas y conciliación exacta entre totales provinciales y generales. Esta evidencia no acredita cobertura municipal.
