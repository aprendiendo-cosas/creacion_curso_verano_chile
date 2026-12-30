# Conclusiones 2: qué mapa representa cada concepto sistémico

- **Fecha:** 2026-12-30
- **Origen:** respuesta de Claude a partir de los conceptos de `1_el_origen_meadows_conclusiones.md`, traducidos a tipos de representación espacial con terminología SIG.
- **Estado:** las técnicas son habituales en SIG; la asociación entre concepto y mapa, y la matriz que los clasifica, son propuestas propias, sin contrastar con bibliografía.

## Cómo leer este documento

Hay dos formas de ordenar el contenido, y cada una sirve para una cosa:

- **Los cinco bloques dicen qué quiero entender del sistema.** Son preguntas, no categorías: siguen el orden de `1_el_origen_meadows_conclusiones.md` y un mismo concepto puede responder a varias. Por ejemplo, el éxito para el exitoso (bloque 4) es un bucle reforzador (bloque 3) que acaba en problema.
- **La matriz dice qué mapa necesito.** Sus casillas sí son disjuntas, porque clasifica mapas y no conceptos: cada mapa cae en una sola.

Tras los cinco bloques, un apartado propone nueve mapas alternativos que comparan varias fechas.

## ¿Qué mapa necesito? La matriz

Cada mapa se clasifica con dos preguntas: qué espacio y qué tiempo hay que mirar para dar valor a una celda (o a un polígono, o a un nodo).

| Para dar valor a una celda miro… | **1.** Una fecha | **2.** Varias fechas | **3.** Simulación |
|---|---|---|---|
| **A.** Solo esa celda (operación local) | Biomasa, factor limitante | Recuperación tras el fuego, persistencia | Crecimiento con freno en cada celda |
| **B.** Su entorno o su zona (operación focal o zonal) | Shannon, Moran local, variedad por zona | Escalada entre vecinos | Expansión urbana con autómata celular |
| **C.** Otros lugares conectados (operación global o de redes) | Acumulación de flujo, isócronas, cuenca visual | Cambio de la conectividad | Sensibilidad: efecto aguas abajo de cambiar una celda |

Tres reglas evitan las dudas:

1. Si un mapa encaja en dos filas, va a la inferior; si encaja en dos columnas, a la de la derecha.
2. No cuentan las capas de partida (pendiente, NDVI, biomasa), sino lo que se calcula con ellas. Una capa de partida cartografiada tal cual va en la fila A.
3. Una tasa anual cuenta como una fecha: resume un solo periodo.

**Un concepto puede tener mapas en varias casillas.** Un retardo puede ser una isócrona (C1) o los años desde el último incendio (A2).

![Doce mapas de un mismo territorio simulado, cada uno con un concepto sistémico y la operación SIG que lo representa](2_puentes_sistemas_espacio_conclusiones_2/doce_mapas_sig.svg)

Doce conceptos sobre el mismo territorio inventado. Figura propia, calculada con datos simulados.

En las tablas que siguen, la columna «Casilla» sitúa en la matriz el mapa principal de cada concepto. Los otros mapas posibles pueden caer en otra.

## 1. ¿Cómo está organizado el sistema?

| Concepto | Mapa principal | Casilla | Cómo se obtiene | Otros mapas posibles |
|---|---|---|---|---|
| Elementos | Mapa categórico de coberturas | A1 | Clasificación supervisada | Segmentación en objetos; capas de puntos, líneas y polígonos |
| Diversidad | Índice de Shannon | B1 | Estadística focal | Riqueza de especies por cuadrícula; textura de la imagen |
| Relaciones | Grafo espacial | C1 | Nodos, enlaces y matriz origen-destino | Líneas de deseo; coeficientes locales de regresión (GWR) |
| Jerarquía física | Cuencas y subcuencas anidadas | C1 | Delimitación por puntos de desagüe | Segmentación multiescala |
| Jerarquía funcional | Fuentes y sumideros | C1 | Saldo entre entradas y salidas por unidad | Orden de Strahler de la red fluvial |
| Jerarquía de control | Superposición de competencias | A1 | Intersección de polígonos y recuento | Áreas de servicio; polígonos de Thiessen |
| Casi descomponibilidad | Regiones funcionales | C1 | Detección de comunidades en el grafo | Rango del semivariograma |
| Propósito | Persistencia | A2 | Frecuencia de cada clase en una serie temporal | Tabulación cruzada entre lo planificado y lo ocurrido |

## 2. ¿Qué emerge de esa organización y qué consecuencias tiene?

Las tres primeras filas son propiedades emergentes. Las demás son consecuencias para quien estudia o gestiona el sistema.

