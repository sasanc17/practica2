# Herramienta Epidemiológica Dual (R + Stata)

**Práctica II — Software para la Gestión de Bases de Datos (Temas 9 y 10)**
**Repositorio:** <https://github.com/clausuan/practica2> 

## 1. Descripción y objetivo

`epi2x2` calcula los indicadores de rendimiento diagnóstico y de asociación a partir de una tabla de contingencia 2 × 2. La misma herramienta está implementada dos veces, con los mismos métodos estadísticos:

- un **paquete de R** (`epi2x2`), instalable desde GitHub;
- un **comando de Stata** (`epi2x2`), instalable con `net install`.

Ambas implementaciones reciben los cuatro recuentos de la tabla y devuelven los mismos indicadores. Sus resultados coinciden hasta el cuarto decimal y se han contrastado con una referencia externa (`epiR`).

La tabla de entrada es:

| | Enfermo / evento (D+) | Sano / no evento (D−) |
|---|:---:|:---:|
| **Prueba positiva (T+)** | VP | FP |
| **Prueba negativa (T−)** | FN | VN |

## 2. Organización del repositorio

```text
practica2/
├── R/epi2x2.R              # Función principal de R
├── man/epi2x2.Rd           # Ayuda de la función (se genera con roxygen2)
├── DESCRIPTION             # Metadatos del paquete de R
├── NAMESPACE               # Funciones exportadas (generado)
├── stata/
│   ├── epi2x2.ado          # Comando de Stata
│   ├── epi2x2.sthlp        # Ayuda del comando (help epi2x2)
│   ├── epi2x2.pkg          # Lista de archivos para net install
│   └── stata.toc           # Índice de instalación de Stata
├── validacion/             # Scripts y resultados de las pruebas (ver apartado 8)
├── LICENSE, LICENSE.md     # Licencia MIT
├── .Rbuildignore
├── .gitignore
└── README.md
```

## 3. Instalación y carga

### R

Desde una sesión de R con conexión a Internet:

```r
install.packages("remotes")
remotes::install_github("clausuan/practica2")
library(epi2x2)
```

### Stata

Desde una sesión de Stata (versión 14 o superior) con conexión a Internet:

```stata
net install epi2x2, from("https://raw.githubusercontent.com/clausuan/practica2/main/stata/") replace
help epi2x2
```

Si ya había una versión instalada, se puede quitar antes con `ado uninstall epi2x2`.

## 4. Argumentos y resultados

### Argumentos de entrada

| Argumento | Significado | Posición en la tabla |
|---|---|---|
| `vp` / `VP` | Verdaderos positivos | Prueba positiva, enfermo |
| `fp` / `FP` | Falsos positivos | Prueba positiva, sano |
| `fn` / `FN` | Falsos negativos | Prueba negativa, enfermo |
| `vn` / `VN` | Verdaderos negativos | Prueba negativa, sano |

El orden es siempre **VP, FP, FN, VN**. Los cuatro deben ser números enteros mayores o iguales que 0.

- En R también existe `conf_level` (por defecto `0.95`), un número entre 0 y 1.
- En Stata, la opción `level(#)` (por defecto `95`) toma un valor entre 0 y 100.

### Resultados en R

`epi2x2()` devuelve un `data.frame` con una fila por indicador y las columnas:

| Columna | Contenido |
|---|---|
| `indicador` | `sensibilidad`, `especificidad`, `vpp`, `vpn`, `lr_pos`, `lr_neg`, `or`, `youden` |
| `estimador` | Estimación puntual |
| `ic_inf`, `ic_sup` | Límites del IC al 95 %. Son `NA` en `lr_pos`, `lr_neg` y `youden`, porque no se solicita su IC |

### Resultados en Stata

El comando muestra una tabla en pantalla y guarda en `r()` los siguientes escalares, que pueden recuperarse con `return list`:

