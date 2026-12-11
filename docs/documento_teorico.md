# Cadena de Markov y simulación Monte Carlo para el comportamiento diario del IPC de México

**Documento teórico y metodológico · Proyecto 3 del portafolio de cálculo actuarial**

Autor: Adair Chávez Servín, Universidad Michoacana de San Nicolás de Hidalgo

Diciembre de 2026

## Resumen

Este proyecto modela el comportamiento diario del Índice de Precios y Cotizaciones (IPC) de la Bolsa Mexicana de Valores como una cadena de Markov de tiempo discreto y primer orden. A partir de los precios de cierre del símbolo `^MXX` en Yahoo Finance (desde el 1 de enero de 2021 hasta el 10 de diciembre de 2026), el rendimiento diario se clasifica en tres estados (bajista, neutral y alcista) usando los percentiles 33 y 67. Se estima la matriz de transición por conteo y se simulan 10,000 trayectorias de un día con el método de Monte Carlo, empleando un generador congruencial lineal (LCG) implementado desde cero, que supera las pruebas chi-cuadrada y Kolmogorov-Smirnov. El modelo se evalúa ocultando el último día de la serie. Las probabilidades de transición resultaron muy cercanas a 1/3 (entre 0.30 y 0.35), lo que indica que el estado de hoy aporta poca información sobre el de mañana, en línea con la hipótesis débil de eficiencia de mercado. En el día oculto el estado predicho fue incorrecto y el precio predicho tuvo un error de 2.33%.

## 1. El porqué: problema y contexto

El IPC es el principal indicador del mercado accionario mexicano: refleja el desempeño de las empresas más líquidas y de mayor capitalización del país. Entenderlo interesa a inversionistas, empresas y analistas, y para quien trabaja con datos es una aplicación práctica de técnicas estadísticas y numéricas.

Los precios de un mercado resultan de la interacción de factores económicos, nueva información y el comportamiento colectivo de los agentes. Por eso sus trayectorias no son completamente aleatorias, pero tampoco predecibles con certeza: pertenecen al dominio de los procesos estocásticos. No existe una fórmula determinista que dé el valor de mañana, así que se recurre a modelos probabilísticos que describan la incertidumbre y generen escenarios posibles.

Las cadenas de Markov son una opción natural por su interpretabilidad y sencillez. Su hipótesis central es que el estado futuro depende solo del estado presente y no de la historia anterior. Esta idea es coherente con la forma débil de la hipótesis de los mercados eficientes (Fama, 1970; Roberts, 1967), según la cual los precios actuales ya incorporan la información de los precios pasados.

## 2. El para qué: objetivo e impacto

### 2.1 Objetivo general

Construir y calibrar una cadena de Markov de tres estados para el rendimiento diario del IPC y usarla, junto con simulación Monte Carlo, para estimar el comportamiento esperado del día siguiente y evaluar el nivel de incertidumbre asociado.

### 2.2 Objetivos específicos

1. Obtener y limpiar la serie histórica del IPC y calcular los rendimientos diarios.
2. Discretizar el rendimiento en tres estados y estimar la matriz de transición.
3. Implementar un generador de números pseudoaleatorios propio y verificar su calidad con pruebas estadísticas.
4. Simular el estado y el precio del día siguiente con Monte Carlo.
5. Validar la predicción contra un día real que el modelo no vio y discutir sus limitaciones.

### 2.3 Impacto esperado

El modelo ofrece una herramienta probabilística interpretable para describir el mercado mexicano, y su resultado es informativo incluso cuando no mejora la predicción: mostrar que la dependencia entre días consecutivos es débil es evidencia sobre la eficiencia del mercado. Además, el proyecto integra en un flujo completo varias competencias de ciencia de datos: obtención de datos, procesos estocásticos, generación de números aleatorios, simulación y validación.

## 3. El cómo: fundamento teórico y metodología

### 3.1 Datos

Los datos provienen de Yahoo Finance, símbolo `^MXX` (S&P/BMV IPC), descargados con la librería `yfinance` desde el 1 de enero de 2021, sin ajuste automático (`auto_adjust=False`). La serie incluye `Open`, `High`, `Low`, `Close`, `Adj Close` y `Volume`. El modelo usa el precio de cierre (`Close`). Tras convertir las columnas a formato numérico y eliminar filas con faltantes, se **oculta el último día** (10 de diciembre de 2026) para usarlo como prueba, y el resto de la serie es el conjunto de entrenamiento.

### 3.2 Rendimiento diario y definición de estados

