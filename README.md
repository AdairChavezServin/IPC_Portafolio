# Cadena de Markov y Monte Carlo para el IPC de México (^MXX)

Modelo que clasifica los rendimientos diarios del IPC de la Bolsa Mexicana de Valores en tres estados (bajista, neutral y alcista), estima una cadena de Markov y usa simulación Monte Carlo, con un generador de números aleatorios implementado desde cero, para predecir el estado y el cierre del día siguiente.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/[tu-usuario]/[tu-repositorio]/blob/main/ProyectoIPC.ipynb)

> Proyecto 2 de 3 de mi portafolio de ciencia de datos. Perfil: [enlace a tu perfil de GitHub]

## Resumen ejecutivo

- **Problema:** evaluar si la secuencia de estados de mercado del IPC contiene información útil para anticipar el comportamiento del día siguiente.
- **Datos:** precios diarios del IPC (`^MXX`) descargados de Yahoo Finance con `yfinance`, del 1 de enero de 2021 al 10 de diciembre de 2026.
- **Enfoque:** se discretiza el rendimiento diario en tres estados por percentiles (33 y 67), se estima la matriz de transición 3×3 por conteo y se simulan 10,000 trayectorias de un día con un generador congruencial lineal (LCG) propio.
- **Validación:** se oculta el último día de la serie y se compara la predicción contra el valor real.
- **Resultado principal:** el generador pasa las pruebas chi-cuadrada y Kolmogorov-Smirnov. La matriz de transición resultó muy cercana a la uniforme, lo que indica poca dependencia entre días consecutivos, y la predicción de precio (71,118.77) quedó muy cerca del último cierre conocido (71,062.25).

## Resultados

**Umbrales de clasificación** (percentiles de los rendimientos diarios):

| Estado | Regla | Rendimiento medio |
|---|---|---|
| Bajista | rendimiento < −0.355% | −0.994% |
| Neutral | entre −0.355% y 0.430% | +0.031% |
| Alcista | rendimiento > 0.430% | +1.071% |

**Matriz de transición** (fila = estado hoy, columna = estado mañana):

| | Bajista | Neutral | Alcista |
|---|---|---|---|
| **Bajista** | 0.3408 | 0.3408 | 0.3185 |
| **Neutral** | 0.3024 | 0.3538 | 0.3439 |
| **Alcista** | 0.3489 | 0.3245 | 0.3266 |

**Pruebas del generador LCG** (n = 10,000):

| Prueba | Resultado | Conclusión |
|---|---|---|
| Chi-cuadrada (10 clases) | 5.04 (crítico al 95%: 16.92) | Pasa |
| Kolmogorov-Smirnov | estadístico 0.00645, p = 0.797 | Pasa |
| Autocorrelación (lags 1 a 5) | entre −0.008 y 0.016 | Sin correlación apreciable |

**Predicción del día oculto (10 de diciembre de 2026):**

| | Predicho | Real |
|---|---|---|
| Estado | Neutral (3,613 de 10,000 simulaciones) | Bajista |
| Cierre | 71,118.77 | 69,502.22 |

El error porcentual del precio fue de 2.33%.

### Interpretación

- Todas las probabilidades de la matriz están entre 0.30 y 0.35, cerca de 1/3, es decir, saber el estado de hoy casi no cambia la probabilidad del estado de mañana. Esto es consistente con un mercado en el que el pasado inmediato aporta poca información.
- Como el rendimiento esperado para el día siguiente es muy cercano a cero (alrededor de +0.08%), el precio predicho es casi igual al último cierre. El error de 2.33% corresponde al movimiento real del día (−2.20%), que el modelo no anticipa.
- Con un solo día de evaluación no se puede concluir si el modelo tiene capacidad predictiva. Para eso habría que repetir la evaluación sobre muchos días (*backtesting* con ventana móvil).
- Este proyecto es académico y no constituye una recomendación de inversión.

## Documento teórico

La justificación, el marco teórico (cadenas de Markov, Monte Carlo, generadores congruenciales y pruebas de aleatoriedad) y la metodología están en [`docs/documento_teorico.pdf`](docs/documento_teorico.pdf).

## Estructura del repositorio

```
[tu-repositorio]/
├── README.md
├── requirements.txt
├── ProyectoIPC.ipynb          # cuaderno principal
├── IPC_MEXICO.csv             # datos descargados (copia incluida)
├── docs/
│   └── documento_teorico.pdf
└── *.png                      # gráficas generadas al ejecutar el cuaderno
```