| Resultado | Contenido |
|---|---|
| `r(vp)`, `r(fp)`, `r(fn)`, `r(vn)`, `r(level)` | Datos de entrada y nivel de confianza |
| `r(sens)`, `r(sens_lb)`, `r(sens_ub)` | Sensibilidad e IC |
| `r(spec)`, `r(spec_lb)`, `r(spec_ub)` | Especificidad e IC |
| `r(ppv)`, `r(ppv_lb)`, `r(ppv_ub)` | VPP e IC |
| `r(npv)`, `r(npv_lb)`, `r(npv_ub)` | VPN e IC |
| `r(lr_pos)`, `r(lr_neg)` | LR+ y LR− |
| `r(or)`, `r(or_lb)`, `r(or_ub)` | Odds ratio diagnóstico e IC |
| `r(youden)` | Índice de Youden |

Los indicadores no definidos se devuelven como `NA` en R y como valor perdido (`.`) en Stata.

## 5. Ejemplos de uso

Caso clínico del enunciado: `VP = 11`, `FP = 34`, `FN = 2`, `VN = 294`.

### R

```r
library(epi2x2)
resultado <- epi2x2(vp = 11, fp = 34, fn = 2, vn = 294)
print(resultado, digits = 7)
```

```text
      indicador  estimador     ic_inf      ic_sup
1  sensibilidad  0.8461538  0.5776537   0.9567418
2 especificidad  0.8963415  0.8586379   0.9248688
3           vpp  0.2444444  0.1423548   0.3867338
4           vpn  0.9932432  0.9757029   0.9981451
5        lr_pos  8.1628959         NA          NA
6        lr_neg  0.1716379         NA          NA
7            or 47.5588235 10.1154554 223.6025571
8        youden  0.7424953         NA          NA
```

### Stata

```stata
epi2x2 11 34 2 294
return list
display r(sens)
```

```text
Indicadores (IC de Wilson al 95% para proporciones)
--------------------------------------------------------------
Indicador           Estimador        IC inf      IC sup
--------------------------------------------------------------
Sensibilidad           0.8462        0.5777      0.9567
Especificidad          0.8963        0.8586      0.9249
VPP                    0.2444        0.1424      0.3867
VPN                    0.9932        0.9757      0.9981
LR+                    8.1629             .           .
LR-                    0.1716             .           .
OR (Woolf)            47.5588       10.1155    223.6026
Youden (J)             0.7425             .           .
--------------------------------------------------------------
```

## 6. Indicadores y métodos estadísticos

| Indicador | Fórmula | IC implementado |
|---|---|---|
| Sensibilidad (Se) | VP / (VP + FN) | Wilson (score) |
| Especificidad (Sp) | VN / (VN + FP) | Wilson (score) |
| Valor predictivo positivo (VPP) | VP / (VP + FP) | Wilson (score) |
| Valor predictivo negativo (VPN) | VN / (VN + FN) | Wilson (score) |
| Razón de verosimilitud positiva (LR+) | Se / (1 − Sp) | No solicitado |
| Razón de verosimilitud negativa (LR−) | (1 − Se) / Sp | No solicitado |
| Odds ratio diagnóstico (OR) | (VP · VN) / (FP · FN) | Woolf (escala logarítmica) |
| Índice de Youden (J) | Se + Sp − 1 | No solicitado |

**Intervalo de Wilson.** Para una proporción `x/n` y el cuantil normal `z` del nivel elegido (1,96 al 95 %):

```text
centro  = (x + z²/2) / (n + z²)
mitad   = z / (n + z²) · sqrt( x(n − x)/n + z²/4 )
IC      = [ max(0, centro − mitad), min(1, centro + mitad) ]
```

Es el intervalo que devuelve `prop.test(x, n, correct = FALSE)` en R.

**Intervalo del OR (Woolf).** Con las cuatro celdas positivas:

```text
SE(log OR) = sqrt( 1/VP + 1/FP + 1/FN + 1/VN )
IC         = exp( log(OR) ± z · SE(log OR) )
```

### Justificación metodológica

