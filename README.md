# Análisis de Variables Termino de Giro e Inscripción de Actividades SII 2005-2023

Índice
1.- Introducción
2.- Estructura del Proyecto
3.- Preguntas de Investigación
4.- Conclusiones
5.- Gráficos

## 1. Introducción
Este proyecto tiene como objetivo analizar las variables asociados al Termino de Giro y Primera Inscripción de Actividades segun datos del SII, utilizando técnicas de ciencia de datos. Los datos provienen de (https://www.sii.cl/sobre_el_sii/estadisticas_inicio_de_actividades.html), disponible en el sitio oficial del gobierno, con información desde el año 2005 al 2023.
A través de procesamiento de datos, visualización y análisis estadístico, se busca identificar variables con mayores tendencias a nivel pais, region y comunas.

## 2. Estructura del Proyecto
Nombre del proyecto: Primera Inscripción de actividades y Termino de giro del SII

Fuente: sii.cl

Tamaño del conjunto de datos TG: Aproximadamente 124.368 registros con 7 variables
Tamaño del conjunto de datos PI: Aproximadamente 267.548 registros con 8 variables

Organización del directorio:
Cálculos: Contiene el archivo preprocesado y su procesamiento con Python

Datos: Contiene el archivo original denominado PUB_primera_inscripcion.xlsb y PUB_TG.xlsb. Además, los archivos "_limpio.xlsb", "resumen_generoTG.csv" y "resumen_total_PI.csv" donde se revisan los datos y se aplican filtros en el archivo.

Gráficos: Se utilizan visualizaciones generadas con Matplotlib y Seaborn basadas en las consultas realizadas.


## 3. Preguntas de Investigación
3.1 ¿Existe algún giro nivel país y comuna predominante para al inscribir actividad o terminar giro?

3.2 ¿Existe una mayor incidencia de casos en sectores de mayores o menores ingresos de la RM?

3.3 ¿Qué género presentara correlación con el rubro en primera inscripción y termino de giro?


## 4. Conclusiones
A continuación se presentan las respuestas respecto a cada pregunta realizada en el apartado anterior:

Pregunta 3.1 ¿Existe algún giro nivel país y comuna predominante para al inscribir actividad o terminar giro?

+ RUBRO Inscripción actividades
Rubro
MULTIPLES RUBROS                                                                              667345
COMERCIO AL POR MAYOR Y AL POR MENOR; REPARACION DE VEHICULOS AUTOMOTORES Y MOTOCICLETAS      605506
TRANSPORTE Y ALMACENAMIENTO                                                                   186430
OTRAS ACTIVIDADES DE SERVICIOS                                                                178707
CONSTRUCCION                                                                                  146859

+ RUBRO Termino de giro
Rubro
COMERCIO AL POR MAYOR Y AL POR MENOR; REPARACION DE VEHICULOS AUTOMOTORES Y MOTOCICLETAS      348130
Valor por Defecto                                                                             306075
OTRAS ACTIVIDADES DE SERVICIOS                                                                144413
TRANSPORTE Y ALMACENAMIENTO                                                                    87033
AGRICULTURA, GANADERIA, SILVICULTURA Y PESCA                                                   67166


A nivel país, los rubros que presentan mayor cantidad corresponden a:
MULTIPLES RUBROS y COMERCIO AL POR MAYOR Y AL POR MENOR, donde los porcentajes de inscripción de actividades son muy superiores al porcentaje de termino de giro.

Se analizo en la RM las siguientes comunas: Las Condes, Lo Barnechea, Santiago, Vitacura, Providencia, La Pintana, Cerro Navia, Lo Espejo, San Ramón, El Bosque.


El rubro COMERCIO AL POR MAYOR Y AL POR MENOR fue el factor común predominante.

Interpretación:
Si bien la creación de empresa es mayor al termino, en el área de comercio resulta interesante plantear la duda si el comercio agrega valor para quienes crean estas empresas debido a que cierran en el periodo 2005-2023 un 44,49% (para el caso de Santiago).


Pregunta 3.2 ¿Existe una mayor incidencia de casos en sectores de mayores o menores ingresos de la RM?
Los datos entregan las cantidades de la Primera Inscripción en comunas de mayores y menores ingresos:
Comuna
Santiago        165834
Las Condes      139359
Providencia     127198
Vitacura         29171
Lo Barnechea     21175
El Bosque        14227
La Pintana       12335
Cerro Navia       9962
San Ramón         7674
Lo Espejo         7316

Respecto al Termino de Giro
Comuna
Santiago        73787
Las Condes      44750
Providencia     45153
Vitacura        10599
Lo Barnechea     6912
El Bosque        9804
La Pintana       7551
Cerro Navia      7689
San Ramón        6020
Lo Espejo        5408


Según los resultados del análisis, si existe una mayor creación de empresas en el sector oriente, principalmente con persona juridica distinta a natural como ocurre en las comunas de menores ingresos. Llamativo es la comuna de San Ramón donde cerca del 78% cierra en el periodo 2005-2023.


Pregunta 3.3 ¿Género presentara correlación con el rubro en primera inscripción y termino de giro?
Se calcula utilizando Chi² y Cramer's V para PI y TG.

Primera Inscripción
Chi² = 44564.76
p-valor = 0.0000
Grados de libertad = 44
Cramer's V = 0.204

Termino de Giro
Chi² = 35855.86
p-valor = 0.0000
Grados de libertad = 42
Cramer's V = 0.287

Hay evidencia estadística fuerte de que la distribución de rubros varía según el género. La magnitud (V=0.287) sugiere que el efecto es moderado, es decir, Género influye en la elección o presencia en ciertos rubros, pero otros factores también juegan un rol muy importante. Muy similar ocurre en primera inscripción.


https://www.sii.cl/sobre_el_sii/estadisticas_inicio_de_actividades.html

NOTAS GENERALES, Primera Inscripción de Actividades

Cifras preliminares, las cuales podrían variar producto de rectificación por parte de los contribuyentes, o bien, por procesos de fiscalización.
Sólo se considera la primera inscripción de una actividad económica hecha por el contribuyente ante el Servicio de Impuestos Internos. Cabe considerar que, aunque un contribuyente puede presentar múltiples nuevas inscripciones y términos de giro durante su ciclo de vida, éstas que no son incluidas en esta estadística.
La categoría del contribuyente se determina según la categoría de las actividades que inscriba al momento de realizar inicio de actividades por primera vez. Si un contribuyente, al efectuar el primer inicio de actividades, inscribe actividades de 1a y 2a categoría, se informa como contribuyente de 1a categoría.
La categoría de las actividades económicas está predefinida. Para mayor información visite el sitio web del SII, sección Registro de Contribuyentes, menú Inicio de Actividades, opción Ayudas.
La región se determina por la dirección vigente ante el Servicio de Impuestos Internos como domicilio / casa matriz al 31/12/2009 para años inferiores o iguales a 2009 y la dirección vigente al 31/12 de cada año para años posteriores.
El rubro económico se determina según las actividades que inscriba al momento de realizar inicio de actividades por primera vez, y no necesariamente coincide con la actividad principal que se utiliza en otras estadísticas disponibles en este sitio. Si un contribuyente inscribe actividades de dos o más rubros distintos, se clasifica bajo la glosa "MULTIPLES RUBROS".
El género se determina mediante información entregada por el Servicio de Registro Civil e Identificación.


NOTAS GENERALES, Términos de Giro Vigentes

Cifras preliminares, las cuales podrían variar producto de rectificación por parte de los contribuyentes, o bien, por procesos de fiscalización.
Se consideran a todos aquellos contribuyentes que presentan término de giro vigente a la fecha de extracción de los datos. Es decir, si un contribuyente volvió a realizar inicio de actividades en forma posterior, no se incluye en esta estadística.
El término de giro corresponde a la comunicación o notificación formal de un contribuyente al SII del término total de su giro comercial, industrial y/o de sus actividades.
La región se determina por la dirección vigente ante el Servicio de Impuestos Internos como domicilio / casa matriz al 31/12/2009 para años inferiores o iguales a 2009 y la dirección vigente al 31/12 de cada año para años posteriores.
El rubro económico se determina por el código de actividad declarado en la Operación Renta correspondiente a cada año, o en su defecto el declarado en la Operación Renta anterior. el cual no necesariamente representa la actividad económica principal del contribuyente. Para el año comercial 2015 y 2016 se replica el rubro informado en el año comercial 2014, en caso de no registrar ninguno en ese año, se informa el rubro declarado para el año correspondiente.
El género se determina mediante información entregada por el Servicio de Registro Civil e Identificación.
En el año 2016 se aplica la Resolución Exenta SII N° 127 del 28 de Diciembre y en el año 2017 se aplican las Resoluciones Exentas SII N°53 del 31 de Mayo y N° 78 del 23 de Agosto, por lo que se produce un aumento en los términos de giro a nivel nacional.