El rendimiento porcentual simple del día t es:

R\_t = (P\_t − P\_{t−1}) / P\_{t−1}

donde P\_t es el precio de cierre. Para convertir esta variable continua en una variable discreta se definen tres estados con los percentiles 33 y 67 de los rendimientos del conjunto de entrenamiento:

| Estado | Código | Regla | Valor del umbral |
| --- | --- | --- | --- |
| Bajista | 0 | R\_t < p33 | p33 = −0.355% |
| Neutral | 1 | p33 ≤ R\_t ≤ p67 | entre −0.355% y 0.430% |
| Alcista | 2 | R\_t > p67 | p67 = 0.430% |

Usar percentiles en lugar de límites fijos garantiza que cada estado tenga una frecuencia cercana a un tercio de los días, lo que asegura suficientes observaciones para estimar cada fila de la matriz.

### 3.3 Cadenas de Markov

Una cadena de Markov de tiempo discreto es una sucesión de variables aleatorias X\_0, X\_1, X\_2, … que toman valores en un conjunto finito de estados y cumplen la **propiedad de Markov**:

P(X\_{t+1} = j | X\_t = i, X\_{t−1}, …, X\_0) = P(X\_{t+1} = j | X\_t = i) = p\_ij

Es decir, dado el presente, el futuro es independiente del pasado. Las probabilidades p\_ij forman la **matriz de transición** P de 3×3, donde cada fila es una distribución de probabilidad (suma 1). Se estima por máxima verosimilitud contando transiciones: p\_ij = n\_ij / n\_i, donde n\_ij es el número de veces que el estado i fue seguido por el estado j, y n\_i es el total de veces que se observó el estado i como origen (Norris, 1997).

De la matriz se derivan dos cantidades útiles. La **distribución estacionaria** π satisface π = πP y describe la proporción de tiempo que la cadena pasa en cada estado a largo plazo. El **tiempo esperado de permanencia** en un estado i es 1 / (1 − p\_ii) días.

### 3.4 Generador de números pseudoaleatorios (LCG)

Monte Carlo necesita números aleatorios. En lugar de usar las funciones de una librería, se implementó un generador congruencial lineal (Knuth, 1997):

X\_{n+1} = (a · X\_n + c) mod m,  U\_n = X\_n / m

con los parámetros de Knuth: a = 1,664,525, c = 1,013,904,223, m = 2³² y semilla X\_0 = 987,654,321. Cada U\_n está en el intervalo \[0, 1).

El **teorema de Hull-Dobell** establece cuándo un LCG alcanza su periodo máximo m: c y m deben ser coprimos, a − 1 debe ser divisible por todos los factores primos de m, y si 4 divide a m, también debe dividir a a − 1. Aquí c es impar, de modo que es coprimo con 2³²; a − 1 = 1,664,524 es divisible por 2 y por 4. Por lo tanto el generador alcanza el periodo completo de 2³² ≈ 4.29 mil millones de números antes de repetirse.

### 3.5 Pruebas del generador

Se generaron 10,000 números con una semilla espejo (para no consumir los números del flujo principal) y se aplicaron las siguientes pruebas:

- **Histograma** de uniformidad con 20 intervalos, donde se esperan unos 500 valores por intervalo.
- **Prueba chi-cuadrada de bondad de ajuste** con 10 clases: el estadístico χ² = Σ (O\_i − E\_i)² / E\_i se compara contra el valor crítico de la distribución chi-cuadrada con 9 grados de libertad al 95%.
- **Prueba de Kolmogorov-Smirnov**, que compara la distribución empírica contra la uniforme continua. Un p-valor mayor a 0.05 no rechaza la uniformidad.
- **Dispersión de pares consecutivos** (X\_n, X\_{n+1}): una nube homogénea indica ausencia de patrones de dependencia.
- **Autocorrelación** de los rezagos 1 a 20: valores cercanos a cero indican independencia lineal.

### 3.6 Simulación Monte Carlo

El método de Monte Carlo estima cantidades de interés a partir de muchas repeticiones de un experimento aleatorio (Metropolis y Ulam, 1949). Es adecuado aquí porque el comportamiento del índice es incierto y no tiene una expresión exacta. Cada una de las 10,000 simulaciones sigue estos pasos:

