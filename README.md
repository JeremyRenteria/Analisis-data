# Segmentación de Clientes y Estrategia de Crecimiento Basada en Datos - Grupo 3 (TechNova)

Guia completa del proyecto: que hay en cada archivo, que hace cada parte del codigo, que se
corrigio frente a la version anterior y como exponerlo paso a paso.

Esta guia esta escrita para que alguien que no participo en el analisis pueda entenderlo y
presentarlo. Si va a exponer, lea primero la **Parte 4 (guion de exposicion)** y use la
**Parte 2** para resolver dudas puntuales del codigo.

---

## Contenido

1. [Que hay en la carpeta](#1-que-hay-en-la-carpeta)
2. [El codigo explicado paso a paso](#2-el-codigo-explicado-paso-a-paso)
3. [Que se corrigio y por que](#3-que-se-corrigio-y-por-que)
4. [Guion de exposicion](#4-guion-de-exposicion)
5. [Preguntas probables del profesor](#5-preguntas-probables-del-profesor)
6. [Glosario](#6-glosario)

---

## 1. Que hay en la carpeta

| Archivo | Que es |
|---|---|
| `Trabajo_Final_Mineria_Datos_CORREGIDO.ipynb` | El notebook corregido. Es el entregable principal |
| `TechNova_Presentacion_Final.pptx` | La presentacion, 14 diapositivas con notas del orador |
| `README.md` | Esta guia |
| `Trabajo_Final_Mineria_Datos.ipynb` | La version anterior. Se conserva como respaldo |
| `TechNova_ Estrategia de Crecimiento Basada en Datos Presentacion.pptx` | La presentacion anterior. Se conserva como respaldo |
| `grupo3_technova_tecnologia.csv` | Copia **incompleta** del dataset (75.780 filas). No sirve, ver abajo |

### Antes de ejecutar: el asunto del CSV

Hay dos copias del dataset en el computador y **solo una sirve**:

- `Mineria de Datos\grupo3_technova_tecnologia.csv` tiene las 2.000.000 de filas. Esta es la buena.
- `Mineria de Datos\Osorio\proyecto final\grupo3_technova_tecnologia.csv` tiene 75.780 filas.
  Quedo incompleta, probablemente por una descarga cortada.

Si se ejecuta el notebook con la copia incompleta, todos los numeros cambian y no coinciden con la
presentacion. El notebook corregido se protege de dos formas: busca el archivo automaticamente en
varias rutas y, al cargarlo, verifica que tenga 2 millones de filas. Si no las tiene, imprime una
advertencia en pantalla.

**Recomendacion:** borre o renombre la copia incompleta (por ejemplo a
`grupo3_technova_tecnologia_INCOMPLETO.csv`) y deje la buena junto al notebook.

### Como ejecutar el notebook

1. Abra Anaconda y lance Jupyter Notebook o JupyterLab.
2. Abra `Trabajo_Final_Mineria_Datos_CORREGIDO.ipynb`.
3. Menu **Kernel** y luego **Restart & Run All**.
4. Espera de 5 a 10 minutos. Lo mas lento es el metodo del codo de la Pregunta 1, que entrena
   siete modelos K-Means sobre 299.644 clientes.
5. Guarde el notebook con las salidas antes de entregarlo (Ctrl+S). Un notebook sin salidas obliga
   al profesor a ejecutarlo.

Librerias necesarias: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `mlxtend` y
`scipy`. Todas estan en Anaconda menos `mlxtend`, que ya esta instalada en este equipo. Si en otro
computador falta, la primera celda del notebook tiene la linea de instalacion comentada.

---

## 2. El codigo explicado paso a paso

El notebook tiene 90 celdas: 42 de codigo y 48 de texto. Sigue siempre el mismo ritmo de tres
pasos: **codigo que calcula**, luego **grafico**, luego **celda de texto con la lectura de
negocio**. Ninguna conclusion escrita sale de la cabeza de nadie: todas salen de la salida de la
celda inmediatamente anterior.

### Seccion 0 - Librerias y configuracion

Importa todo y fija las constantes en un solo lugar: el nombre de la tienda, la fecha de
referencia para el RFM, los margenes por categoria que dio el enunciado, la paleta de colores y la
semilla aleatoria.

**Por que importa la semilla (`SEMILLA = 42`).** K-Means arranca poniendo los centros de los grupos
en posiciones al azar. Sin semilla fija, cada ejecucion da grupos ligeramente distintos y los
numeros de la presentacion ya no coinciden con el notebook. La semilla hace que el azar sea siempre
el mismo, y por eso el trabajo es reproducible.

Tambien se define la funcion `pesos()`, que convierte un numero a formato de pesos colombianos
abreviado. Es la razon por la que los graficos dicen "$354 MM" en vez de "354083436500".

### Seccion 1 - Carga y validacion

En lugar de una ruta fija como `C:\Users\jermein\...`, el codigo recorre una lista de rutas posibles
y se queda con la primera que exista. Despues compara el numero de filas con las 2.000.000
esperadas y avisa si no coinciden.

**Por que no una ruta fija.** La version anterior tenia escritas dos rutas de dos computadores
distintos. En cualquier otra maquina el notebook falla en la primera celda. Para un trabajo que
alguien mas tiene que ejecutar, eso es un problema real.

### Seccion 2 - Analisis exploratorio (EDA)

Tres bloques:

- **2.1 Inspeccion general.** Tipos de dato, nulos, duplicados y estadisticas descriptivas.
  Resultado: cero nulos y cero duplicados en 2 millones de registros.
- **2.2 Variables categoricas.** Cuatro graficos en una figura: ciudad, estrato, metodo de pago y
  categoria.
- **2.3 Ventas y tendencias.** Ventas por ciudad, ticket promedio, ventas por categoria y la serie
  mensual de los tres anos.

**Un detalle de lectura de graficos que vale la pena entender.** En el grafico de ticket promedio
por ciudad el eje no empieza en cero, y eso esta anotado en el titulo. Recortar el eje sirve para
ver diferencias pequenas, pero tambien las exagera visualmente. La regla es: si se recorta el eje,
hay que decirlo. En la Pregunta 6 se hace lo contrario a proposito (eje desde cero) justamente para
mostrar que no hay diferencia.

### Pregunta 1 - Segmentos de clientes (K-Means sobre RFM)

**Paso 1. Calcular RFM.** Se agrupa por `id_cliente` y se obtienen tres numeros por cliente:
Recency (dias desde la ultima compra, contra la fecha de corte 1 de enero de 2025), Frequency
(numero de compras) y Monetary (gasto total).

**Paso 2. Normalizar.** `StandardScaler` deja las tres variables con media 0 y desviacion 1.
Es obligatorio: Monetary esta en millones y Frequency en unidades, asi que sin normalizar la
distancia que calcula K-Means quedaria dominada por el gasto y las otras dos variables no contarian.

**Paso 3. Metodo del codo.** Se entrenan modelos con K de 2 a 8 y se guarda la inercia de cada uno
(la suma de distancias de cada cliente al centro de su grupo). La inercia siempre baja al agregar
grupos, asi que no se busca el minimo sino el punto donde deja de bajar fuerte. El codigo imprime
la caida porcentual entre cada K para no depender del ojo:

```
K=2 a K=3: baja 30,2%
K=3 a K=4: baja 19,8%
K=4 a K=5: baja 14,1%   <- aqui ya se aplano
```

Por eso K = 4.

**Paso 4. Etiquetado automatico.** Esta es la parte importante y la correccion mas grande de esta
pregunta. El numero que K-Means le pone a cada cluster (0, 1, 2, 3) es arbitrario y cambia segun
donde arrancaron los centros. No significa nada. La version anterior asignaba las etiquetas a mano
con un diccionario:

```python
mapa_segmentos = {0: 'Clientes Premium', 1: 'Clientes Frecuentes', ...}
```

y el cluster 0 resulto ser el de **menor** gasto (7,0 millones), asi que el grupo mas pobre quedo
etiquetado como Premium. El notebook corregido deduce las etiquetas del perfil calculado:

```python
cluster_riesgo = perfil['Recency'].idxmax()        # el que lleva mas tiempo sin comprar
restantes = perfil.drop(index=cluster_riesgo).sort_values('Monetary', ascending=False)
# el que mas gasta es Premium, el siguiente Frecuentes, el ultimo Ocasionales
```

Asi la etiqueta siempre corresponde al comportamiento real, aunque cambien los datos o la semilla.

**Resultado:**

| Segmento | Clientes | % clientes | Recency | Frequency | Gasto promedio | % del valor |
|---|---|---|---|---|---|---|
| Premium | 51.313 | 17,1% | 94 dias | 10,4 | $21,0 M | 30,5% |
| Frecuentes | 115.421 | 38,5% | 115 dias | 7,5 | $13,1 M | 42,9% |
| Ocasionales | 92.255 | 30,8% | 124 dias | 4,7 | $7,0 M | 18,2% |
| En Riesgo | 40.655 | 13,6% | 479 dias | 4,3 | $7,4 M | 8,5% |

### Pregunta 2 - Productos que se compran juntos (Apriori)

**Paso 1. Muestra de clientes, no de filas.** Se eligen 30.000 clientes completos (unas 200.000
transacciones). Si se muestrearan filas sueltas, cada canasta tendria un solo producto y no habria
nada que asociar. Este es un error clasico en este tipo de analisis.

**Paso 2. Matriz canasta.** Filas igual clientes, columnas igual productos, valores True o False.
Queda de 30.000 x 35 con 17% de celdas en True.

**Paso 3. Apriori.** Busca combinaciones presentes en al menos el 1,5% de los clientes
(`min_support=0.015`), con maximo 3 productos por combinacion. Encuentra 687 combinaciones.

**Paso 4. Reglas y umbrales.** Aqui hay una decision metodologica que hay que saber defender. El
enunciado pedia filtrar con `lift >= 1.2`. El codigo primero genera todas las reglas sin filtro
para medir el lift maximo real del dataset, que es **1,1284**. Con el umbral del enunciado el
resultado seria cero reglas y la pregunta quedaria sin responder. Se baja el umbral a 1,05 y se
deja escrito en el notebook por que se bajo.

**Las tres metricas, en una linea cada una:**

- **Support:** de todos los clientes, que porcentaje compro esa combinacion.
- **Confidence:** de los que compraron A, que porcentaje tambien compro B.
- **Lift:** cuanto mas probable es la combinacion comparada con el azar. Lift 1 significa que no
  hay relacion.

**Resultado:** 105 reglas. La de mayor lift es HP Victus 15 hacia Dell Inspiron 15 mas Galaxy A54
(lift 1,128). La mas util en la practica es VivoBook 15 mas Galaxy A54 hacia iPhone 15, con 34,4%
de confidence: uno de cada tres clientes con esos dos productos compra el tercero.

### Pregunta 3 - Perfil de cliente de alto valor (arbol de decision)

Esta es la pregunta donde estaba el error mas grave de la version anterior y donde esta el mejor
hallazgo de la version corregida.

**La variable objetivo.** `alto_valor` vale 1 si la compra supera el cuartil 75, que son
$2.720.000. Por construccion, el 25% de las compras son de alto valor.

**Se entrenan dos modelos y se comparan:**

- **Modelo A:** solo variables del cliente (estrato, edad, ciudad, metodo de pago, forma de pago,
  garantia, genero). Es el que responde la pregunta tal como esta escrita. Resultado: **57,32%**
  de accuracy.
- **Modelo B:** agrega la categoria del producto y el descuento. Resultado: **68,56%** de accuracy,
  con la categoria llevandose el **96,4%** de la importancia.

**Por que no se incluye `precio_unitario_cop`.** Porque `total_cop` se calcula a partir del precio.
Meterlo como predictor seria fuga de informacion: el modelo acertaria casi el 100% sin explicar
nada. Es un error comun y vale la pena mencionarlo en la exposicion, porque demuestra criterio.

**La verificacion que lo cambia todo.** Despues de entrenar, el notebook imprime una tabla simple:
que porcentaje de compras de alto valor hay en cada grupo.

```
Por estrato:      1: 25,0%  2: 24,9%  3: 24,8%  4: 25,1%  5: 25,3%  6: 24,8%
Por forma_pago:   Contado 25,0%  3 Cuotas 25,1%  6 Cuotas 25,2%  12 Cuotas 24,9%  24 Cuotas 24,5%
Por categoria:    Laptops 51%  Smartphones 40%  TV 40%  Gaming 18%  Accesorios 0%  Audio 0%  Tablets 0%
```

Si el estrato influyera, ese porcentaje tendria que subir del 1 al 6. Se queda en 25%, que es
exactamente lo que define el cuartil 75. Lo mismo con la forma de pago y la garantia. Lo unico que
mueve el resultado es la categoria.

**La conclusion correcta:** en este dataset no existe un perfil de cliente de alto valor. El valor
de una compra lo determina **que** se compra, no **quien** compra.

### Pregunta 4 - Ciudades con mayor potencial (CAGR)

**La formula:**

```
CAGR (%) = ( (ventas_2024 / ventas_2022) ** (1/2) - 1 ) * 100
```

El exponente es 1 partido por el numero de anos, que son 2 (de 2022 a 2024 hay dos saltos, no
tres).

**Lo que agrega el notebook corregido:** los dos tramos por separado (2022 a 2023 y 2023 a 2024) y
una columna que clasifica el patron de cada ciudad en sostenido, recuperacion, desaceleracion o
caida continua. Esto lo pedia el enunciado y es donde esta la informacion util, porque el CAGR solo
compara el primer ano con el ultimo: una ciudad que cae y rebota se ve igual que una que crece
parejo.

**Resultado:** el rango completo va de -1,10% a +0,43% anual, y la empresa entera crece 0,035%. El
mercado esta plano, y hay que decirlo asi. De las diez ciudades, solo tres crecieron en ambos
tramos. Santa Marta cayo 2,80% en 2024, que es la alerta mas clara.

### Pregunta 5 - Rentabilidad y rotacion por categoria

Se aplican los margenes por categoria que dio el enunciado (son dato de negocio, no se calculan del
dataset) y se obtiene la ganancia estimada como ventas por margen.

**Resultado, ordenado por ganancia:**

| Categoria | Ventas | Margen | Ganancia estimada |
|---|---|---|---|
| Laptops | $1,19 billones | 15% | $178,3 mil millones |
| Smartphones | $1,21 billones | 12% | $144,8 mil millones |
| Gaming | $315 mil millones | 18% | $56,8 mil millones |
| Audio | $241 mil millones | 22% | $53,0 mil millones |
| TV y Video | $372 mil millones | 14% | $52,1 mil millones |
| Tablets | $169 mil millones | 17% | $28,8 mil millones |
| Accesorios | $44 mil millones | 55% | $24,2 mil millones |

**El dato para destacar:** Accesorios tiene el mejor margen del catalogo (55%, casi cuatro veces el
de una laptop) y queda de ultimo en ganancia, porque su ticket es de $147 mil contra $3,3 millones
de un portatil. Margen alto no es lo mismo que ganancia alta.

La matriz de burbujas cruza rotacion (eje X) con margen (eje Y), con el tamano de la burbuja igual
a las ventas. Las lineas de corte son las medianas. Estrellas: Accesorios y Audio. Perro: TV y
Video.

### Pregunta 6 - Comportamiento por estrato (bivariado)

Se cruza el estrato contra ticket promedio, metodo de pago, mix de categorias y forma de pago, y se
agrega una **prueba chi cuadrado** que no pedia el enunciado.

**Para que sirve el chi cuadrado.** Responde si las diferencias que se ven en una tabla son reales
o son ruido. Si el valor p es mayor a 0,05, no hay evidencia de relacion entre las dos variables.

**Resultados:**

- Ticket por estrato: el 1 gasta $1.770.834 y el 6 gasta $1.761.639. El rango completo es 0,54%.
- Metodo de pago: Efectivo domina en los seis estratos (25%), PSE es el menos usado en los seis (5%).
- Mix de categorias: Smartphones es la mas comprada en los seis, entre 27,9% y 28,0%.
- Chi cuadrado estrato contra metodo de pago: **p = 0,6127**. Sin relacion.
- Chi cuadrado estrato contra categoria: **p = 0,0768**. Sin relacion al 5%.

**Conclusion:** el estrato no cambia el comportamiento de compra. Lo unico que cambia es el volumen
(el estrato 3 es el 28% de las transacciones y el 6 solo el 6%), pero eso refleja cuanta gente hay
en cada estrato, no una forma distinta de comprar.

### Pregunta 7 - Scorecard BI

Cinco dimensiones, cada una calculada desde el dataframe (en la version anterior varias estaban
escritas a mano en diccionarios, lo que impide reproducir el resultado):

| Dimension | Peso | De donde sale |
|---|---|---|
| Crecimiento CAGR | 25% | Pregunta 4 |
| Tamano de mercado (ventas 2024) | 20% | EDA |
| Penetracion estratos 5 y 6 | 20% | Pregunta 6 |
| Rentabilidad estimada 2024 | 20% | Pregunta 5 |
| Ticket promedio | 15% | EDA |

**Normalizacion min-max:** cada dimension se lleva a una escala de 0 a 100, donde 100 es la mejor
ciudad y 0 la peor.

```
score = (valor - minimo) / (maximo - minimo) * 100
```

**Resultado:** Bogota gana con **69,84** sobre 100, seguida de Medellin con 50,64.

**El analisis de sensibilidad** (que tampoco pedia el enunciado) prueba cuatro combinaciones de
pesos distintas. Bogota gana en las cuatro, lo que significa que la recomendacion no depende de
como se eligieron los pesos. Es la respuesta anticipada a la critica mas comun que recibe un
scorecard.

---

## 3. Que se corrigio y por que

Lista completa de los cambios frente a `Trabajo_Final_Mineria_Datos.ipynb`.

### Errores de fondo

| # | Que decia antes | Que dice ahora | Por que era un problema |
|---|---|---|---|
| 1 | "El arbol alcanzo una accuracy de 80 a 85%" | 57,32% el Modelo A y 68,56% el Modelo B | La salida del codigo decia 57,32%. El texto reportaba una cifra que el modelo nunca dio |
| 2 | "Estrato socioeconomico, importancia 43,1%" | Edad 43,1% y estrato 27,4% en el Modelo A; categoria 96,4% en el Modelo B | Las importancias estaban cruzadas respecto a la salida |
| 3 | "Los estratos 4, 5 y 6 concentran las compras de alto valor" | El porcentaje de alto valor es 25% en los seis estratos | Afirmacion que los datos desmienten |
| 4 | Cluster 0 etiquetado "Premium" | Etiquetado automatico por perfil RFM | El cluster 0 era el de menor gasto. El grupo mas pobre se llamaba Premium |
| 5 | "El metodo de pago que domina es PSE" | Efectivo domina en los seis estratos; PSE es el menos usado | Contradecia al propio EDA del trabajo, que ya decia que PSE era de los menos usados |
| 6 | El arbol excluia categoria, producto y descuento | Se comparan dos modelos: sin y con esas variables | Sin la categoria el modelo no tenia con que predecir. Por eso daba 57% |

### Errores de forma y reproducibilidad

| # | Que se corrigio |
|---|---|
| 7 | Rutas fijas de dos computadores distintos. Ahora hay busqueda automatica del archivo |
| 8 | Valores numericos pegados a mano en diccionarios (scorecard, CAGR, tickets). Ahora todo se calcula desde el dataframe |
| 9 | Placeholders del enunciado sin borrar ("Escriba aqui sus conclusiones") en siete celdas. Eliminados |
| 10 | Interpretacion del EDA completamente vacia. Escrita |
| 11 | Faltaba el crecimiento 2022-2023 y 2023-2024 por separado, que pedia el enunciado. Agregado |
| 12 | El notebook recargaba el CSV a mitad de camino y sobreescribia `df`. Ahora se carga una sola vez |

### Lo que se agrego por encima del enunciado

- Prueba chi cuadrado en la Pregunta 6, para sustentar la ausencia de relacion con estadistica y no
  solo con la vista.
- Analisis de sensibilidad del scorecard en la Pregunta 7, con cuatro combinaciones de pesos.
- Comparacion de dos modelos en la Pregunta 3, que es lo que permite demostrar el hallazgo.
- Clasificacion del patron de crecimiento por ciudad en la Pregunta 4.
- Un anexo de limitaciones del estudio al final del notebook.
- Validacion automatica de que el CSV tenga 2 millones de filas.

### Lo que ya estaba bien y se conservo

La Pregunta 2 estaba correcta: el muestreo por clientes completos, la matriz canasta, los umbrales
ajustados con su nota metodologica y las tres reglas interpretadas con accion de negocio. La
Pregunta 5 tambien, incluida la identificacion de estrellas y perros. Y las interpretaciones de la
Pregunta 4 y de los cuatro segmentos de la Pregunta 1, que eran de buena calidad.

---

## 4. Guion de exposicion

**Duracion estimada:** 20 a 24 minutos, mas preguntas. Son 14 diapositivas, a un promedio de 1,5
minutos cada una.

Las notas del orador ya estan dentro del archivo `.pptx`. En PowerPoint se ven con la vista
**Presentador** o en el menu **Vista** y luego **Pagina de notas**. Lo que sigue es la version
ampliada, con lo que conviene decir y lo que conviene no decir.

### Diapositiva 1. Portada (40 segundos)

Presentese, presente la empresa y adelante el gancho.

> "Buenos dias. Vamos a presentar el analisis de TechNova, una tienda de tecnologia con operacion
> en diez ciudades de Colombia. Trabajamos sobre dos millones de transacciones de tres anos.
> Adelanto el hallazgo que mas nos sorprendio: encontramos que una de las creencias mas comunes
> del retail, que el estrato predice cuanto gasta un cliente, no se sostiene en estos datos."

**Por que empezar asi:** poner el hallazgo contraintuitivo al principio hace que el jurado escuche
el resto esperando la demostracion.

### Diapositiva 2. Siete preguntas, siete metodos (1 minuto)

Recorra las seis tarjetas rapido, sin leerlas en voz alta (el jurado ya las lee). Deténgase solo en
la franja de abajo.

> "Las seis primeras preguntas son de diagnostico, cada una con un metodo distinto. La septima es
> la de decision: integra todas las anteriores en un scorecard para definir en que ciudad invertir.
> Esa es la estructura que vamos a seguir."

### Diapositiva 3. El negocio en cuatro cifras (1,5 minutos)

> "Cuatro cifras para ubicarnos. El negocio factura 3,5 billones de pesos en tres anos, y esta muy
> concentrado: tres ciudades son el 65 por ciento y dos categorias son el 68 por ciento. Y el dato
> que condiciona todo el analisis: el mercado crece 0,03 por ciento al ano. Esta plano."

Deténgase en la tarjeta de la derecha:

> "El dataset es sintetico, generado para el ejercicio. Eso explica varios hallazgos que vamos a
> mostrar, y lo decimos de entrada porque es la diferencia entre un analisis honesto y uno que
> inventa patrones."

**Si pregunta por la copia incompleta del CSV:** diga que encontraron dos copias del archivo, una
con 75.780 filas y otra con los 2 millones, y que el notebook ahora valida el tamano al cargar.
Eso suma, no resta: muestra control de calidad del dato.

### Diapositiva 4. Segmentos de clientes (2 minutos)

Explique RFM en una frase, el metodo del codo en otra, y vaya al grafico.

> "RFM resume a cada cliente en tres numeros: hace cuanto compro, cuantas veces y cuanto gasto.
> K-Means agrupa a los que se parecen. Elegimos cuatro grupos con el metodo del codo, y lo
> justificamos con numeros: la inercia cae 20 por ciento al pasar de tres a cuatro grupos, y solo
> 14 por ciento al pasar de cuatro a cinco."

Senale las barras:

> "La barra gris es cuanta gente hay, la azul cuanto valor aportan. Los Premium son 17 por ciento
> de los clientes y 31 por ciento del dinero."

Mencione la correccion tecnica, porque es un punto fuerte:

> "Un detalle: las etiquetas de los grupos no las pusimos a mano. El codigo las asigna segun el
> perfil calculado. Poner etiquetas a mano es riesgoso porque el numero que K-Means le da a cada
> cluster es arbitrario, y uno puede terminar llamando Premium al grupo que menos gasta."

### Diapositiva 5. Una accion por segmento (1,5 minutos)

Recorra las cuatro filas. Lo importante es el criterio de asignacion de presupuesto.

> "Con los Premium el objetivo es retener, no vender mas. Los Frecuentes son donde esta el
> crecimiento. Con los Ocasionales la recomendacion es no gastar descuento profundo porque el
> retorno es bajo. Y con los en Riesgo, dos intentos y cerrar: reconocer cuando un cliente ya se
> fue tambien es una decision."

### Diapositiva 6. Reglas de asociacion (2 minutos)

Explique las tres metricas rapido y pase a la tarjeta del medio, que es la mas util.

> "La mas accionable es la del medio: uno de cada tres clientes que tienen el VivoBook y el Galaxy
> A54 termina comprando el iPhone 15. Eso es 34 por ciento de confidence."

Deténgase en la franja naranja. **Esta es una parte importante de la exposicion:**

> "El lift maximo de este dataset es 1,13. El enunciado pedia filtrar en 1,2 y con ese umbral el
> resultado era cero reglas. Decidimos bajar el umbral a 1,05 y dejarlo documentado, en vez de
> entregar la pregunta vacia o fingir que encontramos asociaciones fuertes."

### Diapositiva 7. El hallazgo central (3 minutos, es la mas importante)

Tomese el tiempo aqui.

> "Esta es la diapositiva mas importante de la presentacion. La pregunta era que perfil de cliente
> hace compras de alto valor. En nuestra primera version escribimos que los estratos 4, 5 y 6 entre
> 30 y 50 anos concentraban las compras grandes. Era falso."

Senale la grafica de la izquierda:

> "Miren: el porcentaje de compras de alto valor es 25 por ciento en los seis estratos. Una linea
> plana."

Y la derecha:

> "Por categoria va de cero a 51 por ciento. Lo que determina el valor de una compra no es quien la
> hace, es que se compra. La categoria se lleva el 96 por ciento de la importancia del modelo."

Cierre con la leccion:

> "El modelo nos daba una lista de importancias que decia edad 43 por ciento, estrato 27 por
> ciento, y nosotros la leimos como un hallazgo. Un arbol siempre reparte importancia, incluso
> cuando lo que tiene es ruido. Verificarlo con una tabla simple es lo que nos permitio detectar
> el error."

### Diapositiva 8. El mercado no esta creciendo (1,5 minutos)

> "El rango completo va de menos 1,1 a mas 0,4 por ciento anual. La empresa entera crece 0,03 por
> ciento. Hablar de 'la ciudad que mas crece' cuando ese crecimiento es de cuatro decimas exige la
> aclaracion, porque si no uno le promete a la gerencia un dinamismo que no existe."

El aporte propio:

> "Separamos el crecimiento en dos tramos, que es donde esta la informacion util. El CAGR solo
> compara el primer ano con el ultimo, asi que una ciudad que cae y rebota se ve igual que una que
> crece parejo. Al separarlos vimos que solo tres ciudades crecen en ambos tramos, y que Pereira y
> Santa Marta tienen su peor dato en el ano mas reciente."

### Diapositiva 9. Rentabilidad por rotacion (2 minutos)

> "La matriz cruza rotacion con margen, y el tamano de la burbuja es la venta total. Las estrellas
> son Accesorios y Audio, y la categoria perro es Television."

El dato de impacto:

> "Pero lo que importa esta a la derecha: Accesorios tiene 55 por ciento de margen, casi cuatro
> veces el de una laptop, y es la que menos plata deja, porque su ticket es de 147 mil pesos contra
> 3,3 millones de un portatil. La conclusion practica es que no hay que empujar lo de mayor margen
> porcentual: hay que usar los accesorios como complemento en el combo, donde su margen se monta
> sobre una venta que ya estaba hecha."

### Diapositiva 10. El estrato no diferencia (2 minutos)

Las tres evidencias, en orden, y despues la prueba.

> "Tres evidencias. El ticket: el estrato 1 gasta mas que el 6, y la diferencia total entre los
> seis es medio punto porcentual. El medio de pago: efectivo domina en todos y PSE es el menos
> usado en todos. Y el mix de categorias, practicamente identico."

Mencione la correccion:

> "Aqui corregimos un error de nuestra primera version, donde habiamos escrito que PSE dominaba,
> cuando es justamente el menos usado."

Y el chi cuadrado:

> "Agregamos una prueba chi cuadrado que no pedia el enunciado. Da p igual a 0,61, o sea que no hay
> relacion. Y lo notable es que con dos millones de registros esta prueba detecta hasta diferencias
> minimas: que ni asi salga significativa es la confirmacion mas fuerte de que el patron no existe."

Cierre con la implicacion:

> "Segmentar campanas por estrato seria gastar presupuesto sin retorno."

### Diapositiva 11. Scorecard (2 minutos)

> "El scorecard combina cinco dimensiones, cada una normalizada de cero a cien y ponderada. Bogota
> gana con 69,8, casi veinte puntos sobre Medellin. En el radar se ve por que: gana en mercado y en
> rentabilidad con cien sobre cien, y su punto debil es el ticket."

El aporte propio:

> "Agregamos un analisis de sensibilidad: probamos cuatro combinaciones de pesos y Bogota gana en
> las cuatro. La recomendacion no depende de como elegimos ponderar, que es la critica habitual a
> un scorecard."

### Diapositiva 12. Plan de seis meses (1,5 minutos)

Recorra los cuatro bloques en orden y explique la logica de la secuencia.

> "Empieza por inventario porque es lo que habilita la venta de las categorias de alto ticket.
> Despues fidelizacion de los Premium, que es barato y protege el 30 por ciento del valor. Luego
> los combos, con medicion a 60 dias antes de ampliarlos, porque las asociaciones eran debiles. Y
> al final la reactivacion, que es la accion mas economica."

El punto de abajo, que abre discusion:

> "Como el mercado esta plano, el indicador de exito no puede ser el crecimiento de la venta total.
> Tiene que ser la participacion de mercado y el movimiento de clientes entre segmentos."

### Diapositiva 13. Lo que aprendimos (1,5 minutos)

Lea los tres titulos y detengase en la frase de abajo. **No la suavice:**

> "Nuestra primera version afirmaba un perfil de cliente que no existia, con un modelo de 57 por
> ciento al que le habiamos escrito una conclusion de 80. Encontrar ese error fue el aprendizaje
> del trabajo."

Reconocer el error vale mas que esconderlo, sobre todo cuando se muestra como se detecto.

### Diapositiva 14. Cierre (30 segundos)

> "En una frase: invertir en Bogota, vender por producto y fidelizar por comportamiento. Gracias,
> quedamos atentos a las preguntas."

### Tres cosas que conviene no hacer

1. **No leer las diapositivas.** El jurado lee mas rapido de lo que usted habla. Las diapositivas
   tienen poco texto justamente para eso.
2. **No disculparse por los resultados "planos".** El mercado esta plano y el estrato no
   diferencia: eso es un hallazgo, no una falla del analisis. Presentelo con la misma seguridad que
   cualquier otro resultado.
3. **No inventar cifras que no esten en el material.** Si no sabe un numero, diga "esa cifra la
   tenemos en el notebook, se la confirmo al final". Es mejor que improvisar.

---

## 5. Preguntas probables del profesor

**Por que eligieron K igual a 4 y no otro valor?**
Por el metodo del codo, justificado con numeros y no a ojo. La inercia cae 30% al pasar de dos a
tres grupos, 20% de tres a cuatro, y solo 14% de cuatro a cinco. Ahi se aplana. Ademas cuatro
grupos tienen interpretacion de negocio clara; con siete u ocho los perfiles se vuelven
indistinguibles.

**Por que bajaron el umbral de lift de 1,2 a 1,05?**
Porque el lift maximo alcanzable en este dataset es 1,1284. Lo medimos antes de filtrar. Con el
umbral del enunciado el resultado era cero reglas. Preferimos bajar el umbral y declararlo, con la
advertencia de que las asociaciones son debiles, antes que entregar la pregunta sin responder.

**Un accuracy de 57% no es un mal modelo?**
Es un mal modelo, y ese es exactamente el hallazgo. La clase mayoritaria ya es el 75%, asi que 57%
esta por debajo de lo que daria predecir siempre "bajo valor". Lo verificamos con una tabla directa:
el porcentaje de compras de alto valor es 25% en los seis estratos. No es un problema de
programacion, es que las variables del cliente no tienen informacion sobre el valor de la compra en
estos datos.

**Por que no incluyeron el precio unitario en el arbol?**
Porque `total_cop` se calcula a partir del precio unitario. Incluirlo seria fuga de informacion: el
modelo acertaria casi siempre sin explicar nada. Es la razon por la que tampoco incluimos la
columna `producto`, que determina el precio.

**El dataset es sintetico. Entonces el trabajo no sirve?**
El trabajo sirve para lo que se evalua, que es aplicar los metodos correctamente e interpretar lo
que sale. Lo que no se puede hacer es extrapolar las conclusiones de negocio a una tienda real. Lo
dejamos escrito en el anexo de limitaciones del notebook.

**Por que Bogota si su ticket promedio es casi el mas bajo?**
Porque el ticket pesa 15% y la diferencia real entre el ticket mas alto del pais y el de Bogota es
de 0,79%. La normalizacion min-max amplifica esa diferencia irrelevante y la convierte en 97 puntos
de score. Es una limitacion del metodo que senalamos en el notebook. Bogota gana por tamano de
mercado y rentabilidad, donde saca 100 sobre 100, y mantiene el primer lugar en los cuatro
escenarios de pesos que probamos.

**Como saben que el scorecard no esta sesgado por los pesos que eligieron?**
Por el analisis de sensibilidad. Probamos cuatro combinaciones: la del enunciado, una que prioriza
tamano, una que prioriza crecimiento y una con pesos iguales. Bogota gana en las cuatro.

**Que harian distinto con mas tiempo?**
Tres cosas. Validar el K del clustering con el coeficiente de silueta y no solo con el codo. Probar
un modelo de conjunto (random forest) en la Pregunta 3 para confirmar que la falta de senal no es
del arbol sino de los datos. Y construir el scorecard con datos externos de poblacion y
competencia, porque con un mercado plano la variable que falta es la participacion de mercado.

**Por que hay dos modelos en la Pregunta 3?**
Porque el Modelo A responde la pregunta como esta formulada (perfil del cliente) y el Modelo B
muestra que lo que falta no es un mejor algoritmo sino una variable distinta. La comparacion es el
resultado: sin la categoria el modelo no tiene con que predecir.

---

## 6. Glosario

| Termino | Que significa, en palabras simples |
|---|---|
| **RFM** | Resumen de un cliente en tres numeros: hace cuanto compro (Recency), cuantas veces (Frequency) y cuanto gasto (Monetary) |
| **K-Means** | Algoritmo que agrupa elementos parecidos entre si. Uno le dice cuantos grupos quiere y el los arma |
| **Inercia** | Suma de las distancias de cada elemento al centro de su grupo. Mientras mas baja, mas compactos son los grupos |
| **Metodo del codo** | Tecnica para elegir el numero de grupos: se grafica la inercia contra el numero de grupos y se busca donde la curva deja de caer fuerte |
| **Normalizar** | Poner variables de distinta escala en una escala comparable, para que una no domine el calculo por tener numeros mas grandes |
| **Support** | Porcentaje de clientes que compro una combinacion de productos |
| **Confidence** | De los que compraron A, que porcentaje tambien compro B |
| **Lift** | Cuanto mas probable es que A y B se compren juntos, comparado con el azar. Lift 1 significa que no hay relacion |
| **Apriori** | Algoritmo que encuentra combinaciones frecuentes de productos y genera reglas del tipo "si compra A, entonces compra B" |
| **Arbol de decision** | Modelo que va partiendo los datos con preguntas de si o no. Se puede leer, por eso se le llama de caja blanca |
| **Accuracy** | Porcentaje de predicciones correctas del modelo |
| **Recall** | De todos los casos que de verdad eran positivos, que porcentaje detecto el modelo |
| **Matriz de confusion** | Tabla que muestra los aciertos y los dos tipos de error: decir que si cuando era no, y decir que no cuando era si |
| **Fuga de informacion** | Error de incluir como predictor una variable que contiene la respuesta. El modelo acierta pero no explica nada |
| **Cuartil 75** | El valor que deja por debajo al 75% de los datos. Aqui, $2.720.000 |
| **CAGR** | Tasa de crecimiento anual compuesto: el crecimiento promedio por ano entre dos fechas |
| **Chi cuadrado** | Prueba estadistica que responde si la relacion entre dos variables categoricas es real o es ruido. Si p es mayor a 0,05, no hay evidencia de relacion |
| **Valor p** | Probabilidad de ver estos datos si en realidad no hubiera ninguna relacion. Mientras mas bajo, mas evidencia de que la relacion existe |
| **Normalizacion min-max** | Llevar valores a una escala de 0 a 100, donde 0 es el minimo observado y 100 el maximo |
| **Analisis de sensibilidad** | Repetir el calculo cambiando los supuestos, para ver si la conclusion se sostiene |
| **Semilla aleatoria** | Numero que fija el azar de un algoritmo, para que cada ejecucion de el mismo resultado |