| Concepto | Mapa principal | Casilla | Cómo se obtiene | Otros mapas posibles |
|---|---|---|---|---|
| Resiliencia | Tiempo de recuperación | A2 | Tendencia del NDVI por píxel tras la perturbación | Distancia a la mancha intacta; rutas alternativas con teoría de circuitos |
| Adaptabilidad | Bivariado: cambio de cubierta y cambio de función | A2 | Cruce de dos rásteres de cambio | Desplazamiento del centro medio de una especie |
| Autoorganización | Agrupamientos (Moran local) | B1 | Autocorrelación espacial | Métricas de paisaje; comparación con un mapa al azar |
| No linealidad | Distancia al umbral | A1 | Valor menos umbral, reclasificado | Detección de bordes abruptos |
| Retardos | Isócronas | C1 | Coste acumulado sobre la fricción | Tiempo de flujo hasta el cauce; años desde el último incendio |
| Límites | Factor limitante | A1 | Qué capa tiene el mínimo en cada celda | Carga dividida por capacidad; máscara de suelo disponible |
| Racionalidad limitada | Cuenca visual frente a zona afectada | C1 | Visibilidad cruzada con la zona aguas abajo | Varianza del kriging: un mapa de lo que no sabemos |

**Fricción y retardo no son lo mismo.** La fricción es la resistencia de cada celda. El retardo es el **coste acumulado**, mejor en minutos.

## 3. ¿Qué se acumula, qué se mueve y qué se realimenta?

Es el lenguaje de los *stocks*, los flujos y los bucles. Sirve para cuantificar lo que describen los otros bloques.

| Concepto | Mapa principal | Casilla | Cómo se obtiene | Otros mapas posibles |
|---|---|---|---|---|
| *Stock* | Superficie continua: biomasa, suelo, carbono | A1 | Teledetección o interpolación | Mapa dasimétrico de población |
| Flujo local | Tasa: productividad, erosión | A1 | Modelo por celda, por unidad de tiempo | Diferencia entre fechas, que solo da el **saldo** |
| Flujo entre lugares | Acumulación de flujo | C1 | Dirección de flujo sobre el modelo de elevaciones | Campo de vectores; corredores de mínimo coste |
| Bucle reforzador | Expansión desde lo ya ocupado | B3 | Autómata celular | Bivariado: estado inicial y cambio posterior |
| Bucle compensador | Freno donde ya hay mucho | A3 | Álgebra de mapas iterativa | Densidad frente a crecimiento |

🧱 **Un bucle nunca cabe en una sola capa.** Hacen falta varias fechas o una simulación.

## 4. ¿Por qué falla?

Las tres primeras filas son modos de fallo de las jerarquías; las demás, las ocho trampas. Las trampas no son conceptos simples, sino combinaciones de varios: cada mapa es un diagnóstico, y a menudo hace falta más de uno.

| Concepto | Mapa que lo delata | Casilla |
|---|---|---|
| Suboptimización | Diferencia entre priorizar por municipio y priorizar toda la región | B1 |
| Exceso de control | Variedad ambiental dentro de cada polígono con una sola norma (estadística zonal) | B1 |
| Fallo de comunicación | Valor de la celda menos la media de su zona: lo que el nivel superior no ve | B1 |
| Resistencia a las políticas | Zonas con normas contradictorias superpuestas | A1 |
| Tragedia de los comunes | Densidad kernel de usuarios sobre un recurso compartido | B1 |
| Deriva hacia el bajo rendimiento | Dos mapas de cambio: respecto al año anterior y respecto a una referencia fija | A2 |
| Escalada | Moran bivariado: mi cambio y el cambio previo de mis vecinos | B2 |
| Éxito para el exitoso | Puntos calientes de inversión que coinciden con los de riqueza previa | B2 |
| Desplazar la carga | Líneas entre el lugar donde se actúa y el origen del problema | C1 |
| Burlar las reglas | Anillos (*buffers*) a ambos lados del límite protegido y densidad de edificios en cada uno | B1 |
| Objetivo equivocado | Bivariado: NDVI alto y diversidad baja | A1 |

## 5. ¿Dónde conviene intervenir?

Son los cuatro niveles de puntos de palanca, de menor a mayor eficacia.

| Nivel | Mapa | Casilla |
|---|---|---|
| Parámetros y estructura | Sensibilidad: cambiar cada celda y medir el efecto total | C3 |
| Bucles | Cuellos de botella y barreras en la red de conectividad | C1 |
| Diseño | Rezonificación (B1); localización óptima de estaciones de medida (C1) | B1 y C1 |
| Intención | Desviación típica entre los mapas de prioridad de distintos actores: **dónde no están de acuerdo** | A1 |