1. Se toma como estado actual el estado del último día de entrenamiento.
2. Se muestrea el estado siguiente con el **método de la ruleta**: se construye la función de distribución acumulada de la fila correspondiente de la matriz, se genera u \~ U(0,1) con el LCG y se elige el estado j tal que CDF\_{j−1} ≤ u < CDF\_j.
3. Se calcula el precio simulado como P\_{t+1} = P\_t · (1 + r̄\_j), donde r̄\_j es el rendimiento medio histórico del estado j.
4. La predicción de estado es el más frecuente entre las simulaciones, y la predicción de precio es el promedio de los precios simulados.

### 3.7 Validación y error

El modelo se valida con el día oculto. Se comparan el estado predicho contra el estado real (calculado con el rendimiento real de ese día y los mismos umbrales) y el precio predicho contra el real mediante el error porcentual:

Error (%) = |real − predicho| / |real| · 100

### 3.8 Procedimiento paso a paso

1. Descargar los datos del IPC y guardarlos en `IPC_MEXICO.csv`.
2. Limpiar los datos y ocultar el último día.
3. Implementar el LCG y verificarlo con las pruebas empíricas.
4. Calcular los rendimientos diarios y los percentiles 33 y 67.
5. Clasificar cada día en un estado.
6. Construir y normalizar la matriz de transición.
7. Calcular el rendimiento medio de cada estado.
8. Ejecutar 10,000 simulaciones Monte Carlo de un día.
9. Comparar con el día oculto y calcular el error.

## 4. Resultados

### 4.1 Calidad del generador

| Prueba | Resultado | Conclusión |
| --- | --- | --- |
| Media muestral | 0.50090 (esperado 0.5) | Adecuada |
| Varianza muestral | 0.08278 (esperado 0.0833) | Adecuada |
| Chi-cuadrada (9 g.l.) | 5.04, con valor crítico de 16.92 | No se rechaza la uniformidad |
| Kolmogorov-Smirnov | estadístico 0.00645, p = 0.797 | No se rechaza la uniformidad |
| Autocorrelación (rezagos 1 a 5) | 0.0004, 0.0105, 0.0157, −0.0055, −0.0077 | Sin correlación apreciable |

El histograma muestra frecuencias cercanas a 500 por intervalo, la nube de pares consecutivos ocupa el cuadrado unitario de forma homogénea y las autocorrelaciones de los 20 rezagos se mantienen en el rango de ±0.02 (Figuras 1 a 3 en `rng_histograma.png`, `rng_dispersion_pares.png` y `rng_autocorrelacion.png`).

### 4.2 Matriz de transición

Fila = estado de hoy, columna = estado de mañana (Figura 4, `markov_matriz_transicion.png`):

|  | Bajista | Neutral | Alcista |
| --- | --- | --- | --- |
| **Bajista** | 0.3408 | 0.3408 | 0.3185 |
| **Neutral** | 0.3024 | 0.3538 | 0.3439 |
| **Alcista** | 0.3489 | 0.3245 | 0.3266 |

Todas las probabilidades están entre 0.30 y 0.35, a una distancia máxima de 0.031 del valor 1/3 que tendría una secuencia de días independientes. La diagonal es la probabilidad más alta solo en el estado Neutral (0.3538); en el Bajista empata con la transición a Neutral (0.3408). Esto indica una persistencia ligera.

A partir de la matriz se calcularon dos cantidades derivadas:

- **Distribución estacionaria:** π ≈ (0.330, 0.340, 0.330) para (Bajista, Neutral, Alcista).
- **Permanencia esperada:** aproximadamente 1.52, 1.55 y 1.49 días en Bajista, Neutral y Alcista, respectivamente, es decir, el mercado rara vez permanece más de uno o dos días en el mismo estado.

### 4.3 Rendimiento medio por estado

| Estado | Rendimiento medio |
| --- | --- |
| Bajista | −0.9944% |
| Neutral | +0.0309% |
| Alcista | +1.0711% |

### 4.4 Simulación y validación con el día oculto

El estado inicial de las simulaciones fue Neutral. La distribución de los estados simulados (Figura 5, `mc_distribucion_estados.png`) fue 29.8% bajista, 36.1% neutral y 34.1% alcista.

|  | Predicho | Real |
| --- | --- | --- |
| Fecha evaluada | 10 de diciembre de 2026 |  |
| Último cierre de entrenamiento | 71,062.25 |  |
| Estado | Neutral (3,613 de 10,000 simulaciones) | Bajista |
| Precio de cierre | 71,118.77 | 69,502.22 |
| Error porcentual | 2.3259% |  |

## 5. Interpretación y conclusiones

