# Informe territorial integrado de matriculaciones de motocicletas
## España · 2026-01 a 2026-11

**Fecha de corte:** 30/11/2026
**Universo:** motocicletas DGT de códigos 50 y 51.

## 1. Resumen ejecutivo

El periodo acumula **264.816 matriculaciones nuevas** y **3.776 matriculaciones con IND_NUEVO_USADO=U** (trámite 1; vehículo usado al matricularse).
- Transferencias separadas (CLAVE_TRAMITE=2): **385.823**; COD_POSESION: 0 ventas declaradas, 739 subastas y 385.084 sin clasificar.
- Las cinco primeras provincias reúnen el **45,93%**; las diez primeras, el **64,85%**.
- 67.379 (25,44%) de las nuevas tienen domicilio registral en otra provincia.
- Conciliación del cruce: diferencia 0 registros.
- Alertas REVISAR: ninguna.
Los indicadores son descriptivos; no son cuotas comerciales, tasas de renovación, medidas de residencia efectiva ni movimientos físicos.

## 2. Alcance y metodología

- Se incluyen exclusivamente los códigos 50 y 51; se excluyen 52–54 y 90–92.
- Nuevas: fecha de matriculación y provincia COD_PROVINCIA_MAT.
- Registros con IND_NUEVO_USADO=U: son trámites 1 de matriculación de vehículos usados; se fechan por FEC_TRAMITE y se asignan a COD_PROVINCIA_VEH. No equivalen al total de cambios de titularidad.
- Transferencias: CLAVE_TRAMITE=2, se contabilizan aparte. COD_POSESION=V identifica venta declarada, S subasta y vacío/no especificado queda sin clasificar. La provincia disponible es domicilio registral, no lugar físico de venta.
- El domicilio registral del vehículo no acredita residencia efectiva, concesionario, lugar de compra/entrega ni uso habitual.
- Población de referencia: 1-1-2025 (INE). Parque: 31-12-2025 (DGT, Anuario 2025, tabla 75).
- Los bastidores están parcialmente enmascarados; no se atribuyen identidades individuales ni causas no demostradas.

## 3. Evolución mensual

| Periodo | Nuevas (N) | Matriculaciones con estado U | Total |
| --- | --- | --- | --- |
| 2026-01 | 15.668 | 292 | 15.960 |
| 2026-02 | 17.114 | 333 | 17.447 |
| 2026-03 | 24.641 | 372 | 25.013 |
| 2026-04 | 24.054 | 353 | 24.407 |
| 2026-05 | 26.865 | 326 | 27.191 |
| 2026-06 | 32.023 | 399 | 32.422 |
| 2026-07 | 30.797 | 374 | 31.171 |
| 2026-08 | 20.455 | 291 | 20.746 |
| 2026-09 | 27.948 | 338 | 28.286 |
| 2026-10 | 25.053 | 343 | 25.396 |
| 2026-11 | 20.198 | 355 | 20.553 |

### Transferencias de motocicletas (trámite 2)

| Naturaleza declarada | Registros |
| --- | --- |
| Venta declarada (V) | 0 |
| Subasta (S) | 739 |
| Sin clasificar | 385.084 |
| Total transferencias | 385.823 |
Las transferencias no se suman a las matriculaciones nuevas ni a las matriculaciones de vehículos usados. Una transferencia sin COD_POSESION no se clasifica automáticamente como venta.
Desglose territorial: transferencias_motocicletas_por_provincia.csv, agrupado por COD_PROVINCIA_VEH (domicilio registral), tipo 50/51 y clasificación COD_POSESION. No representa la provincia física de venta.

## 4. Concentración provincial

### Diez primeras provincias por nuevas

| Puesto | Provincia | Nuevas | Peso |
| --- | --- | --- | --- |
| 1 | Barcelona | 46.408 | 17,52% |
| 2 | Madrid | 30.538 | 11,53% |
| 3 | Málaga | 17.260 | 6,52% |
| 4 | Valencia/València | 14.675 | 5,54% |
| 5 | Cádiz | 12.747 | 4,81% |
| 6 | Alicante/Alacant | 11.407 | 4,31% |
| 7 | Segovia | 10.686 | 4,04% |
| 8 | Illes Balears | 10.171 | 3,84% |
| 9 | Sevilla | 9.188 | 3,47% |
| 10 | Córdoba | 8.663 | 3,27% |
Top 5: 45,93%. Top 10: 64,85%. El ranking representa provincia de matriculación.

