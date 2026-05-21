# Taller 3 — Análisis Avanzado de Datos

Solución del Taller 3 del curso de **Análisis Avanzado de Datos**.
Cubre familia exponencial, regresión logística sobre Heart Disease (UCI),
comparación de modelos de incumplimiento crediticio e imputación EM.

## Contenido

| Archivo | Descripción |
|---|---|
| `Taller3.Rmd` | Documento R Markdown con la solución completa |
| `Taller3.html` | Reporte HTML renderizado (ver online vía GitHub Pages) |
| `processed.cleveland.data` | Dataset Heart Disease UCI (Cleveland) |
| `AAD-taller03.xlsx` | Datos de incumplimiento crediticio |
| `README_R.md` | Guía detallada de la apropiada ejecución en RStudio |

## Estructura del análisis

1. **Problema 1** — Demostración de pertenencia a familia exponencial
   (Bernoulli, Normal, Poisson) con derivación de $h(x), t(x), \eta(\theta), a(\theta)$.
2. **Problema 2** — Regresión logística sobre Heart Disease:
   imputación por mediana, distribuciones bivariadas, modelo bivariado calculado
   manualmente desde tabla de contingencia, modelo multivariado con test de Wald,
   ROC y métricas de desempeño.
3. **Problema 3** — Comparación de modelos crediticios mediante AUC, Gini, KS,
   Brier score y test estadístico de DeLong.
4. **Problema 4** — Repetición del Problema 2 con imputación EM y comparación
   de resultados con la imputación por mediana.

## Ejecución

### Requisitos

- R ≥ 4.2
- Paquetes: `tidyverse`, `readxl`, `pROC`, `knitr`, `kableExtra`,
  `mice`, `broom`, `scales`

### Para reproducir el análisis

```r
# Instalar dependencias (solo la primera vez)
install.packages(c("tidyverse", "readxl", "pROC", "knitr",
                   "kableExtra", "mice", "broom", "scales"))

# Renderizar el reporte HTML
rmarkdown::render("Taller3.Rmd")
```

O desde terminal:

```bash
Rscript -e "rmarkdown::render('Taller3.Rmd')"
```

## Resultados principales

- **Heart Disease (P2)**: AUC = 0.940 con modelo logístico multivariado;
  variables significativas: `sex`, `cp`, `slope`, `ca`, `thal`, `trestbps`.
- **Modelos crediticios (P3)**: Modelo A (AUC = 0.61) supera estadísticamente
  al Modelo B (AUC = 0.32, invertido) según test de DeLong (p < 0.0001).
- **Imputación EM vs mediana (P4)**: diferencia de AUC < 0.003;
  ambas estrategias producen conclusiones equivalentes con tan pocos `NA`.