1. **La dependencia entre días consecutivos es débil.** Todas las filas de la matriz están cerca de (1/3, 1/3, 1/3), por lo que saber el estado de hoy casi no cambia la probabilidad del de mañana. Esto es consistente con la forma débil de la eficiencia de mercado.
2. **Qué es informativo y qué no.** Como los estados se definen con percentiles, cada uno ocupa cerca de un tercio de los días por construcción, y eso no es un hallazgo. Lo informativo es que las probabilidades **condicionales** (cada fila) también son cercanas a un tercio.
3. **La predicción de precio queda cerca del último cierre.** Con un rendimiento esperado de apenas +0.08% para el siguiente día partiendo del estado Neutral, el precio predicho (71,118.77) es prácticamente el último precio conocido (71,062.25). El error de 2.33% corresponde al movimiento real de ese día (aproximadamente −2.20%), que el modelo no anticipa.
4. **El estado predicho fue incorrecto.** El estado neutral ganó con 36.1% frente a 34.1% del alcista y 29.8% del bajista, una ventaja pequeña, y el estado real fue bajista. Con una distribución tan pareja, una predicción de estado tiene poca confianza.
5. **El generador propio es adecuado para estas simulaciones.** Superó las pruebas chi-cuadrada y Kolmogorov-Smirnov y no mostró autocorrelación apreciable.
6. **El resultado principal es de incertidumbre.** Un modelo de Markov de primer orden con tres estados tiene poder predictivo limitado para este índice, y su valor está en describir y cuantificar esa incertidumbre.

## 6. Limitaciones

- **Validación con un solo día.** Un acierto o un error en una sola observación no permite concluir sobre la capacidad predictiva del modelo. Una validación con ventana móvil sobre muchos días sería mucho más robusta.
- **Dependencia no contrastada formalmente.** El proyecto describe la cercanía de la matriz a 1/3, pero no incluye una prueba estadística de independencia (por ejemplo, chi-cuadrada sobre la tabla de transiciones) que cuantifique si la diferencia es significativa.
- **Pérdida de información al discretizar.** Agrupar los rendimientos en tres estados descarta la magnitud dentro de cada estado y no captura la volatilidad ni su agrupamiento.
- **Rendimiento medio por estado.** La predicción de precio usa el rendimiento promedio del estado, por lo que se concentra cerca del último cierre y no refleja el rango de movimientos posibles.
- **Umbrales fijos.** Los percentiles se calculan con toda la muestra de entrenamiento y no cambian con el régimen del mercado.
- **Generador de números aleatorios.** Los bits de menor orden de un LCG con módulo potencia de 2 tienen periodos cortos y el generador no es apto para aplicaciones criptográficas. Para estas simulaciones es suficiente, pero un generador moderno sería preferible en trabajos de mayor escala.
- **Datos.** Provienen de Yahoo Finance y pueden tener faltantes o ajustes. Los resultados dependen de la fecha de descarga.
- **Fines académicos.** Este trabajo no constituye una recomendación de inversión.

## 7. Trabajo futuro

- Evaluar el modelo con validación de ventana móvil y métricas de aciertos sobre cientos de días.
- Aplicar una prueba chi-cuadrada de independencia a la tabla de transiciones.
- Probar cadenas de orden superior, más estados o umbrales fijos y comparar.
- Generar trayectorias de varios días en lugar de un solo paso, con intervalos de incertidumbre.
- Incorporar volatilidad (por ejemplo, modelos GARCH) y comparar contra una simulación de movimiento browniano geométrico.
- Sustituir el LCG por un generador moderno y comparar los resultados.

## Referencias

- Fama, E. F. (1970). Efficient capital markets: A review of theory and empirical work. *The Journal of Finance*, 25(2), 383–417.
- Knuth, D. E. (1997). *The Art of Computer Programming, Vol. 2: Seminumerical Algorithms* (3.ª ed.). Addison-Wesley.
- Metropolis, N. y Ulam, S. (1949). The Monte Carlo method. *Journal of the American Statistical Association*, 44(247), 335–341.
- Norris, J. R. (1997). *Markov Chains*. Cambridge University Press.
- Pulido, M. (s. f.). *Tema 1: Generación de números aleatorios*. Universidad de Murcia. https://webs.um.es/mpulido/miwiki/lib/exe/fetch.php?id=amio&cache=cache&media=wiki:simt1b.pdf
- Roberts, H. V. (1967). *Statistical versus clinical prediction of the stock market* (documento no publicado).
- Yahoo Finance. *S&P/BMV IPC (^MXX)* \[serie histórica\]. https://finance.yahoo.com