## 5. Intensidad territorial

### Matriculaciones por 1.000 habitantes

| Provincia | Nuevas | Por 1.000 |
| --- | --- | --- |
| Segovia | 10.686 | 67,43 |
| Ceuta | 1.022 | 12,23 |
| Córdoba | 8.663 | 11,22 |
| Cádiz | 12.747 | 10,14 |
| Málaga | 17.260 | 9,64 |
| Melilla | 755 | 8,70 |
| Illes Balears | 10.171 | 8,22 |
| Barcelona | 46.408 | 7,76 |
| Las Palmas | 7.984 | 6,84 |
| Jaén | 3.560 | 5,76 |

### Matriculaciones respecto al parque

| Provincia | Nuevas | Nuevas / parque |
| --- | --- | --- |
| Segovia | 10.686 | 92,95% |
| Córdoba | 8.663 | 12,26% |
| Cádiz | 12.747 | 8,77% |
| Las Palmas | 7.984 | 8,18% |
| Málaga | 17.260 | 7,48% |
| Jaén | 3.560 | 7,14% |
| Melilla | 755 | 7,09% |
| Zaragoza | 4.816 | 7,02% |
| Madrid | 30.538 | 6,70% |
| Huelva | 2.557 | 6,39% |
El umbral REVISAR es una señal operativa, no una anomalía confirmada ni motivo para excluir registros.

## 6. Dispersión matriculación-domicilio

| Relación | Registros | Porcentaje |
| --- | --- | --- |
| Misma provincia | 197.437 | 74,56% |
| Provincia distinta | 67.379 | 25,44% |
| Domicilio no informado | 0 | 0,00% |
| Total | 264.816 | 100,00% |
Matriz: 2.704 celdas. Cruce y agregado provincial: 264.816 y 264.816; diferencia cero.

### Mayor proporción de domicilios externos

| Provincia de matriculación | Nuevas | Domicilio externo | Porcentaje |
| --- | --- | --- | --- |
| Segovia | 10.686 | 10.496 | 98,22% |
| Córdoba | 8.663 | 5.752 | 66,40% |
| Madrid | 30.538 | 14.362 | 47,03% |
| Jaén | 3.560 | 1.634 | 45,90% |
| Palencia | 297 | 119 | 40,07% |
| Toledo | 1.244 | 457 | 36,74% |
| Sevilla | 9.188 | 3.302 | 35,94% |
| Burgos | 880 | 307 | 34,89% |
| Pontevedra | 4.527 | 1.579 | 34,88% |
| Araba/Álava | 1.191 | 405 | 34,01% |

### Diagnóstico provincial: dispersión superior al 20%

Se incluyen todas las provincias cuyo porcentaje acumulado de matriculaciones con domicilio registral externo supera el 20%. El porcentaje se calcula sobre domicilios conocidos. Se muestran volumen, persistencia mensual y concentración de destinos. El HHI se calcula sobre las salidas interprovinciales: 0 indica máxima dispersión y 10.000 concentración en un único destino. El número efectivo de destinos equivale a 10.000/HHI. La muestra pequeña se marca con menos de 300 domicilios conocidos; esos porcentajes requieren cautela.