En el territorio simulado, el 10 % de las celdas concentra el 57 % del efecto de revegetar. Eso es un punto de palanca hecho mapa.

## ¿Y si miro varias fechas? Nueve mapas alternativos

Muchos conceptos hablan de cambio, y una sola fecha enseña dónde podría darse un problema, no si está ocurriendo. En estos nueve casos, un mapa de varias fechas representa mejor el concepto que el mapa principal de las tablas anteriores.

![Nueve mapas de un mismo territorio simulado, cada uno con un concepto, un fallo o una trampa que solo se ve al comparar varias fechas](2_puentes_sistemas_espacio_conclusiones_2/nueve_mapas_varias_fechas.svg)

Mismo territorio inventado que en la figura anterior. Figura propia. Los procesos están programados para que aparezca cada concepto: enseñan cómo se vería el mapa, no prueban que ocurra.

| Concepto | Mapa de varias fechas | Casilla | Fechas | Qué se ve en la figura |
|---|---|---|---|---|
| No linealidad | Punto de ruptura: año y magnitud del salto en la serie de cada píxel | A2 | Serie larga | La presión sube poco a poco e igual en todas partes, pero cada píxel salta en un año distinto |
| Autoorganización | Puntos calientes emergentes: agrupamientos que aparecen, crecen o se deshacen | B2 | Serie | De un ruido al azar salen manchas y bandas, que crecen desde un núcleo estable |
| Suboptimización | Bivariado: el municipio mejora y su cuenca empeora | B2 | 2 | Dos municipios captan agua y mejoran; en el caso más claro, el resto de la cuenca pierde más del doble de lo que gana el municipio |
| Exceso de control | Variedad ambiental perdida en cada polígono desde que se aplica la norma | B2 | 2 | Las normas más estrictas borran más de la mitad de la variedad; sin norma apenas cambia |
| Resistencia a las políticas | Bivariado: mucho esfuerzo acumulado, ningún cambio | A2 | Serie | El 10 % de las celdas recibe el 92 % de las actuaciones y no mejora |
| Tragedia de los comunes | Bivariado: suben los usuarios y baja el recurso | B2 | Serie | El recurso cae en el centro de cada zona de uso y aún aguanta en los bordes |
| Desplazar la carga | Actuaciones repetidas en un lugar, unidas a un origen que no cambia | C2 | Serie | Se draga una y otra vez en cinco tramos del río; las laderas que producen el sedimento siguen igual |
| Burlar las reglas | Edificios nuevos por anillos, antes y después de la norma | B2 | 2 | Por cada 100 celdas, los edificios nuevos bajan de 12 a 1 en el borde interior y suben de 11 a 18 justo fuera |
| Objetivo equivocado | Bivariado: sube el NDVI y baja la diversidad | A2 | 2 | El NDVI medio sube de 0,44 a 0,72; en un tercio del territorio, a costa de la diversidad |

**Tres precauciones al comparar fechas:**

- **El error se acumula.** Dos mapas de coberturas con un 85 % de acierto dan bien ambas fechas en torno al 72 % de las celdas, si sus errores son independientes.
- **Antes y después no prueba la causa.** En «burlar las reglas» y «exceso de control» hace falta una zona parecida sin norma con la que comparar.
- **Un salto no siempre es un umbral.** Una tala también produce una ruptura: hay que cruzarla con la serie de la posible causa.

**Tres defectos de estos mapas:**

- **Suboptimización:** falta dibujar el límite de la cuenca. Se ve quién gana, pero no a quién perjudica.
- **Desplazar la carga:** faltan las líneas que unen el origen con el dragado.
- **Objetivo equivocado:** engaña al principio. Las primeras plantaciones suben la diversidad, porque añaden una cubierta nueva; baja cuando se juntan.

## Los tres más prometedores

1. **Varianza del kriging:** cartografía la ignorancia.
2. **Factor limitante:** no dice cuánto hay, sino qué falta.
3. **Desacuerdo entre actores:** mete la dimensión social sin inventarse un índice.

## Lo más débil

- **Propósito, intención y trampas:** el mapa da indicios, no pruebas.
- **Falta tiempo:** 27 de los 36 mapas principales usan una sola fecha, aunque casi todos los conceptos hablan de cambio. Ninguno ocupa la casilla C2 (lugares conectados en varias fechas). Con los nueve mapas alternativos, los de una sola fecha bajarían a 18 y «desplazar la carga» ocuparía C2.
- **La escala manda:** cambiar el tamaño de celda o de ventana cambia el resultado, sobre todo en diversidad y agrupamientos.
- **La asociación entre concepto y mapa, y la propia matriz, son propuestas propias.** Falta contrastarlas con bibliografía.
