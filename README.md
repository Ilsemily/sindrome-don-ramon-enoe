# El Síndrome de Don Ramón: Precariedad laboral y movilidad social en México (ENOE 2025)

## Introducción y marco conceptual
La precariedad laboral (cuando el trabajo no ofrece garantías básicas ni continuidad) es en muchos casos una de las causas principales de la precariedad económica, aunque esta última también puede darse por deudas, inflación o falta de ahorros.

Por otro lado, Don Ramón —personaje entrañable de la serie *El Chavo del Ocho*— es famoso por frases como *“Ningún trabajo es malo, lo malo es tener que trabajar”* o *“No es que sea pobre, lo que pasa es que tengo mala racha”*, una manera cómica de retratar su lucha constante por pagar la renta, conseguir empleos temporales y mal pagados y salir adelante con una hija. Esta idea no afirma que a Don Ramón no le guste trabajar: a lo largo de la serie lo vimos como vendedor de churros, lustrador de zapatos, ropavejero y otros oficios que tenían algo en común: todos eran oficios precarios.

Tampoco se afirma que todos los trabajadores precarios se parezcan al personaje; más bien, Don Ramón funciona aquí como metáfora de una contradicción que refleja la promesa rota de la movilidad social: trabajar, buscar cómo ganarse la vida, tener habilidades prácticas y aun así vivir en condiciones de inseguridad económica persistentes. Este personaje encuadra la distancia entre el esfuerzo individual y las oportunidades estructurales, ayudando a desmitificar la promesa social que nos vendieron desde jóvenes: *“si estudias, conseguirás un buen trabajo”*.

## Datos y metodología
Para este análisis se utilizan los microdatos públicos de la tabla **SDEM** (tabla sociodemográfica) de la **Encuesta Nacional de Ocupación y Empleo (ENOE)** dividida por trimestres del año **2025**, junto con la documentación metodológica oficial de la encuesta.

* **Fuente de datos:** [Encuesta Nacional de Ocupación y Empleo (ENOE) – INEGI](https://www.inegi.org.mx/programas/enoe/15ymas/default.html?init=2#datos_abiertos)
* **Periodo de análisis:** Trimestres de 2025, elegido por la coyuntura de aceleración hacia la migración digital impulsada por la inteligencia artificial.
* **Variables de interés:** Nivel educativo, edad, sexo, entidad federativa, condición de ocupación, ingresos laborales y características relacionadas con la informalidad.
* **Herramientas:** Python (`pandas`) en Google Colab (`.ipynb`).

## Archivos del repositorio
* [`Síndrome_de_Don_Ramón.ipynb`](./Síndrome_de_Don_Ramón.ipynb) — *Notebook* de Google Colab con la limpieza, cruce y exploración de los microdatos de la ENOE 2025.