| Provincia | Nuevas | Salidas | Externo | Meses >20% | Top destino | Top 1 | Top 3 | HHI | Muestra |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Segovia | 10.686 | 10.496 | 98,22% | 11/11 | Madrid | 77,88% | 83,38% | 6.090 | Adecuada |
| Córdoba | 8.663 | 5.752 | 66,40% | 11/11 | Sevilla | 41,72% | 69,78% | 2.221 | Adecuada |
| Madrid | 30.538 | 14.362 | 47,03% | 11/11 | Barcelona | 17,00% | 30,63% | 537 | Adecuada |
| Jaén | 3.560 | 1.634 | 45,90% | 11/11 | Granada | 78,52% | 88,62% | 6.236 | Adecuada |
| Palencia | 297 | 119 | 40,07% | 11/11 | Cantabria | 57,98% | 75,63% | 3.623 | Pequeña |
| Toledo | 1.244 | 457 | 36,74% | 11/11 | Madrid | 42,45% | 62,36% | 2.091 | Adecuada |
| Sevilla | 9.188 | 3.302 | 35,94% | 11/11 | Málaga | 28,86% | 66,38% | 1.884 | Adecuada |
| Burgos | 880 | 307 | 34,89% | 11/11 | Araba/Álava | 16,29% | 38,11% | 726 | Adecuada |
| Pontevedra | 4.527 | 1.579 | 34,88% | 11/11 | A Coruña | 60,29% | 89,68% | 4.284 | Adecuada |
| Araba/Álava | 1.191 | 405 | 34,01% | 10/11 | Bizkaia | 25,68% | 55,56% | 1.416 | Adecuada |
| Guadalajara | 690 | 222 | 32,17% | 11/11 | Madrid | 54,05% | 77,93% | 3.420 | Adecuada |
| Cáceres | 931 | 287 | 30,83% | 11/11 | Badajoz | 72,47% | 81,88% | 5.320 | Adecuada |
| Las Palmas | 7.984 | 2.260 | 28,31% | 11/11 | Santa Cruz de Tenerife | 99,96% | 100,00% | 9.991 | Adecuada |
| Albacete | 1.843 | 508 | 27,56% | 11/11 | Cuenca | 28,15% | 46,65% | 1.226 | Adecuada |
| Lugo | 527 | 144 | 27,32% | 11/11 | A Coruña | 31,25% | 73,61% | 2.118 | Adecuada |
| Valladolid | 2.091 | 563 | 26,92% | 11/11 | Palencia | 20,07% | 49,02% | 1.122 | Adecuada |
| La Rioja | 922 | 248 | 26,90% | 11/11 | Navarra | 37,10% | 59,68% | 1.809 | Adecuada |
| Ávila | 49 | 13 | 26,53% | 5/11 | Madrid | 69,23% | 92,31% | 5.148 | Pequeña |
| Zamora | 129 | 34 | 26,36% | 8/11 | Salamanca | 17,65% | 47,06% | 1.073 | Pequeña |
| Zaragoza | 4.816 | 1.251 | 25,98% | 11/11 | Madrid | 21,26% | 55,32% | 1.199 | Adecuada |
| Salamanca | 716 | 176 | 24,58% | 10/11 | Cáceres | 27,84% | 64,20% | 1.625 | Adecuada |
| Murcia | 8.461 | 1.977 | 23,37% | 10/11 | Alicante/Alacant | 69,60% | 82,70% | 4.971 | Adecuada |
| Navarra | 2.073 | 468 | 22,58% | 8/11 | La Rioja | 65,81% | 83,33% | 4.511 | Adecuada |

Provincias por encima del 20%: **23**. Superan el umbral en todos sus meses con datos: **17**. La persistencia se calcula con porcentajes mensuales sobre domicilios conocidos.

### Concentración de destinos

| Provincia | Destino principal | Registros | % de salidas | Tres destinos % | HHI | Destinos efectivos |
| --- | --- | --- | --- | --- | --- | --- |
| Segovia | Madrid | 8.174 | 77,88% | 83,38% | 6.090 | 1,64 |
| Córdoba | Sevilla | 2.400 | 41,72% | 69,78% | 2.221 | 4,50 |
| Madrid | Barcelona | 2.441 | 17,00% | 30,63% | 537 | 18,61 |
| Jaén | Granada | 1.283 | 78,52% | 88,62% | 6.236 | 1,60 |
| Palencia | Cantabria | 69 | 57,98% | 75,63% | 3.623 | 2,76 |
| Toledo | Madrid | 194 | 42,45% | 62,36% | 2.091 | 4,78 |
| Sevilla | Málaga | 953 | 28,86% | 66,38% | 1.884 | 5,31 |
| Burgos | Araba/Álava | 50 | 16,29% | 38,11% | 726 | 13,77 |
| Pontevedra | A Coruña | 952 | 60,29% | 89,68% | 4.284 | 2,33 |
| Araba/Álava | Bizkaia | 104 | 25,68% | 55,56% | 1.416 | 7,06 |
| Guadalajara | Madrid | 120 | 54,05% | 77,93% | 3.420 | 2,92 |
| Cáceres | Badajoz | 208 | 72,47% | 81,88% | 5.320 | 1,88 |
| Las Palmas | Santa Cruz de Tenerife | 2.259 | 99,96% | 100,00% | 9.991 | 1,00 |
| Albacete | Cuenca | 143 | 28,15% | 46,65% | 1.226 | 8,16 |
| Lugo | A Coruña | 45 | 31,25% | 73,61% | 2.118 | 4,72 |

La intensidad de dispersión y la concentración de destinos son dimensiones distintas: una provincia puede tener muchas matriculaciones domiciliadas fuera y dirigirlas casi todas a un único destino, o repartirlas entre numerosas provincias.

