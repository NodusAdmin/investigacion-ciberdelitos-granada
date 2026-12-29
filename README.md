# Granada en cifras: ciberdelitos, empresas atacadas y detenciones

[Read this in English](README.en.md)

Cuántos ciberdelitos se conocen en la provincia de Granada, qué les está pasando a sus empresas y qué puede comprobar gratis un negocio pequeño. Una investigación de [Nodus Inteligencia](https://www.nodusinteligencia.com/) con datos oficiales, casos publicados y mediciones propias.

- **Artículo:** <https://www.nodusinteligencia.com/investigacion-ciberdelitos-granada.html>
- **Informe completo:** [PDF de 10 páginas](informe/nodus-informe-ciberdelitos-granada-2026-12-es.pdf), TLP:CLEAR
- **Datos:** ocho tablas en CSV, en [`datos/`](datos/)
- **Guías para negocios pequeños:** [¿Circulan ya tus contraseñas?](guias/1-circulan-ya-tus-contrasenas.md) y [Cuatro comprobaciones gratis](guias/2-cuatro-comprobaciones-gratis.md)

## Lo principal

- **8.212 ciberdelitos** entre enero y septiembre de 2026, un **12,2 % más** que un año antes. En Andalucía bajaron un 0,6 % y en España subieron un 1,7 %. Ninguna otra provincia andaluza sube tanto.
- **Uno de cada cuatro delitos** conocidos en la provincia ya es un ciberdelito: el 25,6 %, frente al 20,2 % en España.
- **Doce empresas** de la provincia a las que cambiaron la cuenta de una factura desde 2022, por unos 450.000 €. Se recuperaron o frenaron unos 270.000 €.
- **Unos veinte casos de ransomware al año** investiga en la provincia la Guardia Civil, según [IDEAL](https://www.ideal.es/granada/ola-global-ciberataques-sorprende-escudo-pymes-granada-20261227234745-nt.html).
- **32 de 163 ayuntamientos** tienen protegido su dominio contra los correos falsos. Otros 21 lo tienen a medias y 110 no tienen esa protección, que es gratuita.

## Ciberdelitos conocidos cada año en la provincia

```mermaid
xychart-beta
    x-axis [2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025]
    y-axis "Ciberdelitos" 0 --> 10000
    bar [1391, 1564, 1923, 2317, 3366, 4355, 4597, 5429, 9937, 9480, 9864]
```

En 2023 subieron un 83 % en un solo año, cuando en España fue un 26 %. No hemos encontrado una explicación oficial de esa diferencia, y puede deberse a un cambio en la forma de registrarlos. La serie completa, desde 2011, está en [`datos/ciberdelitos-por-anyo.csv`](datos/ciberdelitos-por-anyo.csv).

## Los datos

| Fichero | Filas | Contenido |
|---|---|---|
| [`ciberdelitos-enero-septiembre.csv`](datos/ciberdelitos-enero-septiembre.csv) | 3 | Granada, Andalucía y España, 2025 y 2026 |
| [`ciberdelitos-por-anyo.csv`](datos/ciberdelitos-por-anyo.csv) | 16 | La provincia desde 2011 |
| [`ciberdelitos-por-municipio.csv`](datos/ciberdelitos-por-municipio.csv) | 10 | Los diez municipios que detalla el balance oficial |
| [`ciberdelitos-por-tipo.csv`](datos/ciberdelitos-por-tipo.csv) | 2 | Estafas informáticas y el resto |
| [`facturas-con-la-cuenta-cambiada.csv`](datos/facturas-con-la-cuenta-cambiada.csv) | 8 | Los casos publicados, con importe y fuente |
| [`ataques-y-detenciones.csv`](datos/ataques-y-detenciones.csv) | 14 | Otros casos desde finales de 2021, con fuente |
| [`ayuntamientos-dmarc.csv`](datos/ayuntamientos-dmarc.csv) | 3 | Protección contra los correos falsos, en totales |
| [`servicios-a-la-vista.csv`](datos/servicios-a-la-vista.csv) | 6 | Equipos que responden desde Internet, según Shodan |

Las columnas y la fuente de cada tabla están en [`datos/README.md`](datos/README.md).

## Método y límites

- **Ciberdelitos.** Son hechos conocidos de ciudadanos y empresas juntos, no solo de empresas. Los de 2026 son provisionales y pueden cambiar.
- **Casos.** No es una lista completa: solo recoge lo publicado. La suma de 450.000 € es nuestra. Las personas detenidas o investigadas lo son como presuntas autoras.
- **Ayuntamientos.** Es una consulta a los registros públicos de Internet (DNS) hecha el 28 de diciembre de 2026. La provincia tiene 174 municipios: once quedaron fuera, por no tener correo en el dominio de su web, no constar su web o no poder comprobarse. No publicamos cuáles están sin proteger.
- **Servicios a la vista.** Son recuentos que Shodan ya tenía, con la ubicación aproximada. No se ha entrado ni intentado entrar en ningún equipo. Granada no destaca sobre la media.
- No se nombra a ninguna empresa afectada.

## Cómo citarla

> Nodus Inteligencia (2026). *Granada en cifras: ciberdelitos, empresas atacadas y detenciones*. 28 de diciembre de 2026. https://www.nodusinteligencia.com/investigacion-ciberdelitos-granada.html

También vale el botón «Cite this repository» de GitHub, que usa [`CITATION.cff`](CITATION.cff). En las cifras oficiales, cita también su fuente.

## Licencia

Los textos, las guías y las mediciones de Nodus Inteligencia se pueden usar y compartir sin fines comerciales, citando la fuente y enlazando a <https://www.nodusinteligencia.com/> ([CC BY-NC 4.0](LICENSE)). Los datos del Ministerio del Interior, de Shodan y de los medios citados mantienen las condiciones de cada fuente.

## Contacto

Correcciones, dudas o datos que añadir: <contacto@nodusinteligencia.com>. [Nodus Inteligencia](https://www.nodusinteligencia.com/) es una empresa granadina de ciberseguridad e inteligencia de amenazas.