- **Wilson frente a Wald.** El intervalo de Wald funciona mal con tamaños pequeños o proporciones cercanas a 0 o 1, algo habitual en estas tablas (por ejemplo, 11 de 13 enfermos detectados, o un VPN de 0,99). Wilson tiene mejor cobertura y no produce límites fuera de [0, 1] (Brown, Cai y DasGupta, 2001).
- **Wilson frente al exacto de Clopper-Pearson.** Se eligió Wilson porque su cobertura media se acerca más al nivel nominal y los intervalos son menos conservadores. Se calcula con una fórmula cerrada, sencilla de replicar con exactitud en R y en Stata.
- **OR con Woolf.** Es el método estándar para el IC del odds ratio, apoyado en la normalidad asintótica de log(OR). Si alguna celda es cero, no es estimable.
- **LR y Youden sin IC.** El enunciado solo solicita su estimación puntual.
- **Mismos métodos en ambos lenguajes.** R y Stata usan fórmulas idénticas y no redondean los valores intermedios, lo que permite la concordancia hasta el cuarto decimal.

## 7. Validación de argumentos y casos límite

**Entradas no válidas (error en ambos lenguajes).**

- Valores que no son numéricos (texto), ausentes (`NA`, `.`), infinitos o negativos.
- Valores no enteros (por ejemplo, `1.5`).
- En R, argumentos con longitud distinta de 1. En Stata, un número de argumentos distinto de 4.
- Tabla vacía (los cuatro recuentos iguales a 0).
- Nivel de confianza fuera de rango.

**Resultados no definidos (se devuelven como `NA` en R y `.` en Stata, con un aviso).**

| Situación | Efecto |
|---|---|
| `VP + FN = 0` | Sensibilidad y su IC no definidos (y, por tanto, LR+, LR− y Youden) |
| `VN + FP = 0` | Especificidad y su IC no definidos (y, por tanto, LR+, LR− y Youden) |
| `VP + FP = 0` | VPP y su IC no definidos |
| `VN + FN = 0` | VPN y su IC no definidos |
| `FP = 0` | LR+ no definida (división por cero) |
| `VN = 0` | LR− no definida (especificidad igual a cero) |
| Alguna celda igual a 0 | OR y su IC no definidos |

**Criterios.**

- No se aplica ninguna corrección de continuidad (como Haldane-Anscombe), para no alterar las estimaciones. Cuando una medida no está definida, se informa en lugar de modificar los datos.
- Se devuelve un valor perdido en lugar de `Inf`, para que la salida sea finita y común a R y Stata. En algunas tablas, el valor matemático ampliado de una LR sería infinito.
- R emite un aviso general (`Algún indicador no está definido`). Stata indica además cuál es el indicador afectado. El comportamiento es el mismo.

## 8. Pruebas y validación

La carpeta `validacion/` contiene los scripts y los resultados de las pruebas:

| Archivo | Contenido |
|---|---|
| `comprobacion.R` | Ejecuta los 12 escenarios en R y guarda `resultados_R.csv` |
| `comprobacion.do` | Ejecuta los mismos 12 escenarios en Stata y guarda `resultados_Stata.csv` y `comprobacion_stata.log` |
| `comparacion.R` | Compara R y Stata a 4 decimales y guarda `comparacion_R_vs_Stata.csv` |
| `validacion_externa.R` | Compara `epi2x2()` con `epiR::epi.tests()` y guarda `validacion_externa_epiR.csv` |
| `escenarios.csv` | Lista de escenarios de prueba |

### Escenarios evaluados