### Estabilidad y simetría de corredores

Cada corredor se define por provincia de matriculación → provincia de domicilio registral. Persistencia = meses con flujo positivo / meses disponibles. El peso sobre salidas usa como denominador todas las salidas interprovinciales del origen. La simetría compara ambos sentidos: 100% indica volúmenes iguales; 0% indica que solo existe flujo en un sentido. Los indicadores describen registros, no desplazamientos físicos.

**20 corredores de mayor volumen**

| Origen → domicilio | Registros | Meses activos | Persistencia | Peso salidas origen | Flujo inverso | Simetría |
| --- | --- | --- | --- | --- | --- | --- |
| Segovia → Madrid | 8.174 | 11/11 | 100,00% | 77,88% | 99 | 2,39% |
| Barcelona → Girona | 2.551 | 11/11 | 100,00% | 37,17% | 782 | 46,92% |
| Madrid → Barcelona | 2.441 | 11/11 | 100,00% | 17,00% | 962 | 56,54% |
| Córdoba → Sevilla | 2.400 | 11/11 | 100,00% | 41,72% | 237 | 17,97% |
| Las Palmas → Santa Cruz de Tenerife | 2.259 | 11/11 | 100,00% | 99,96% | 763 | 50,50% |
| Murcia → Alicante/Alacant | 1.376 | 11/11 | 100,00% | 69,60% | 218 | 27,35% |
| Cádiz → Sevilla | 1.362 | 11/11 | 100,00% | 69,45% | 193 | 24,82% |
| Jaén → Granada | 1.283 | 11/11 | 100,00% | 78,52% | 108 | 15,53% |
| Madrid → Illes Balears | 1.041 | 11/11 | 100,00% | 7,25% | 99 | 17,37% |
| Córdoba → Madrid | 1.016 | 11/11 | 100,00% | 17,66% | 158 | 26,92% |
| Barcelona → Illes Balears | 1.004 | 11/11 | 100,00% | 14,63% | 38 | 7,29% |
| Barcelona → Madrid | 962 | 11/11 | 100,00% | 14,02% | 2.441 | 56,54% |
| Sevilla → Málaga | 953 | 11/11 | 100,00% | 28,86% | 154 | 27,82% |
| Pontevedra → A Coruña | 952 | 11/11 | 100,00% | 60,29% | 197 | 34,29% |
| Sevilla → Almería | 932 | 11/11 | 100,00% | 28,23% | 7 | 1,49% |
| Madrid → Toledo | 917 | 11/11 | 100,00% | 6,38% | 194 | 34,92% |
| Girona → Barcelona | 782 | 11/11 | 100,00% | 87,77% | 2.551 | 46,92% |
| Santa Cruz de Tenerife → Las Palmas | 763 | 11/11 | 100,00% | 100,00% | 2.259 | 50,50% |
| Madrid → Valencia/València | 761 | 11/11 | 100,00% | 5,30% | 141 | 31,26% |
| Barcelona → Tarragona | 741 | 11/11 | 100,00% | 10,80% | 273 | 53,85% |

**Corredor principal de cada provincia con dispersión superior al 20%**