Las gráficas que genera el cuaderno son: `rng_histograma.png`, `rng_dispersion_pares.png`, `rng_autocorrelacion.png`, `markov_matriz_transicion.png`, `mc_distribucion_estados.png` y `markov_serie_estados.png`.

## Requisitos

- Python 3.10 o superior, o una cuenta de Google Colab.
- Conexión a internet para descargar los datos de Yahoo Finance.
- Librerías: `yfinance`, `pandas`, `numpy`, `matplotlib`, `scipy` (listadas en `requirements.txt`).

## Cómo ejecutarlo

### Opción A: Google Colab (sin instalar nada)

1. Haz clic en el botón **Abrir en Colab** de arriba.
2. Si Colab no tiene `yfinance`, ejecuta en una celda `!pip install yfinance`.
3. Ve a **Entorno de ejecución > Ejecutar todas**.

### Opción B: en tu computadora

1. Clona el repositorio:

   ```
   git clone https://github.com/[tu-usuario]/[tu-repositorio].git
   cd [tu-repositorio]
   ```

2. Instala las dependencias:

   ```
   py -m pip install -r requirements.txt
   ```

   En macOS o Linux: `python3 -m pip install -r requirements.txt`.

3. Abre el cuaderno:

   ```
   py -m jupyter notebook ProyectoIPC.ipynb
   ```

4. Ejecuta **todas las celdas en orden**, de la primera a la última.

> **Importante:** el generador de números aleatorios guarda su estado en una variable global. Si ejecutas la celda de Monte Carlo varias veces seguidas, obtendrás resultados distintos. Para repetir el experimento, reinicia el kernel y ejecuta todo desde el principio.

## Datos

- **Fuente:** Yahoo Finance, símbolo `^MXX` (IPC de la Bolsa Mexicana de Valores), descargado con la librería `yfinance`.
- **Columnas:** `Date`, `Open`, `High`, `Low`, `Close`, `Adj Close`, `Volume`. El modelo usa `Close`.
- **Periodo:** desde el 1 de enero de 2021. Los resultados de este README corresponden a datos hasta el 10 de diciembre de 2026.
- **Copia incluida:** `IPC_MEXICO.csv` es la descarga que produjo los resultados reportados.
- **Nota de reproducibilidad:** la descarga se limita con `end="2026-12-11"` (fecha final excluyente) para que cualquier ejecución use exactamente la misma serie. Si se quita ese límite, el cuaderno descarga los datos hasta la fecha en que se ejecuta, oculta otro día y da valores distintos a los de este README. Las pruebas del generador no cambian, porque no dependen de los datos.

## Metodología resumida

1. Descarga y limpieza de los datos; se guarda el CSV.
2. Se oculta el último día para usarlo como prueba.
3. Se implementa el generador congruencial lineal Xₙ₊₁ = (a·Xₙ + c) mod m, con a = 1,664,525, c = 1,013,904,223, m = 2³² y semilla 987,654,321.
4. Se valida el generador con histograma, chi-cuadrada, Kolmogorov-Smirnov, dispersión de pares consecutivos y autocorrelación.
5. Se calculan los rendimientos diarios y se clasifican en tres estados con los percentiles 33 y 67.
6. Se construye la matriz de transición contando transiciones y normalizando por filas.
7. Monte Carlo: 10,000 simulaciones del siguiente estado con el método de la ruleta (CDF acumulada); el precio simulado es P·(1 + rendimiento medio del estado).
8. Se compara el estado y el precio predichos contra el valor real del día oculto.

## Limitaciones

- La evaluación usa un solo día, por lo que no mide la capacidad predictiva real del modelo.
- La cadena es de primer orden y solo usa el rendimiento del día anterior; no incorpora volatilidad, volumen ni variables macroeconómicas.
- Los estados se definen con percentiles de toda la muestra de entrenamiento y los umbrales no se actualizan con el tiempo.
- El precio predicho usa el rendimiento medio de cada estado, lo que concentra la predicción cerca del último cierre.
- Los datos provienen de Yahoo Finance y pueden tener ajustes o faltantes.

## Autor

[Tu nombre] · [Tu universidad] · [Tu correo o LinkedIn]