| N.º | Escenario | VP, FP, FN, VN | Resultado (R y Stata) |
|---|---|---|---|
| 1 | Caso clínico común | 11, 34, 2, 294 | Resultados normales |
| 2 | `VP = 0` | 0, 5, 3, 10 | OR no definido; aviso |
| 3 | `FP = 0` | 5, 0, 3, 10 | LR+ y OR no definidos; aviso |
| 4 | `FN = 0` | 5, 3, 0, 10 | OR no definido; aviso |
| 5 | `VN = 0` | 5, 3, 2, 0 | LR− y OR no definidos; aviso |
| 6 | Tabla vacía | 0, 0, 0, 0 | Error |
| 7 | Valor negativo | −1, 3, 2, 10 | Error |
| 8 | No entero | 1.5, 3, 2, 10 | Error |
| 9 | Valor ausente | NA, 3, 2, 10 | Error |
| 10 | Texto | "abc", 3, 2, 10 | Error |
| 11 | Tabla balanceada | 10, 10, 10, 10 | OR = 1, LR = 1, Youden = 0 |
| 12 | Recuentos grandes | 1 000 000, 2 000 000, 3 000 000, 4 000 000 | Resultados normales |

### Comparación R frente a Stata

En los 12 escenarios, R y Stata coinciden: los mismos casos dan error y los mismos indicadores quedan sin definir. En los 18 valores numéricos comparados (estimaciones y límites de IC), todos coinciden hasta el cuarto decimal. La mayor diferencia absoluta observada es del orden de 10⁻¹¹, debida solo a que Stata exporta 12 cifras significativas. El detalle está en `validacion/comparacion_R_vs_Stata.csv`.

### Referencia externa: `epiR`

Se contrastó `epi2x2()` con `epiR::epi.tests(..., method = "wilson")` (versión 3.0.2), sobre 9 tablas diferentes que incluyen el caso clínico. En cada una se compararon 18 valores: estimaciones e IC de sensibilidad, especificidad, VPP, VPN y OR, junto con LR+, LR− y Youden. **Coinciden todos hasta el cuarto decimal**, con una diferencia máxima de 2·10⁻¹⁶. El detalle está en `validacion/validacion_externa_epiR.csv`.

### Cómo reproducirlo

En R, desde la carpeta `validacion/` (el script instala el paquete desde GitHub si no está):

```r
setwd("validacion")
source("comprobacion.R")
```

En Stata, desde la misma carpeta:

```stata
cd "validacion"
do comprobacion.do
```

Después, en R, la comparación entre ambos lenguajes y con `epiR` (requiere el paquete `epiR`):

```r
source("comparacion.R")
source("validacion_externa.R")
```

## 9. Autores y control de versiones

El proyecto se ha desarrollado con Git y GitHub. El historial de commits permite ver la evolución del trabajo y las aportaciones de cada integrante, con su propia cuenta.

| Apellidos, nombre | Usuario de GitHub |
|---|---|
| (por completar) | `@usuario` |

Flujo de trabajo: `git pull` antes de empezar, cambios en archivos o secciones distintas para cada persona, y `git add`, `git commit` y `git push` al terminar.

## 10. Referencias

- Brown, L. D., Cai, T. T. y DasGupta, A. (2001). Interval estimation for a binomial proportion. *Statistical Science*, 16(2), 101–133. <https://doi.org/10.1214/ss/1009213286>
- Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference. *Journal of the American Statistical Association*, 22(158), 209–212.
- Woolf, B. (1955). On estimating the relation between blood group and disease. *Annals of Human Genetics*, 19(4), 251–253.
- Glas, A. S., Lijmer, J. G., Prins, M. H., Bonsel, G. J. y Bossuyt, P. M. M. (2003). The diagnostic odds ratio: a single indicator of test performance. *Journal of Clinical Epidemiology*, 56(11), 1129–1135.
- Deeks, J. J. y Altman, D. G. (2004). Diagnostic tests 4: likelihood ratios. *BMJ*, 329, 168–169.
- Youden, W. J. (1950). Index for rating diagnostic tests. *Cancer*, 3(1), 32–35.
- Stevenson, M. y colaboradores. *epiR: Tools for the Analysis of Epidemiological Data* (paquete de R). <https://cran.r-project.org/package=epiR>
- StataCorp. *Stata Base Reference Manual: `net`* y *`ci`* (intervalos de confianza para proporciones).