| Origen → domicilio | Registros | Meses activos | Peso salidas origen | Flujo inverso | Simetría | Evolución mensual (n) | Peso mensual (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Segovia → Madrid | 8.174 | 11/11 | 77,88% | 99 | 2,39% | 2026-01:526;2026-02:521;2026-03:827;2026-04:744;2026-05:805;2026-06:1008;2026-07:798;2026-08:481;2026-09:1017;2026-10:846;2026-11:601 | 2026-01:78.04;2026-02:81.15;2026-03:79.37;2026-04:75.46;2026-05:74.61;2026-06:75.96;2026-07:73.96;2026-08:75.51;2026-09:80.21;2026-10:80.65;2026-11:84.29 |
| Córdoba → Sevilla | 2.400 | 11/11 | 41,72% | 237 | 17,97% | 2026-01:149;2026-02:162;2026-03:281;2026-04:234;2026-05:273;2026-06:300;2026-07:213;2026-08:141;2026-09:252;2026-10:244;2026-11:151 | 2026-01:50.00;2026-02:53.64;2026-03:47.15;2026-04:37.38;2026-05:43.89;2026-06:37.69;2026-07:43.20;2026-08:40.63;2026-09:40.45;2026-10:37.65;2026-11:37.66 |
| Madrid → Barcelona | 2.441 | 11/11 | 17,00% | 962 | 56,54% | 2026-01:174;2026-02:243;2026-03:264;2026-04:310;2026-05:268;2026-06:238;2026-07:249;2026-08:93;2026-09:206;2026-10:195;2026-11:201 | 2026-01:17.47;2026-02:20.93;2026-03:15.67;2026-04:17.53;2026-05:17.35;2026-06:15.51;2026-07:17.02;2026-08:11.47;2026-09:16.89;2026-10:17.27;2026-11:19.14 |
| Jaén → Granada | 1.283 | 11/11 | 78,52% | 108 | 15,53% | 2026-01:61;2026-02:67;2026-03:94;2026-04:122;2026-05:104;2026-06:168;2026-07:160;2026-08:113;2026-09:171;2026-10:108;2026-11:115 | 2026-01:81.33;2026-02:85.90;2026-03:83.19;2026-04:87.77;2026-05:67.53;2026-06:79.25;2026-07:79.60;2026-08:83.70;2026-09:77.73;2026-10:70.13;2026-11:75.16 |
| Palencia → Cantabria | 69 | 11/11 | 57,98% | 16 | 37,65% | 2026-01:4;2026-02:3;2026-03:4;2026-04:3;2026-05:5;2026-06:6;2026-07:12;2026-08:13;2026-09:8;2026-10:9;2026-11:2 | 2026-01:66.67;2026-02:37.50;2026-03:36.36;2026-04:50.00;2026-05:55.56;2026-06:50.00;2026-07:63.16;2026-08:68.42;2026-09:66.67;2026-10:81.82;2026-11:33.33 |
| Toledo → Madrid | 194 | 11/11 | 42,45% | 917 | 34,92% | 2026-01:15;2026-02:5;2026-03:17;2026-04:16;2026-05:27;2026-06:26;2026-07:12;2026-08:11;2026-09:21;2026-10:24;2026-11:20 | 2026-01:51.72;2026-02:27.78;2026-03:34.69;2026-04:36.36;2026-05:47.37;2026-06:47.27;2026-07:27.91;2026-08:44.00;2026-09:46.67;2026-10:48.00;2026-11:47.62 |
| Sevilla → Málaga | 953 | 11/11 | 28,86% | 154 | 27,82% | 2026-01:62;2026-02:71;2026-03:90;2026-04:83;2026-05:74;2026-06:71;2026-07:77;2026-08:70;2026-09:95;2026-10:164;2026-11:96 | 2026-01:26.38;2026-02:31.00;2026-03:26.87;2026-04:27.85;2026-05:23.12;2026-06:24.15;2026-07:28.52;2026-08:25.00;2026-09:29.87;2026-10:36.36;2026-11:35.29 |
| Burgos → Araba/Álava | 50 | 11/11 | 16,29% | 65 | 86,96% | 2026-01:11;2026-02:3;2026-03:5;2026-04:7;2026-05:9;2026-06:4;2026-07:2;2026-08:1;2026-09:2;2026-10:5;2026-11:1 | 2026-01:28.95;2026-02:12.50;2026-03:14.71;2026-04:25.00;2026-05:29.03;2026-06:11.11;2026-07:5.41;2026-08:7.69;2026-09:7.41;2026-10:21.74;2026-11:6.25 |
| Pontevedra → A Coruña | 952 | 11/11 | 60,29% | 197 | 34,29% | 2026-01:52;2026-02:51;2026-03:76;2026-04:100;2026-05:101;2026-06:135;2026-07:104;2026-08:84;2026-09:88;2026-10:86;2026-11:75 | 2026-01:61.18;2026-02:62.20;2026-03:55.47;2026-04:56.82;2026-05:62.73;2026-06:66.83;2026-07:61.54;2026-08:61.76;2026-09:55.35;2026-10:56.58;2026-11:62.50 |
| Araba/Álava → Bizkaia | 104 | 11/11 | 25,68% | 85 | 89,95% | 2026-01:5;2026-02:8;2026-03:4;2026-04:7;2026-05:15;2026-06:10;2026-07:15;2026-08:18;2026-09:11;2026-10:10;2026-11:1 | 2026-01:12.20;2026-02:33.33;2026-03:22.22;2026-04:23.33;2026-05:39.47;2026-06:33.33;2026-07:26.79;2026-08:41.86;2026-09:17.74;2026-10:45.45;2026-11:2.44 |
| Guadalajara → Madrid | 120 | 11/11 | 54,05% | 457 | 41,59% | 2026-01:11;2026-02:10;2026-03:13;2026-04:12;2026-05:12;2026-06:8;2026-07:14;2026-08:11;2026-09:10;2026-10:11;2026-11:8 | 2026-01:45.83;2026-02:50.00;2026-03:72.22;2026-04:57.14;2026-05:48.00;2026-06:42.11;2026-07:77.78;2026-08:61.11;2026-09:52.63;2026-10:61.11;2026-11:36.36 |
| Cáceres → Badajoz | 208 | 11/11 | 72,47% | 179 | 92,51% | 2026-01:20;2026-02:18;2026-03:16;2026-04:14;2026-05:18;2026-06:25;2026-07:35;2026-08:6;2026-09:14;2026-10:22;2026-11:20 | 2026-01:74.07;2026-02:75.00;2026-03:72.73;2026-04:58.33;2026-05:81.82;2026-06:64.10;2026-07:72.92;2026-08:60.00;2026-09:70.00;2026-10:81.48;2026-11:83.33 |
| Las Palmas → Santa Cruz de Tenerife | 2.259 | 11/11 | 99,96% | 763 | 50,50% | 2026-01:175;2026-02:150;2026-03:196;2026-04:218;2026-05:217;2026-06:253;2026-07:226;2026-08:251;2026-09:221;2026-10:197;2026-11:155 | 2026-01:100.00;2026-02:100.00;2026-03:100.00;2026-04:100.00;2026-05:100.00;2026-06:100.00;2026-07:99.56;2026-08:100.00;2026-09:100.00;2026-10:100.00;2026-11:100.00 |
| Albacete → Cuenca | 143 | 11/11 | 28,15% | 2 | 2,76% | 2026-01:6;2026-02:7;2026-03:10;2026-04:17;2026-05:15;2026-06:23;2026-07:23;2026-08:21;2026-09:6;2026-10:8;2026-11:7 | 2026-01:19.35;2026-02:22.58;2026-03:23.81;2026-04:33.33;2026-05:30.00;2026-06:45.10;2026-07:35.94;2026-08:35.00;2026-09:14.63;2026-10:17.39;2026-11:17.07 |
| Lugo → A Coruña | 45 | 11/11 | 31,25% | 52 | 92,78% | 2026-01:1;2026-02:3;2026-03:5;2026-04:3;2026-05:4;2026-06:7;2026-07:8;2026-08:4;2026-09:5;2026-10:1;2026-11:4 | 2026-01:16.67;2026-02:27.27;2026-03:50.00;2026-04:18.75;2026-05:33.33;2026-06:50.00;2026-07:36.36;2026-08:28.57;2026-09:41.67;2026-10:6.25;2026-11:36.36 |
| Valladolid → Palencia | 113 | 11/11 | 20,07% | 17 | 26,15% | 2026-01:5;2026-02:9;2026-03:11;2026-04:11;2026-05:9;2026-06:14;2026-07:14;2026-08:7;2026-09:12;2026-10:11;2026-11:10 | 2026-01:15.15;2026-02:19.15;2026-03:22.45;2026-04:22.45;2026-05:13.64;2026-06:23.73;2026-07:23.33;2026-08:14.00;2026-09:23.53;2026-10:21.15;2026-11:21.28 |
| La Rioja → Navarra | 92 | 11/11 | 37,10% | 308 | 46,00% | 2026-01:8;2026-02:6;2026-03:8;2026-04:7;2026-05:7;2026-06:8;2026-07:15;2026-08:9;2026-09:8;2026-10:6;2026-11:10 | 2026-01:42.11;2026-02:50.00;2026-03:34.78;2026-04:36.84;2026-05:25.00;2026-06:25.00;2026-07:45.45;2026-08:50.00;2026-09:32.00;2026-10:40.00;2026-11:41.67 |
| Ávila → Madrid | 9 | 6/11 | 69,23% | 145 | 11,69% | 2026-01:1;2026-02:2;2026-03:0;2026-04:0;2026-05:0;2026-06:2;2026-07:0;2026-08:2;2026-09:1;2026-10:0;2026-11:1 | 2026-01:33.33;2026-02:100.00;2026-03:0.00;2026-04:0.00;2026-05:0.00;2026-06:66.67;2026-07:0.00;2026-08:100.00;2026-09:100.00;2026-10:0.00;2026-11:50.00 |
| Zamora → Salamanca | 6 | 5/11 | 17,65% | 41 | 25,53% | 2026-01:0;2026-02:0;2026-03:0;2026-04:1;2026-05:0;2026-06:1;2026-07:0;2026-08:2;2026-09:1;2026-10:0;2026-11:1 | 2026-01:0.00;2026-02:0.00;2026-03:0.00;2026-04:50.00;2026-05:0.00;2026-06:33.33;2026-07:0.00;2026-08:22.22;2026-09:25.00;2026-10:0.00;2026-11:14.29 |
| Zaragoza → Madrid | 266 | 11/11 | 21,26% | 239 | 94,65% | 2026-01:4;2026-02:3;2026-03:33;2026-04:14;2026-05:33;2026-06:33;2026-07:66;2026-08:14;2026-09:19;2026-10:17;2026-11:30 | 2026-01:7.84;2026-02:4.62;2026-03:25.78;2026-04:15.22;2026-05:26.83;2026-06:21.02;2026-07:40.24;2026-08:14.58;2026-09:14.62;2026-10:14.53;2026-11:23.44 |
| Salamanca → Cáceres | 49 | 11/11 | 27,84% | 9 | 31,03% | 2026-01:3;2026-02:4;2026-03:3;2026-04:5;2026-05:2;2026-06:5;2026-07:5;2026-08:3;2026-09:7;2026-10:6;2026-11:6 | 2026-01:42.86;2026-02:40.00;2026-03:15.79;2026-04:27.78;2026-05:15.38;2026-06:20.83;2026-07:23.81;2026-08:23.08;2026-09:35.00;2026-10:37.50;2026-11:40.00 |
| Murcia → Alicante/Alacant | 1.376 | 11/11 | 69,60% | 218 | 27,35% | 2026-01:95;2026-02:85;2026-03:141;2026-04:107;2026-05:151;2026-06:136;2026-07:164;2026-08:99;2026-09:130;2026-10:140;2026-11:128 | 2026-01:64.19;2026-02:63.91;2026-03:75.40;2026-04:71.33;2026-05:72.95;2026-06:70.47;2026-07:68.05;2026-08:71.74;2026-09:64.36;2026-10:67.63;2026-11:74.85 |
| Navarra → La Rioja | 308 | 11/11 | 65,81% | 92 | 46,00% | 2026-01:13;2026-02:12;2026-03:37;2026-04:20;2026-05:30;2026-06:38;2026-07:34;2026-08:34;2026-09:32;2026-10:31;2026-11:27 | 2026-01:68.42;2026-02:57.14;2026-03:72.55;2026-04:58.82;2026-05:78.95;2026-06:66.67;2026-07:61.82;2026-08:61.82;2026-09:65.31;2026-10:72.09;2026-11:58.70 |

El detalle completo de corredores, incluidos recuentos mensuales, peso mensual y flujo inverso, se publica en dispersion_corredores_estabilidad.csv.

### Principales corredores interprovinciales

| Provincia matriculación | Domicilio vehículo | Registros |
| --- | --- | --- |
| Segovia | Madrid | 8.174 |
| Barcelona | Girona | 2.551 |
| Madrid | Barcelona | 2.441 |
| Córdoba | Sevilla | 2.400 |
| Las Palmas | Santa Cruz de Tenerife | 2.259 |
| Murcia | Alicante/Alacant | 1.376 |
| Cádiz | Sevilla | 1.362 |
| Jaén | Granada | 1.283 |
| Madrid | Illes Balears | 1.041 |
| Córdoba | Madrid | 1.016 |
| Barcelona | Illes Balears | 1.004 |
| Barcelona | Madrid | 962 |
| Sevilla | Málaga | 953 |
| Pontevedra | A Coruña | 952 |
| Sevilla | Almería | 932 |
| Madrid | Toledo | 917 |
| Girona | Barcelona | 782 |
| Santa Cruz de Tenerife | Las Palmas | 763 |
| Madrid | Valencia/València | 761 |
| Barcelona | Tarragona | 741 |

## 7. Balance interprovincial

Salidas: matriculadas en la provincia y domiciliadas fuera. Entradas: domiciliadas en la provincia y matriculadas fuera. Saldo = entradas menos salidas. No son movimientos físicos.

### Saldos negativos

| Provincia | Salidas | Entradas | Saldo |
| --- | --- | --- | --- |
| Segovia | 10.496 | 195 | -10.301 |
| Córdoba | 5.752 | 866 | -4.886 |
| Barcelona | 6.863 | 4.367 | -2.496 |
| Madrid | 14.362 | 12.343 | -2.019 |
| Las Palmas | 2.260 | 780 | -1.480 |
| Murcia | 1.977 | 1.035 | -942 |
| Jaén | 1.634 | 737 | -897 |
| Zaragoza | 1.251 | 565 | -686 |
| Pontevedra | 1.579 | 921 | -658 |
| Valencia/València | 2.360 | 1.982 | -378 |

### Saldos positivos

| Provincia | Salidas | Entradas | Saldo |
| --- | --- | --- | --- |
| Illes Balears | 284 | 2.717 | +2.433 |
| Girona | 891 | 3.044 | +2.153 |
| Alicante/Alacant | 1.249 | 3.105 | +1.856 |
| Sevilla | 3.302 | 4.930 | +1.628 |
| Granada | 873 | 2.469 | +1.596 |
| Almería | 174 | 1.718 | +1.544 |
| Santa Cruz de Tenerife | 763 | 2.279 | +1.516 |
| A Coruña | 326 | 1.500 | +1.174 |
| Toledo | 457 | 1.379 | +922 |
| Castellón/Castelló | 162 | 1.082 | +920 |

### Principales flujos

| Provincia matriculación | Domicilio vehículo | Registros |
| --- | --- | --- |
| Segovia | Madrid | 8.174 |
| Barcelona | Girona | 2.551 |
| Madrid | Barcelona | 2.441 |
| Córdoba | Sevilla | 2.400 |
| Las Palmas | Santa Cruz de Tenerife | 2.259 |
| Murcia | Alicante/Alacant | 1.376 |
| Cádiz | Sevilla | 1.362 |
| Jaén | Granada | 1.283 |
| Madrid | Illes Balears | 1.041 |
| Córdoba | Madrid | 1.016 |
| Barcelona | Illes Balears | 1.004 |
| Barcelona | Madrid | 962 |
| Sevilla | Málaga | 953 |
| Pontevedra | A Coruña | 952 |
| Sevilla | Almería | 932 |

## 8. Seguimiento de Segovia

Segovia registra **10.686 nuevas**; 98,22% tienen domicilio en otra provincia. El flujo a Madrid suma 8.174 (76,49%).

| Magnitud | Registros |
| --- | --- |
| Salidas (matriculadas en Segovia, domicilio fuera) | 10.496 |
| Entradas (matriculadas fuera, domicilio Segovia) | 195 |
| Saldo neto | -10.301 |
| Misma provincia | 190 |

El patrón de Segovia corresponde al flujo de flotas ya comprobado: empresas matriculan en Segovia y destinan los vehículos a otras provincias. Es una explicación conocida, no una anomalía pendiente. Se conserva como indicador de matriculación frente a domicilio registral; no se corrigen ni excluyen registros.

### Evolución mensual de Segovia

| Periodo | Matriculaciones | Domicilio Segovia | Domicilio Madrid | Otras provincias |
| --- | --- | --- | --- | --- |
| 2026-01 | 686 | 12 | 526 | 148 |
| 2026-02 | 657 | 15 | 521 | 121 |
| 2026-03 | 1.061 | 19 | 827 | 215 |
| 2026-04 | 1.000 | 14 | 744 | 242 |
| 2026-05 | 1.102 | 23 | 805 | 274 |
| 2026-06 | 1.359 | 32 | 1.008 | 319 |
| 2026-07 | 1.110 | 31 | 798 | 281 |
| 2026-08 | 648 | 11 | 481 | 156 |
| 2026-09 | 1.285 | 17 | 1.017 | 251 |
| 2026-10 | 1.056 | 7 | 846 | 203 |
| 2026-11 | 722 | 9 | 601 | 112 |

## 9. Conclusiones y seguimiento

1. 264.816 nuevas en 11 periodos; top 10 provincial: 64,85%.
2. Dispersión interprovincial: 25,44% de domicilios conocidos.
3. Conciliación de cruce: diferencia 0.
4. Alertas activas: ninguna.
5. Las alertas requieren seguimiento y contraste; no prueban error, fraude ni causalidad.

## 10. Fuentes y reproducibilidad

Los CSV y JSON fuente se publican en public/data: agregado provincial, ranking, evolución, indicadores de intensidad, matriz, flujos, balance y resumen de dispersión. Este documento se regenera en cada ejecución que publica agregados.

**Nota metodológica:** Resultados orientativos por el enmascaramiento parcial de bastidores. El acceso a bastidores completos permitiría verificar coincidencias individuales y reducir incertidumbres.
