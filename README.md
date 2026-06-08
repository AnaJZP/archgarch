# 📊 Modelos de Volatilidad Condicional — Familia ARCH-GARCH

> **Autora:** Ana Lorena Jiménez Preciado · Econometría Financiera

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AnaJZP/archgarch/blob/main/ARCH_GARCH_Volatilidad_v2.ipynb)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ¿Qué es este repositorio?

Implementación pedagógica y comparativa de los modelos de **heterocedasticidad condicional** más utilizados en econometría financiera, aplicados a rendimientos reales del **IPC (^MXX)** y otros activos.

Cada modelo captura un aspecto distinto de la **dinámica de volatilidad** observada en los mercados financieros: clustering, persistencia, colas pesadas y efecto leverage.

---

## 🧮 Modelos incluidos

| Modelo | Ecuación de varianza | Asimetría | Referencia |
|--------|---------------------|-----------|-----------|
| **ARCH(p)** | $\sigma_t^2 = \omega + \sum \alpha_i \varepsilon_{t-i}^2$ | ✗ | Engle (1982) |
| **GARCH(p,q)** | $\sigma_t^2 = \omega + \sum \alpha_i \varepsilon_{t-i}^2 + \sum \beta_j \sigma_{t-j}^2$ | ✗ | Bollerslev (1986) |
| **EGARCH(p,o,q)** | $\ln\sigma_t^2 = \omega + \sum \beta_i \ln\sigma_{t-i}^2 + \sum \alpha_j g(z_{t-j})$ | ✓ continua | Nelson (1991) |
| **TGARCH(p,o,q)** | $\sigma_t = \omega + \sum \alpha_i\|\varepsilon_{t-i}\| + \sum \gamma_k I_{t-k}\|\varepsilon_{t-k}\| + \sum \beta_j \sigma_{t-j}$ | ✓ umbral | Zakoian (1994) |
| **GJR-GARCH(p,o,q)** | $\sigma_t^2 = \omega + \sum \alpha_i \varepsilon_{t-i}^2 + \sum \gamma_k I_{t-k}\varepsilon_{t-k}^2 + \sum \beta_j \sigma_{t-j}^2$ | ✓ indicadora | GJR (1993) |

### Distribuciones para $z_t$

| Distribución | Parámetros extra | Cuándo usar |
|---|---|---|
| **Normal** | — | Residuos sin colas pesadas |
| **t-Student** | $\nu$ (gl) | Crisis frecuentes, curtosis > 3 |
| **Skew-t** | $\nu$, $\lambda$ | Colas pesadas + asimetría |

---

## 📁 Estructura del repositorio

```
archgarch/
├── ARCH_GARCH_Volatilidad_v2.ipynb   # Notebook principal (mejorado)
├── archgarch_explainer.html           # App interactiva (GitHub Pages)
├── README.md
└── requirements.txt
```

---

## 🚀 Instalación rápida

```bash
git clone https://github.com/AnaJZP/archgarch.git
cd archgarch
pip install -r requirements.txt
jupyter notebook ARCH_GARCH_Volatilidad_v2.ipynb
```

### `requirements.txt`
```
arch>=6.0
yfinance>=0.2
plotly>=5.0
statsmodels>=0.14
scikit-learn>=1.3
scipy>=1.11
matplotlib>=3.7
pandas>=2.0
numpy>=1.24
```

---

## 📓 Contenido del Notebook

1. **Definiciones matemáticas** — fórmulas LaTeX con restricciones y propiedades
2. **Ejemplos numéricos** — cálculo paso a paso para el IPC con valores concretos
3. **Distribuciones de $z_t$** — visualización y QQ-plots comparativos
4. **Datos reales** — descarga automática vía `yfinance`, estadísticas descriptivas
5. **Búsqueda en grilla** — ajuste de todos los modelos × distribuciones × órdenes
6. **Diagnósticos de residuos** — Ljung-Box, ARCH-LM, Jarque-Bera, ACF de $z_t^2$
7. **Parámetros estimados** — tabla con significancia estadística e interpretación
8. **News Impact Curve** — visualización del efecto leverage por modelo
9. **Comparativo de pronósticos** — métricas RMSE, MAE, QLIKE fuera de muestra
10. **Pronóstico multi-horizonte** — $\hat{\sigma}_{T+h|T}$ con VaR derivado

---

## 🔍 Validaciones implementadas

| Test | ¿Qué detecta? | H₀ |
|------|--------------|-----|
| **Ljung-Box** (sobre $z_t$) | Autocorrelación en residuos | No autocorrelación |
| **Ljung-Box** (sobre $z_t^2$) | ARCH effects residuales | No autocorrelación en cuadrados |
| **ARCH-LM** | Heterocedasticidad condicional residual | No ARCH effects |
| **Jarque-Bera** | Normalidad de $z_t$ | Distribución normal |

---

## 📐 Medidas de error fuera de muestra

| Métrica | Fórmula | Interpretación |
|---------|---------|---------------|
| **RMSE** | $\sqrt{\frac{1}{T}\sum(\sigma_t - \hat\sigma_t)^2}$ | Error cuadrático promedio |
| **MAE** | $\frac{1}{T}\sum\|\sigma_t - \hat\sigma_t\|$ | Error absoluto promedio |
| **QLIKE** | $\frac{1}{T}\sum\left[\ln\hat\sigma_t^2 + \frac{\sigma_t^2}{\hat\sigma_t^2}\right]$ | Patton (2011); robusta a proxies ruidosas |

---

## 🌐 Visualizador interactivo

Abre [`archgarch_explainer.html`](https://anajzp.github.io/archgarch/archgarch_explainer.html) en tu navegador para explorar los modelos de forma interactiva.

---

## 📚 Referencias

- Engle, R. F. (1982). *Autoregressive Conditional Heteroscedasticity with Estimates of the Variance of United Kingdom Inflation.* Econometrica, 50(4), 987–1007.
- Bollerslev, T. (1986). *Generalized Autoregressive Conditional Heteroskedasticity.* Journal of Econometrics, 31(3), 307–327.
- Nelson, D. B. (1991). *Conditional Heteroskedasticity in Asset Returns: A New Approach.* Econometrica, 59(2), 347–370.
- Zakoian, J.-M. (1994). *Threshold Heteroskedastic Models.* Journal of Economic Dynamics and Control, 18(5), 931–955.
- Glosten, L. R., Jagannathan, R., & Runkle, D. E. (1993). *On the Relation between the Expected Value and the Volatility of the Nominal Excess Return on Stocks.* Journal of Finance, 48(5), 1779–1801.
- Patton, A. J. (2011). *Volatility Forecast Comparison Using Imperfect Volatility Proxies.* Journal of Econometrics, 160(1), 246–256.

---

*Repositorio de apoyo para el curso de Econometría Financiera.*
