# Datos de «Granada en cifras»

CSV en UTF-8, separados por comas y con cabecera. Los decimales llevan punto. Fechas en formato AAAA-MM.

| Fichero | Columnas | Fuente |
|---|---|---|
| `ciberdelitos-enero-septiembre.csv` | `ambito`; `2025` y `2026`, ciberdelitos conocidos de enero a septiembre; `cambio_pct` | [Balance de Criminalidad, tercer trimestre de 2026](https://www.interior.gob.es/opencms/export/sites/default/.galleries/galeria-de-prensa/documentos-y-multimedia/balances-e-informes/2026/Balance-de-Criminalidad-Tercer-Trimestre-2026.pdf), Ministerio del Interior. 2026, provisional |
| `ciberdelitos-por-anyo.csv` | `anyo`; `ciberdelitos`; `periodo`; `estado`. 2026 solo llega a septiembre: no lo compares con años completos | [Series anuales por provincias](https://estadisticasdecriminalidad.ses.mir.es/sec/jaxiPx/files/_px/es/csv_c/Datos5/l0/05002.csv_c?nocab=1), Ministerio del Interior; 2026, del balance |
| `ciberdelitos-por-municipio.csv` | `municipio`; `ene_sep_2025`; `ene_sep_2026`; `cambio_pct` | El mismo balance, que solo detalla estos diez |
| `ciberdelitos-por-tipo.csv` | `tipo`; `ene_sep_2026`; `cambio_pct` respecto a 2025 | El mismo balance |
| `facturas-con-la-cuenta-cambiada.csv` | `se_conocio`; `donde`; `empresas`; `importe_eur` y `recuperado_o_frenado_eur`, de cada caso; `que_paso`; `fuente` | La noticia enlazada en cada fila. Donde la noticia dice «más de», va esa cifra. Un cero en lo recuperado quiere decir que no consta |
| `ataques-y-detenciones.csv` | `fecha`, de los hechos o de la noticia; `a_quien`; `que_paso`; `resultado`; `fuente` | La nota oficial o la noticia enlazada en cada fila |
| `ayuntamientos-dmarc.csv` | `situacion`; `ayuntamientos`; `parte_pct` | Medición propia por DNS público, 28 de diciembre de 2026 |
| `servicios-a-la-vista.csv` | `que_responde`; `servicios` | [Shodan](https://www.shodan.io/), 28 de diciembre de 2026, contando solo cuatro grandes operadores |

El 25,6 % y el 20,2 % de los delitos salen del mismo balance. Las tasas por habitante del informe usan la [población oficial de la provincia](https://www.boe.es/boe/dias/2026/12/03/pdfs/BOE-A-2026-25458.pdf) (BOE) y la [del país](https://www.ine.es/dyngs/Prensa/Censo22026.pdf) (INE).
