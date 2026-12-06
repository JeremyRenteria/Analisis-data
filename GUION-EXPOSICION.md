# Guion de exposición · TechNova: crecer con los datos que ya tenemos

> Enfoque: **minería de datos e inteligencia de negocios**. No se explica sintaxis ni se
> lee el notebook: se cuenta qué pregunta de negocio se respondió, con qué método, qué se
> encontró y qué decisión habilita.
>
> Duración sugerida: **18 a 20 minutos**. Cada bloque trae lo que se **dice** (🗣️) y lo
> que se **muestra** (🖥️). La presentación final (`TechNova_Presentacion_Final.pptx`)
> tiene **12 diapositivas**; el notebook es el respaldo técnico.

---

## Índice

1. [Qué es el proyecto](#1-qué-es-el-proyecto-1-min)
2. [El problema de negocio que resuelve](#2-el-problema-de-negocio-que-resuelve-1-min)
3. [Cómo funciona: el recorrido de las siete preguntas](#3-cómo-funciona-el-recorrido-de-las-siete-preguntas-9-min)
4. [Qué tipo de análisis es](#4-qué-tipo-de-análisis-es-2-min)
5. [Los datos y la metodología](#5-los-datos-y-la-metodología-3-min)
6. [Decisiones de rigor que sostienen el trabajo](#6-decisiones-de-rigor-que-sostienen-el-trabajo-2-min)
7. [El notebook como sistema de trabajo](#7-el-notebook-como-sistema-de-trabajo-1-min)
8. [Cierre](#8-cierre-1-min)
9. [Preguntas que pueden hacer](#9-preguntas-que-pueden-hacer)
10. [Chuleta rápida](#chuleta-rápida-para-tener-a-mano)
11. [Mapa de diapositivas](#mapa-de-diapositivas)

---

## 1. Qué es el proyecto (1 min)

🗣️ **Decir:**

> "Este es el trabajo final de **Minería de Datos e Inteligencia de
> Negocios** para **TechNova**, una tienda de tecnología que opera en **diez ciudades
> de Colombia**.
>
> Se trabajó con **2.000.000 de transacciones** de tres años, **299.644 clientes** y
> **18 columnas**. Sobre esa base se respondieron **siete preguntas de negocio**, cada una
> con un método distinto.
>
> Las seis primeras son de diagnóstico: segmentos de clientes, productos que se compran
> juntos, perfil de alto valor, crecimiento por ciudad, rentabilidad por categoría y
> comportamiento por estrato. La séptima es la de decisión: un **scorecard** que integra
> todo para decir **en qué ciudad invertir**.
>
> El entregable no es solo un notebook: es un análisis reproducible que termina en un
> **plan de seis meses**."

🖥️ **Mostrar:** diapositiva 1 (portada) y diapositiva 2 (mapa de las siete preguntas).
No leer las tarjetas: recorrerlas con la mano y detenerse en la idea de que la séptima
integra las anteriores.

### Las siete preguntas, de un vistazo

| # | Pregunta de negocio | Método | Hallazgo en una línea |
| --- | --- | --- | --- |
| **1** | ¿Quiénes son los clientes más valiosos? | K-Means sobre RFM | Cuatro segmentos; los Premium son el 17,1% de los clientes y el 30,5% del valor. |
| **2** | ¿Qué productos se compran juntos? | Apriori | 105 reglas; lift máximo 1,13; la más accionable tiene 34,4% de confidence. |
| **3** | ¿Qué perfil compra alto valor? | Árbol de decisión | No existe perfil de cliente; la categoría explica el 96,4% de la importancia. |
| **4** | ¿Qué ciudades tienen potencial? | CAGR y tramos anuales | Mercado plano; Manizales +0,43% y Santa Marta -2,80% en 2024. |
| **5** | ¿Qué categorías dejan más plata? | Matriz rentabilidad-rotación | Laptops deja $178,3 mil millones; Accesorios tiene 55% de margen pero deja $24,2 mil millones. |
| **6** | ¿El estrato cambia el comportamiento? | Bivariado + chi cuadrado | No; el ticket varía 0,54% y p = 0,6127. |
| **7** | ¿En qué ciudad invertir? | Scorecard BI | Bogotá gana con 69,84 sobre 100 y gana en los cuatro escenarios de pesos. |

---

## 2. El problema de negocio que resuelve (1 min)

🗣️ **Decir:**

> "TechNova tiene datos, pero no tiene una respuesta clara a una pregunta de inversión:
> **¿dónde crecer y cómo?**
>
> El problema no es la falta de datos. Es que los datos están repartidos en millones de
> filas y no dicen nada por sí solos. El análisis convierte esa materia prima en tres
> decisiones concretas: **a quién cuidar, qué vender junto y dónde invertir**.
>
> Y hay un segundo problema, más sutil: **la intuición comercial puede producir
> conclusiones falsas**. La creencia típica es que el estrato, la edad o la tarjeta de
> crédito predicen el valor de una compra. En estos datos, no. Eso también es parte del
> hallazgo.
>
> El análisis no termina en un gráfico: termina en un plan de acción."

🖥️ **Mostrar:** diapositiva 3. Señalar las cuatro cifras:

| Cifra | Valor | Lectura |
| --- | --- | --- |
| Facturación | **$3,54 billones** en tres años | Es un negocio grande, pero concentrado. |
| Concentración geográfica | **64,9%** en Bogotá, Medellín y Cali | Tres ciudades explican casi dos tercios. |
| Concentración por categoría | **67,7%** en Smartphones y Laptops | Dos categorías sostienen la facturación. |
| Crecimiento | **0,03% anual** (0,035% exacto) | El mercado está plano. |

> "Deténgase en la tarjeta de la derecha: el dataset es **sintético**. Decirlo de entrada
> es la diferencia entre un análisis honesto y uno que inventa patrones."

---

## 3. Cómo funciona: el recorrido de las siete preguntas (9 min)

🗣️ **Decir:**

> "El análisis está armado como un embudo. Primero, seis preguntas de diagnóstico, cada
> una con su método. Al final, una pregunta de decisión que integra las anteriores. La
> lógica es: **entender antes de recomendar**."

### 3.1 Pregunta 1: ¿Quiénes son los clientes más valiosos? (1,5 min)

**Método:** K-Means sobre RFM.

🗣️ **Decir:**

> "RFM resume a cada cliente en tres números: **Recency** (días desde la última compra),
> **Frequency** (cuántas veces compró) y **Monetary** (cuánto gastó). K-Means agrupa a
> los clientes que se parecen en esas tres dimensiones.
>
> Antes de agrupar se normalizó con `StandardScaler`, porque Monetary está en millones y
> Frequency en unidades. Sin eso, la distancia quedaría dominada por el gasto y las otras
> dos variables no contarían.
>
> Se eligió **K = 4** con el método del codo, y se justificó con números: la inercia cae
> **30,2%** al pasar de 2 a 3 grupos, **19,8%** de 3 a 4 y solo **14,1%** de 4 a 5. Ahí se
> aplana.
>
> Un detalle importante: las etiquetas no se pusieron a mano. El número que K-Means le da
> a cada cluster es arbitrario. El código identifica primero el grupo de mayor Recency
> (En Riesgo) y ordena los otros tres por gasto. Así, la etiqueta siempre corresponde al
> comportamiento real, aunque cambie la semilla o los datos."

| Segmento | Clientes | % clientes | Recency | Frequency | Gasto promedio | % del valor |
| --- | --- | --- | --- | --- | --- | --- |
| **Premium** | 51.313 | 17,1% | 94 días | 10,4 | $21,0 M | 30,5% |
| **Frecuentes** | 115.421 | 38,5% | 115 días | 7,5 | $13,1 M | 42,9% |
| **Ocasionales** | 92.255 | 30,8% | 124 días | 4,7 | $7,0 M | 18,2% |
| **En Riesgo** | 40.655 | 13,6% | 479 días | 4,3 | $7,4 M | 8,5% |

> "El hallazgo central es de concentración: **17,1% de los clientes genera 30,5% del
> valor**. Y el grupo En Riesgo lleva **479 días** sin comprar: más de un año."

| Segmento | Acción | Objetivo |
| --- | --- | --- |
| **Premium** | Preventa de lanzamientos, garantía extendida y asesor asignado. | Retener, no vender más. |
| **Frecuentes** | Venta cruzada con las reglas de la P2 y meta de 7,5 a 9 compras. | Crecimiento. |
| **Ocasionales** | Productos de entrada, sin descuento profundo. | Medir si suben de segmento. |
| **En Riesgo** | Dos intentos de reactivación con plazo corto; si no responden, salen de la base activa. | No gastar en quien ya se fue. |

🖥️ **Mostrar:** diapositivas 4 y 5. En la 4, señalar las barras: **gris = cuánta gente**,
**azul = cuánto valor**. En la 5, recorrer las cuatro filas y detenerse en el criterio de
presupuesto.

---

### 3.2 Pregunta 2: ¿Qué productos se compran juntos? (1,5 min)

**Método:** reglas de asociación con Apriori.

🗣️ **Decir:**

> "Para asociar productos no se muestrearon filas sueltas: se muestrearon **30.000 clientes
> completos**, unas 200.000 transacciones. Si se tomaran filas al azar, cada canasta
> tendría un solo producto y no habría nada que asociar.
>
> Se construyó una matriz de 30.000 clientes por 35 productos, con True/False. Apriori
> busca combinaciones presentes en al menos **1,5%** de los clientes y genera reglas.
>
> Las tres métricas: **support** es qué porcentaje compró la combinación; **confidence**
> es, de los que compraron A, qué porcentaje compró B; **lift** es cuánto más probable es
> la combinación frente al azar. Lift 1 significa que no hay relación.
>
> Se encontraron **105 reglas**. La más accionable no es la de mayor lift, sino la de mayor
> confidence: **34,4%** de quienes tienen el VivoBook 15 y el Galaxy A54 compran el iPhone
> 15. Uno de cada tres.
>
> Y aquí hay una decisión metodológica que hay que declarar: el enunciado pedía
> `lift >= 1,2`, pero el lift máximo de este dataset es **1,1284**. Con ese umbral el
> resultado era cero reglas. Se bajó el umbral a **1,05** y se dejó escrito.
> Se prefirió responder con asociaciones débiles y decirlo, a entregar la pregunta vacía."

| Regla | Métrica | Acción |
| --- | --- | --- |
| **HP Victus 15 → Dell Inspiron 15 + Galaxy A54** | lift **1,13** (el más alto) | Combo "Kit productividad" con 8 a 10% de descuento y sugerencia en el carrito. |
| **VivoBook 15 + Galaxy A54 → iPhone 15** | confidence **34,4%** | Campaña en el CRM con financiación a 12 cuotas. La más accionable. |
| **Hisense 50 4K → Galaxy Buds2** | confidence **18,9%**, lift 1,10 | Exhibición "Completa tu sala" con 15% en audífonos el mismo día. |

> "La lección: el **lift** dice si la relación es real; la **confidence** dice si vale la
> pena operarla."

🖥️ **Mostrar:** diapositiva 6. Detenerse en la **franja naranja** del lift: es la parte
donde se explica por qué se bajó el umbral.

---

### 3.3 Pregunta 3: ¿Qué perfil de cliente hace compras de alto valor? (2 min)

**Método:** árbol de decisión.

🗣️ **Decir:**

> "Esta es la diapositiva más importante. Se definió 'alto valor' como una compra por
> encima del **cuartil 75**, que son **$2.720.000**. Por construcción, el 25% de las
> compras son de alto valor.
>
> Se entrenaron dos modelos. El **Modelo A** usa solo variables del cliente: estrato, edad,
> ciudad, método de pago, forma de pago, garantía y género. Responde la pregunta tal como
> está escrita. Da **57,32%** de accuracy. El **Modelo B** agrega la categoría del producto
> y el descuento: sube a **68,56%**, y la categoría se lleva el **96,4%** de la
> importancia.
>
> Pero lo importante no es el número: es la verificación. Se revisó qué porcentaje de
> compras de alto valor hay en cada grupo. Por estrato: **25% en los seis estratos**, del
> 1 al 6. Por forma de pago: entre 24,5% y 25,2%. Por garantía: entre 24,7% y 25,1%. Una
> línea plana.
>
> Por categoría, en cambio, va de **0% a 51%**: Laptops 51%, Smartphones y TV 40%, Gaming
> 18%, Accesorios, Audio y Tablets 0%.
>
> La conclusión es incómoda pero clara: **en este dataset no existe un perfil de cliente
> de alto valor. Lo que determina el valor de una compra no es quién compra, sino qué se
> compra.**"

| Variable | % de compras de alto valor | Diferencia |
| --- | --- | --- |
| Estrato (1 a 6) | 24,8% a 25,3% | 0,5 puntos |
| Forma de pago (contado a 24 cuotas) | 24,5% a 25,2% | 0,7 puntos |
| Garantía (6 a 36 meses) | 24,7% a 25,1% | 0,4 puntos |
| **Categoría del producto** | **0% a 51%** | **51 puntos** |

> "Y una advertencia técnica: no se incluyó `precio_unitario_cop` porque `total_cop` se
> calcula a partir de él. Sería **fuga de información**: el modelo acertaría casi el 100%
> sin explicar nada. Tampoco se incluyó el nombre del producto, que determina el precio."

> "La lección metodológica: un árbol siempre entrega una lista de importancias, incluso
> cuando lo que tiene es ruido. Verificarlo con una tabla simple fue lo que permitió
> detectar el error de la primera versión."

🖥️ **Mostrar:** diapositiva 7. Señalar la **línea plana** de la izquierda (estrato) y la
**dispersión** de la derecha (categoría). No suavizar la conclusión: no hay perfil.

---

### 3.4 Pregunta 4: ¿Cuáles son las ciudades con mayor potencial? (1 min)

**Método:** CAGR y crecimiento por tramos.

🗣️ **Decir:**

> "El CAGR es la tasa de crecimiento anual compuesto:
>
> `CAGR = ((ventas_2024 / ventas_2022) ** (1/2) - 1) * 100`.
>
> El exponente es 1/2 porque hay dos saltos: de 2022 a 2023 y de 2023 a 2024.
>
> El rango completo va de **-1,10% a +0,43%** anual, y la empresa entera crece **0,035%**.
> En términos prácticos, el mercado está plano. Decirlo así es importante: si se habla de
> 'la ciudad que más crece' cuando el crecimiento es de cuatro décimas, se le promete a la
> gerencia un dinamismo que no existe.
>
> El CAGR solo compara el primer año con el último, así que una ciudad que cae y rebota se
> ve igual que una que crece parejo. Por eso se separaron los dos tramos. Solo **tres
> ciudades crecen en ambos**: Manizales, Medellín y Cartagena.
>
> Manizales es la de mayor CAGR (**+0,43%**), pero es el mercado más pequeño. Bogotá
> (**+0,14%**) es un rebote: cayó en 2023 y se recuperó en 2024. Y Santa Marta es la
> alerta: **-2,80% solo en 2024**."

| Ciudad | CAGR 2022-2024 | Patrón | Lectura |
| --- | --- | --- | --- |
| **Manizales** | +0,43% | Crece en ambos tramos | Único crecimiento sostenido; mercado pequeño. |
| **Bogotá** | +0,14% | Cae en 2023, rebota en 2024 | El CAGR positivo es un rebote, no una tendencia. |
| **Barranquilla** | +0,13% | Cae y rebota | Mismo patrón que Bogotá. |
| **Santa Marta** | -1,10% | Crece en 2023, cae en 2024 | Alerta reciente: -2,80% en 2024. |
| **Bucaramanga** | -0,49% | Cae fuerte y rebota poco | No recupera el nivel inicial. |

> "Con un mercado plano, el potencial no está en 'dónde crece más' sino en dónde hay masa
> crítica para capturar participación. Por eso la decisión final no se toma solo con el
> CAGR."

🖥️ **Mostrar:** diapositiva 8.

---

### 3.5 Pregunta 5: ¿Qué categorías dejan más plata? (1 min)

**Método:** matriz de rentabilidad por rotación.

🗣️ **Decir:**

> "Aquí hay que separar tres cosas que se confunden: **rotación** es cuántas veces se
> vende; **margen** es el porcentaje que queda por peso vendido; **ganancia** es ventas
> por margen, y es lo único que se puede llevar al banco.
>
> Se aplicaron los márgenes que dio el enunciado y se ordenó por ganancia. Laptops deja
> **$178,3 mil millones** con apenas 15% de margen, por volumen. Smartphones deja
> **$144,8 mil millones** con 12%. Juntas son el **60% de la ganancia**.
>
> El dato que sorprende: **Accesorios tiene el mejor margen del catálogo (55%)** y queda
> de último en ganancia, con **$24,2 mil millones**, porque su ticket es de $147 mil
> contra $3,3 millones de una laptop. **Margen alto no es lo mismo que ganancia alta.**
>
> En la matriz, las estrellas son Accesorios y Audio; la categoría perro es TV y Video.
> Pero la conclusión práctica no es 'empujar lo de mayor margen': es usar los accesorios
> como complemento en el combo, donde su margen se monta sobre una venta que ya estaba
> hecha."

| Categoría | Ventas | Margen | Ganancia estimada | % de la ganancia |
| --- | --- | --- | --- | --- |
| **Laptops** | $1,19 billones | 15% | **$178,3 mil millones** | 33,1% |
| **Smartphones** | $1,21 billones | 12% | **$144,8 mil millones** | 26,9% |
| **Gaming** | $315 mil millones | 18% | $56,8 mil millones | 10,6% |
| **Audio** | $241 mil millones | 22% | $53,0 mil millones | 9,9% |
| **TV y Video** | $372 mil millones | 14% | $52,1 mil millones | 9,7% |
| **Tablets** | $169 mil millones | 17% | $28,8 mil millones | 5,4% |
| **Accesorios** | $44 mil millones | **55%** | $24,2 mil millones | 4,5% |

🖥️ **Mostrar:** diapositiva 9. Señalar la burbuja de **Accesorios** (margen alto, ventas
pequeñas) y la de **Laptops** (margen bajo, ventas grandes).

---

### 3.6 Pregunta 6: ¿El estrato cambia el comportamiento de compra? (1 min)

**Método:** análisis bivariado + prueba chi cuadrado.

🗣️ **Decir:**

> "La expectativa es que a mayor estrato, mayor ticket. En estos datos no pasa.
>
> Tres evidencias. Primera: el estrato 1 gasta **$1.770.834** por compra y el estrato 6
> gasta **$1.761.639**, es decir, el más alto gasta menos. El rango completo entre los seis
> estratos es de **0,54%**, y la mediana es idéntica: $1.200.000 en todos.
>
> Segunda: el método de pago dominante es el mismo. **Efectivo domina en los seis** (25%) y
> **PSE es el menos usado en los seis** (5%). La tarjeta de crédito está en 19,86% en el
> estrato 1 y 19,99% en el 6: prácticamente igual.
>
> Tercera: el mix de categorías es idéntico. Smartphones es la más comprada en los seis,
> entre 27,89% y 28,04%.
>
> Se agregó una prueba **chi cuadrado** que no pedía el enunciado: estrato contra método de
> pago da **p = 0,6127**; estrato contra categoría da **p = 0,0768**. Ambos por encima de
> 0,05: no hay evidencia de relación. Y con 2 millones de registros, la prueba detecta
> hasta diferencias mínimas; que ni así salga significativa es la confirmación más fuerte.
>
> Lo único que cambia es el volumen: el estrato 3 es el 28% de las transacciones y el 6
> solo el 6%, pero eso refleja cuánta gente hay en cada estrato, no una forma distinta de
> comprar. **Segmentar por estrato sería gastar presupuesto sin retorno.**"

| Evidencia | Dato | Lectura |
| --- | --- | --- |
| **Ticket promedio** | Estrato 1: $1.770.834; estrato 6: $1.761.639; rango 0,54% | No sube con el estrato. |
| **Método de pago** | Efectivo 25% en todos; PSE 5% en todos | Mismo orden en los seis. |
| **Mix de categorías** | Smartphones 27,89% a 28,04% | Prácticamente idéntico. |
| **Chi cuadrado** | p = 0,6127 (pago); p = 0,0768 (categoría) | Sin relación estadística. |

🖥️ **Mostrar:** diapositiva 10.

---

### 3.7 Pregunta 7: ¿En qué ciudad invertir? (1,5 min)

**Método:** scorecard BI multidimensional.

🗣️ **Decir:**

> "La séptima pregunta integra todo. Un scorecard de cinco dimensiones, cada una
> normalizada de 0 a 100 y ponderada:
>
> - Crecimiento CAGR: **25%**.
> - Tamaño de mercado (ventas 2024): **20%**.
> - Penetración de estratos 5 y 6: **20%**.
> - Rentabilidad estimada: **20%**.
> - Ticket promedio: **15%**.
>
> La normalización es min-max: `(valor - mínimo) / (máximo - mínimo) * 100`. Así, 100 es
> la mejor ciudad en esa dimensión y 0 la peor.
>
> **Bogotá gana con 69,84 sobre 100**, casi 20 puntos por encima de Medellín (50,64).
> Gana en mercado y rentabilidad con 100 sobre 100; su punto débil es el ticket.
>
> Y aquí está el aporte que se agregó: un **análisis de sensibilidad**. Se probaron cuatro
> combinaciones de pesos distintas —la del enunciado, una que prioriza tamaño, una que
> prioriza crecimiento y una con pesos iguales— y Bogotá gana en las cuatro. La
> recomendación no depende de cómo se eligió ponderar, que es la crítica habitual a un
> scorecard.
>
> El plan de seis meses: inventario de Laptops y Smartphones en los meses 1-2;
> fidelización de Premium en 2-3; combos de venta cruzada en 3-4; reactivación de los
> 40.655 clientes en riesgo en 4-6."

| Dimensión | Peso | De dónde sale | Score de Bogotá |
| --- | --- | --- | --- |
| Crecimiento CAGR | 25% | P4 | 81,4 |
| Tamaño de mercado | 20% | EDA (ventas 2024) | 100 |
| Penetración estratos 5-6 | 20% | P6 | 45,4 |
| Rentabilidad estimada | 20% | P5 | 100 |
| Ticket promedio | 15% | EDA | 2,8 |

> "El indicador de éxito no puede ser el crecimiento de la venta total, porque el mercado
> está plano. Tiene que ser la **participación de mercado** y la **migración de clientes
> entre segmentos**."

🖥️ **Mostrar:** diapositiva 11 (scorecard) y diapositiva 12 (plan). En la 11, señalar el
radar: Bogotá llena mercado y rentabilidad, y se queda corta en ticket. En la 12, recorrer
los cuatro bloques en orden.

---

## 4. Qué tipo de análisis es (2 min)

🗣️ **Decir:**

> "Una pregunta frecuente es qué tipo de análisis es. No es solo un dashboard, ni solo
> machine learning, ni un ejercicio de Excel. Es **analítica en cuatro niveles**, y cada
> pregunta se resolvió con el nivel que le correspondía."

| Nivel | Pregunta que responde | Técnicas del trabajo | Entregable |
| --- | --- | --- | --- |
| **Descriptivo** | ¿Qué pasó? | EDA, ventas por ciudad, categoría y tiempo. | Radiografía del negocio. |
| **Diagnóstico** | ¿Por qué pasó? | RFM + K-Means, Apriori, bivariado + chi cuadrado. | Segmentos, asociaciones y diferencias. |
| **Predictivo** | ¿Quién compra alto valor? | Árbol de decisión. | Perfil de alto valor (o ausencia de perfil). |
| **Prescriptivo** | ¿Qué hacer? | Scorecard + análisis de sensibilidad. | Recomendación de inversión y plan. |

> "La lógica es: **la pregunta manda, no la herramienta**. No se usa un modelo porque esté
> de moda; se usa el método que puede responder la pregunta y, cuando el método no
> encuentra señal, se dice."

### Por qué es analítica de negocio y no otra cosa

| Enfoque | ¿Se usa? | Por qué |
| --- | --- | --- |
| **Dashboard descriptivo** | ➖ Parcial | Hay visualizaciones, pero el trabajo no se queda en mostrar cifras: modela y decide. |
| **Machine learning sin criterio** | ❌ No | El árbol da 57,32% y se reporta; no se infla el resultado ni se esconde la falta de señal. |
| **Excel / tablero manual** | ❌ No | 2 millones de filas, 90 celdas, semilla fija y validación automática: no es reproducible a mano. |
| **Analítica de negocio completa** | ✅ **Sí** | Descriptivo + diagnóstico + predictivo + prescriptivo, con conclusiones trazables al código. |

> 💡 **Frase para cerrar el bloque:** "No es un trabajo de herramientas: es un trabajo de
> decisiones. La técnica es el medio; la pregunta de negocio es el punto de partida y la
> acción es el punto de llegada."

---

## 5. Los datos y la metodología (3 min)

### 5.1 El dataset y el EDA

🗣️ **Decir:**

> "El dataset tiene **2.000.000 de transacciones**, **299.644 clientes**, **10 ciudades**,
> **18 columnas** y cubre de enero de 2022 a diciembre de 2024. Está limpio: **cero nulos
> y cero duplicados**. Eso no es lo habitual en datos reales; se explica porque el archivo
> es sintético.
>
> El EDA muestra un negocio concentrado: **$3,54 billones** facturados; Bogotá, Medellín y
> Cali son el **64,9%**; Smartphones y Laptops son el **67,7%**; y las ventas anuales son
> casi idénticas: $1,1797 billones en 2022, $1,1775 en 2023 y $1,1806 en 2024. La serie
> mensual no tiene la estacionalidad de fin de año de una tienda real. Es la primera señal
> de que el dataset es sintético, y se dice de entrada."

| Indicador | Valor |
| --- | --- |
| Transacciones | 2.000.000 |
| Clientes | 299.644 |
| Ciudades | 10 |
| Columnas | 18 |
| Periodo | 2022-2024 |
| Nulos / duplicados | 0 / 0 |
| Facturación | $3,54 billones |
| Concentración geográfica | 64,9% en 3 ciudades |
| Concentración por categoría | 67,7% en 2 categorías |
| Crecimiento anual | 0,03% (0,035% exacto) |

### 5.2 Los métodos, en una línea cada uno

| Método | Qué hace | Dónde se usa |
| --- | --- | --- |
| **K-Means sobre RFM** | Agrupa clientes por recencia, frecuencia y gasto. | P1 |
| **Apriori** | Encuentra combinaciones frecuentes y reglas "si A, entonces B". | P2 |
| **Árbol de decisión** | Parte los datos con preguntas sí/no; es un modelo de caja blanca. | P3 |
| **CAGR** | Mide el crecimiento anual compuesto entre dos fechas. | P4 |
| **Matriz rentabilidad-rotación** | Cruza margen con volumen y tamaño de venta. | P5 |
| **Chi cuadrado** | Prueba si dos variables categóricas están relacionadas. | P6 |
| **Scorecard min-max** | Normaliza y pondera cinco dimensiones. | P7 |

**Las fórmulas que conviene tener a mano:**

```text
CAGR (%) = ((ventas_final / ventas_inicial) ** (1 / número_de_años) - 1) * 100

score = (valor - mínimo) / (máximo - mínimo) * 100
```

**Las tres métricas de asociación:**

- **Support:** de todos los clientes, qué porcentaje compró la combinación.
- **Confidence:** de los que compraron A, qué porcentaje también compró B.
- **Lift:** cuánto más probable es la combinación comparada con el azar. Lift 1 = no hay relación.

### 5.3 El ritmo del notebook

🗣️ **Decir:**

> "El notebook tiene **90 celdas: 42 de código y 48 de texto**. Sigue siempre el mismo
> ritmo: código que calcula, gráfico y celda de texto con la lectura de negocio. Ninguna
> conclusión escrita sale de la cabeza de nadie: todas salen de la salida de la celda
> inmediatamente anterior.
>
> Eso es lo que hace que el trabajo sea defendible: cada número de la presentación se puede
> rastrear hasta una celda."

🖥️ **Mostrar:** abrir el notebook en la sección 2.1 (inspección), en la P1 (codo) y en la
P7 (scorecard). No recorrer todo: mostrar el ritmo de tres pasos.

---

## 6. Decisiones de rigor que sostienen el trabajo (2 min)

🗣️ **Decir:**

> "Además de los métodos, hay decisiones de rigor que son las que hacen que el trabajo sea
> confiable. Estas son las que conviene defender."

| Decisión | Cómo se ve | Por qué |
| --- | --- | --- |
| **Semilla fija (`SEMILLA = 42`)** | K-Means y muestras reproducibles. | Sin semilla, cada ejecución da grupos distintos y las cifras de la presentación no coinciden. |
| **Normalizar antes de K-Means** | `StandardScaler`. | Monetary está en millones y Frequency en unidades; sin normalizar, el gasto domina la distancia. |
| **Etiquetado automático de clusters** | Se identifica el grupo de mayor Recency y se ordenan los otros por gasto. | El número de cluster es arbitrario; a mano se puede llamar "Premium" al grupo que menos gasta. |
| **Muestreo por clientes completos** | 30.000 clientes, ~200.000 transacciones. | Si se muestrean filas sueltas, cada canasta tiene un solo producto. |
| **Umbral de lift 1,05 declarado** | 105 reglas; lift máximo 1,1284. | Con el 1,2 del enunciado el resultado era cero reglas; se baja y se justifica. |
| **Dos modelos en P3** | Modelo A (cliente) vs Modelo B (cliente + producto). | A responde la pregunta; B demuestra que falta una variable, no un mejor algoritmo. |
| **Sin `precio_unitario_cop`** | Excluido del árbol. | `total_cop` se deriva del precio: sería fuga de información. |
| **Chi cuadrado** | P6. | No basta la vista: la prueba dice si las diferencias son reales o ruido. |
| **Análisis de sensibilidad** | P7, cuatro combinaciones de pesos. | Bogotá gana en las cuatro: la recomendación no depende de los pesos. |
| **Validación del CSV** | 2.000.000 de filas esperadas. | Había una copia incompleta de 75.780 filas; usarla cambiaba todos los resultados. |
| **Rutas automáticas** | Búsqueda en varias rutas. | La versión anterior tenía rutas fijas de dos computadores distintos. |
| **Una sola carga del CSV** | `df` se carga una vez. | La versión anterior recargaba a mitad de camino y sobreescribía `df`. |
| **Anexo de limitaciones** | Al final del notebook. | El dataset es sintético; no se puede extrapolar a una tienda real. |

### Lo que se corrigió frente a la primera versión

| # | Antes decía | Ahora dice | Por qué importaba |
| --- | --- | --- | --- |
| 1 | "Accuracy de 80 a 85%". | 57,32% (A) y 68,56% (B). | El código daba 57,32%; el texto reportaba una cifra que el modelo nunca dio. |
| 2 | "Estrato, importancia 43,1%". | Edad 43,1% y estrato 27,4% en A; categoría 96,4% en B. | Las importancias estaban cruzadas. |
| 3 | "Estratos 4, 5 y 6 concentran el alto valor". | 25% en los seis estratos. | Era una afirmación que los datos desmienten. |
| 4 | Cluster 0 = "Premium". | Etiquetado automático por perfil. | El cluster 0 era el de menor gasto. |
| 5 | "PSE domina". | Efectivo domina; PSE es el menos usado. | Contradecía el propio EDA. |
| 6 | El árbol excluía categoría y producto. | Dos modelos: sin y con esas variables. | Sin categoría, el modelo no tenía con qué predecir. |

> "Reconocer estos errores no debilita el trabajo: lo hace más creíble. La primera versión
> afirmaba un perfil de cliente que no existía, con un modelo de 57% al que se le había
> escrito una conclusión de 80%. Encontrar ese error fue el aprendizaje del trabajo."

---

## 7. El notebook como sistema de trabajo (1 min)

🗣️ **Decir:**

> "El notebook no es una colección de celdas sueltas: es un documento que otra persona
> puede ejecutar de arriba abajo. Tiene 90 celdas, una sola carga del CSV, búsqueda
> automática de la ruta, validación de las 2 millones de filas y semilla fija.
>
> La presentación es la historia; el notebook es la evidencia. Cada cifra que aparece se
> puede rastrear a una celda. Y si el profesor quiere verificar, puede hacer
> **Restart & Run All** y obtener los mismos resultados."

| Parte | Contenido |
| --- | --- |
| Sección 0 | Librerías y constantes. |
| Sección 1 | Carga y validación del dataset. |
| Sección 2 | Análisis exploratorio (EDA). |
| Preguntas 1-7 | Un método por pregunta. |
| Conclusiones | Tabla resumen de los siete hallazgos. |
| Anexo | Limitaciones del estudio. |

🖥️ **Mostrar:** la estructura del notebook (secciones 0 a 7 + conclusiones + anexo).
Señalar el índice y las celdas de interpretación.

---

## 8. Cierre (1 min)

🗣️ **Decir:**

> "En resumen:
>
> 1. **Qué es:** el análisis de 2 millones de transacciones de TechNova, con siete
>    preguntas de negocio y siete métodos.
> 2. **Qué se encontró:** el 17,1% de los clientes genera el 30,5% del valor; no existe
>    un perfil de cliente de alto valor, lo que importa es el producto; el mercado está
>    plano; el estrato no diferencia el comportamiento; y Bogotá gana el scorecard con
>    69,84 sobre 100.
> 3. **Qué se recomienda:** invertir en Bogotá, vender por producto y fidelizar por
>    comportamiento. El plan de seis meses empieza por inventario, sigue con fidelización,
>    luego combos y termina con reactivación.
> 4. **Por qué es confiable:** cada conclusión se puede rastrear a una celda; las
>    decisiones metodológicas están declaradas; y cuando los datos no muestran un patrón,
>    se reporta en vez de inventarlo.
>
> Gracias."

🖥️ **Mostrar:** volver a la diapositiva 1 o dejar la 12. Cerrar con la frase de una línea:
**invertir en Bogotá, vender por producto y fidelizar por comportamiento**.

---

## 9. Preguntas que pueden hacer

**¿Por qué se eligió K = 4 y no otro valor?**
> Se eligió por el método del codo, con números: la inercia cae 30,2% de 2 a 3 grupos, 19,8% de 3 a
> 4 y solo 14,1% de 4 a 5. Ahí se aplana. Además, cuatro grupos tienen interpretación de
> negocio clara; con siete u ocho los perfiles se vuelven indistinguibles.

**¿Por qué se bajó el umbral de lift de 1,2 a 1,05?**
> Porque el lift máximo alcanzable en este dataset es 1,1284. Se midió antes de filtrar.
> Con el umbral del enunciado el resultado era cero reglas. Se prefirió bajar el umbral y
> declararlo, con la advertencia de que las asociaciones son débiles, antes que entregar la
> pregunta sin responder.

**Un accuracy de 57% no es un mal modelo?**
> Es un mal modelo, y ese es exactamente el hallazgo. La clase mayoritaria ya es el 75%, así
> que 57% está por debajo de predecir siempre "bajo valor". Se verificó con una tabla
> directa: el porcentaje de compras de alto valor es 25% en los seis estratos. No es un
> problema de programación: es que las variables del cliente no tienen información sobre el
> valor de la compra en estos datos.

**¿Por qué no se incluyó el precio unitario en el árbol?**
> Porque `total_cop` se calcula a partir del precio unitario. Incluirlo sería fuga de
> información: el modelo acertaría casi siempre sin explicar nada. Por la misma razón no
> se incluyó el nombre del producto, que determina el precio.

**El dataset es sintético. Entonces el trabajo no sirve?**
> El trabajo sirve para lo que se evalúa: aplicar los métodos correctamente e interpretar lo
> que sale. Lo que no se puede hacer es extrapolar las conclusiones de negocio a una tienda
> real. Se dejó escrito en el anexo de limitaciones.

**¿Por qué Bogotá si su ticket promedio es casi el más bajo?**
> Porque el ticket pesa 15% y la diferencia real entre el ticket más alto del país y el de
> Bogotá es de 0,79%. La normalización min-max amplifica esa diferencia irrelevante y la
> convierte en 97 puntos de score. Es una limitación del método que se señala. Bogotá gana
> por tamaño de mercado y rentabilidad, donde saca 100 sobre 100, y mantiene el primer
> lugar en los cuatro escenarios de pesos.

**¿Cómo se sabe que el scorecard no está sesgado por los pesos que se eligieron?**
> Por el análisis de sensibilidad. Se probaron cuatro combinaciones: la del enunciado, una que
> prioriza tamaño, una que prioriza crecimiento y una con pesos iguales. Bogotá gana en las
> cuatro.

**¿Qué se haría distinto con más tiempo?**
> Tres cosas. Validar el K del clustering con el coeficiente de silueta y no solo con el
> codo. Probar un modelo de conjunto (random forest) en la Pregunta 3 para confirmar que la
> falta de señal no es del árbol sino de los datos. Y construir el scorecard con datos
> externos de población y competencia, porque con un mercado plano la variable que falta es
> la participación de mercado.

**¿Por qué hay dos modelos en la Pregunta 3?**
> Porque el Modelo A responde la pregunta como está formulada (perfil del cliente) y el
> Modelo B muestra que lo que falta no es un mejor algoritmo sino una variable distinta. La
> comparación es el resultado: sin la categoría el modelo no tiene con qué predecir.

**¿Por qué se muestrearon 30.000 clientes y no todas las transacciones?**
> Por costo computacional y porque la canasta debe ser por cliente completo. Si se muestrean
> filas sueltas, cada canasta tiene un solo producto y no hay nada que asociar. La muestra es
> aleatoria con semilla fija, así que es reproducible; los soportes podrían variar
> ligeramente con la base completa.

**¿Por qué se usó K-Means y no clustering jerárquico?**
> Porque K-Means escala bien a 299.644 clientes y, con RFM normalizado, produce grupos
> compactos e interpretables. El jerárquico habría sido costoso con ese volumen. Además, el
> método del codo permite justificar K con números. La limitación es que K-Means asume
> grupos esféricos; por eso se validó la interpretación de negocio de cada segmento.

**¿El mercado está plano; entonces por qué se recomienda invertir?**
> Porque con un mercado plano el crecimiento no viene de que el mercado crezca, sino de
> quitarle participación a los competidores. Bogotá tiene masa crítica, rentabilidad y el
> mejor score. La inversión no busca crecer con el mercado, busca capturar participación y
> mover clientes entre segmentos.

**¿Qué pasa con la copia incompleta del CSV?**
> Que se encontraron dos copias: una con 75.780 filas y otra con los 2 millones. El notebook
> ahora busca el archivo en varias rutas y valida que tenga las 2 millones de filas; si no,
> avisa. Eso es control de calidad del dato.

**¿Por qué el estrato no diferencia? ¿No es un error?**
> No es un error: es una propiedad del dataset sintético. Al generarlo, el estrato se asignó
> de forma independiente del producto y del valor. En datos reales colombianos la relación
> normalmente sí aparece. Se reporta como limitación y como hallazgo: no se debe
> segmentar por estrato con estos datos.

---

## Chuleta rápida (para tener a mano)

- **Dataset:** 2.000.000 transacciones · 299.644 clientes · 10 ciudades · 2022-2024 · 18 columnas · 0 nulos y 0 duplicados.
- **Negocio:** $3,54 billones · 64,9% en 3 ciudades · 67,7% en 2 categorías · CAGR 0,03% (0,035% exacto).
- **P1:** 4 segmentos · Premium 17,1% de clientes / 30,5% del valor · En Riesgo 479 días.
- **P2:** 105 reglas · lift máximo 1,1284 · umbral 1,05 · mayor confidence 34,4%.
- **P3:** Q75 $2.720.000 · Modelo A 57,32% · Modelo B 68,56% · categoría 96,4% · 25% plano por estrato.
- **P4:** CAGR -1,10% a +0,43% · Manizales +0,43% · Santa Marta -2,80% en 2024.
- **P5:** Laptops $178,3 mil millones · Accesorios 55% de margen pero $24,2 mil millones.
- **P6:** ticket 0,54% · p = 0,6127 · efectivo 25% · PSE 5%.
- **P7:** Bogotá 69,84 vs Medellín 50,64 · gana en 4 escenarios de pesos.
- **Plan:** inventario (1-2) · fidelización Premium (2-3) · combos (3-4) · reactivación (4-6).
- **Reglas de oro:** toda cifra se rastrea a una celda · no forzar patrones · lift vs confidence · sin fuga de información · reportar la ausencia de patrón también es un hallazgo.
- **Diapositivas para mostrar:** 1 · 2 · 3 · 4-5 · 6 · 7 · 8 · 9 · 10 · 11 · 12.

---

## Mapa de diapositivas

| Diapositiva | Título | Qué se muestra | Sección del guion |
| --- | --- | --- | --- |
| **1** | Portada | TechNova, 2 millones de transacciones y siete preguntas. | 1 |
| **2** | 7 preguntas, 7 métodos | Mapa del análisis. | 1 |
| **3** | El negocio en cuatro cifras | $3,54 billones, 64,9%, 67,7%, 0,03%. | 2 |
| **4** | El 17% de los clientes genera el 31% del valor | Segmentos RFM. | 3.1 |
| **5** | Una acción distinta para cada segmento | Plan por segmento. | 3.1 |
| **6** | Tres combinaciones para armar combos | Reglas Apriori. | 3.2 |
| **7** | No existe un perfil de cliente de alto valor | Árbol y tabla del 25%. | 3.3 |
| **8** | El mercado no está creciendo | CAGR y tramos. | 3.4 |
| **9** | Mejor margen no es lo mismo que más ganancia | Matriz margen-rotación. | 3.5 |
| **10** | El estrato no cambia cómo se compra | Bivariado y chi cuadrado. | 3.6 |
| **11** | Bogotá, con 69,8 puntos sobre 100 | Scorecard y sensibilidad. | 3.7 |
| **12** | Plan de los primeros seis meses en Bogotá | Cuatro acciones. | 3.7 / 8 |
