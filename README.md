<div align="center">

# OPTIMIZACIÓN NUMÉRICA

### Unidad 3 · Práctica: Solución de Ejercicios de Optimización Numérica con Restricciones

**22 ejercicios · Fundamentos matemáticos · Laboratorio de experimentación · Casos prácticos**

**Python · NumPy · SciPy · SymPy · Pyomo · OR-Tools · Couenne · GLPK · HiGHS · Google Colab · Jupyter / Binder**

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/edtech-mx-ve/optimizacion.numerica.con.restriccion/main?urlpath=lab/tree/Antonio_Toro_Unidad_3_Optimizacion_Numerica_Con_Restricciones_V2_9.ipynb)
[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edtech-mx-ve/optimizacion.numerica.con.restriccion/blob/main/Antonio_Toro_Unidad_3_Optimizacion_Numerica_Con_Restricciones_V2_9.ipynb)

[Repositorio GitHub](https://github.com/edtech-mx-ve/optimizacion.numerica.con.restriccion) · [Notebook de la práctica](Antonio_Toro_Unidad_3_Optimizacion_Numerica_Con_Restricciones_V2_9.ipynb)

</div>

## 1. Presentación y alcance

La práctica corresponde a la Unidad 3 del programa de Optimización. Su propósito es minimizar o maximizar funciones objetivo dentro de una región factible, respetando restricciones de igualdad, desigualdad, cotas e integridad de las variables.

**Institución:** Instituto Internacional de Aguascalientes.  
**Maestría:** Inteligencia Artificial para la Transformación Digital.  
**Programa:** Optimización · Unidad 3.  
**Alumno:** Antonio Nicolás Toro González.  
**Tutor:** Dr. Luis Julián Domínguez Pérez.  
**Fecha:** diciembre de 2026.  
**Versión del notebook:** V2.9.

Se desarrollan 22 ejercicios numerados, organizados en cinco bloques, con fundamentos teóricos, modelos matemáticos, métodos originales, implementación en Python, visualización, validación y conclusiones. El laboratorio permite experimentar con cuatro de los ejercicios.

## 2. Métodos y ejercicios

### I. Ejercicios principales (01–09)

| N.º | Ejercicio | Método | Restricción principal |
|:---|:---|:---|:---|
| 01 | Costo de combustible | Gradiente proyectado | 30–70 mph. |
| 02 | Ganancias por publicidad | Gradiente proyectado | Presupuesto máximo de 40 USD. |
| 03 | Área de un jardín | Eliminación y gradiente proyectado | Perímetro de 20 m. |
| 04 | Minimización cuadrática | Gradiente proyectado | x ≥ 3. |
| 05 | Maximización bilineal | Pyomo / Couenne | 2x + y ≤ 100; no negatividad. |
| 06 | Programación entera | OR-Tools / CP-SAT | Tres desigualdades lineales; variables enteras. |
| 07 | Programación entera mixta | Pyomo / GLPK | Tres desigualdades lineales; variable entera y continua. |
| 08 | Costo de producción | SLSQP | Producción mínima de 10 unidades; A ≤ 2B. |
| 09 | Área de un rectángulo | SLSQP | Perímetro más diagonal ≤ 20 m. |

### II. Ejercicios complementarios (10)

| N.º | Ejercicio | Método | Restricción principal |
|:---|:---|:---|:---|
| 10 | Ganancias agrícolas | Simplex dual | 100 acres en total; máximo 4 para X. |

### III. Problemas prácticos de aplicación (11–12)

| N.º | Ejercicio | Método | Restricción principal |
|:---|:---|:---|:---|
| 11 | Costo de una dieta | Simplex dual | Requisitos nutricionales del modelo y cantidad máxima. |
| 12 | Ganancias de una fábrica | Simplex dual / MILP | Capacidad de maquinaria, mano de obra y producción. |

### IV. Ejemplos matemáticos de fundamentación teórica (13–16)

| N.º | Ejercicio | Método | Restricción principal |
|:---|:---|:---|:---|
| 13 | Igualdad circular | Multiplicadores de Lagrange | x₁² + x₂² = 2. |
| 14 | Desigualdad circular | SLSQP / KKT | x₁² + x₂² ≤ 2. |
| 15 | Problema primal y dual | Simplex dual | Restricciones lineales de ambos modelos. |
| 16 | Efecto Maratos | SQP + SOC | x₁² + x₂² = 1. |

### Laboratorio de experimentación

| Ejercicio | Parámetro modificable |
|:---|:---|
| 01 | Velocidad inicial y paso del gradiente. |
| 08 | Punto inicial de producción. |
| 10 | Cota superior de superficie agrícola de X. |
| 16 | Ángulo inicial de la circunferencia. |

Solo el ejercicio 10 modifica directamente una restricción del modelo desde el laboratorio. Los demás modifican la inicialización o los parámetros del algoritmo.

### V. Casos Prácticos (17–22)

| N.º | Ejercicio | Método | Restricción principal |
|:---|:---|:---|:---|
| 17 | Volumen máximo de una caja sin tapa | Derivación y optimización escalar acotada | 0 ≤ x ≤ 20 cm; lámina de 60 × 40 cm. |
| 18 | Producción Cobb–Douglas | Multiplicadores de Lagrange | Presupuesto de 10.000 USD. |
| 19 | Costos de transporte | Programación lineal HiGHS | Oferta y demanda balanceadas. |
| 20 | Mezcla de cuatro componentes | Proyección afín QR | Dos igualdades de composición. |
| 21 | Costo de generación eléctrica | KKT y bisección | Demanda de 900 MW y cotas de generación. |
| 22 | Clasificación SVM | QP mediante SLSQP | Margen funcional mínimo de 1. |

El caso 17 corresponde al problema 1 de `M5_Mas_modelos_con_restricciones_profesor.ipynb`. Los seis casos prácticos proceden de los problemas 1, 2, 4, 7, 8 y 9 de este notebook; no se repite el modelo del ejercicio 01.

## 3. Resultados de referencia

Los siguientes valores son referencias matemáticas y criterios de comprobación de los modelos del notebook, no resultados de una nueva ejecución remota.

| Ejercicio | Solución o resultado esperado |
|:---|:---|
| 01 | Velocidad ≈ 50 mph; costo ≈ 15. |
| 02 | Inversión de 30 USD; ganancia de 150 USD. |
| 03 | Dimensiones (5, 5) m; área de 25 m². |
| 04 | x = 3; f = 2. |
| 05 | (25, 50); producto máximo ≈ 1250. |
| 06 | Una solución óptima (7, 3, 5); objetivo 35. |
| 07 | (4, 6); objetivo 10. |
| 08 | (6, 4); costo 120. |
| 09 | Lados de 20/(4 + √2) m; área ≈ 13,645 m². |
| 10 | (0, 100) acres; ganancia 7000. |
| 11 | (2, 0) porciones; costo 0,40 USD. |
| 12 | Óptimo continuo (3,6; 2,8), 220 USD; entero (3, 3), 210 USD. |
| 13 y 14 | (−1, −1); objetivo −2. |
| 15 | Óptimos primal y dual de valor 9; brecha nula. |
| 16 | (1, 0); objetivo −1. |
| 17 | Corte ≈ 7,8475 cm; volumen máximo ≈ 8450,4472 cm³; ambas cotas inactivas. |
| 18 | 40 horas-máquina y 120 horas de mano de obra; producción ≈ 773,273. |
| 19 | Oferta y demanda satisfechas; costo óptimo 10.700. |
| 20 | Composición ≈ (28,696; 22,391; 30,652; 18,261) %. |
| 21 | Balance de 900 MW; cotas y condiciones KKT verificadas. |
| 22 | Separador de margen duro; 40 restricciones de margen satisfechas. |

Las soluciones aproximadas se evalúan con las tolerancias específicas del notebook. Una solución factible no es necesariamente óptima; se requieren los certificados adecuados al tipo de problema.

## 4. Enfoque metodológico y fundamentos

**Planteamiento → función objetivo → restricciones → método numérico → implementación → factibilidad y optimalidad → visualización → conclusión.**

La fundamentación teórica reúne 14 métodos, formulaciones y estrategias. El gradiente interviene directamente en el método principal de 12 de los 22 ejercicios (54,5 %), mediante gradiente proyectado, Lagrange, SLSQP, SQP y KKT con bisección. El ejercicio 17 añade derivación analítica y optimización escalar acotada sin derivadas; se comparan las raíces factibles y los extremos del intervalo.

| Método o estrategia | Biblioteca / función principal |
|:---|:---|
| Gradiente proyectado | NumPy: `gradiente_proyectado()` (propia), `np.clip()` |
| Eliminación de variables | Sustitución algebraica y gradiente proyectado |
| Optimización global no lineal | Pyomo: `SolverFactory("couenne")` |
| CP-SAT | OR-Tools: `cp_model.CpSolver()` |
| MILP | Pyomo / SciPy: `SolverFactory("glpk")`, `milp()` |
| SLSQP | SciPy: `minimize(method="SLSQP")` |
| Simplex dual | SciPy: `linprog(method="highs-ds")` |
| Lagrange | SymPy / SciPy: `diff()`, `root()`; `cobb_douglas_18()` (propia) |
| SQP y SOC | NumPy: `linalg.solve()`; `paso16()` (propia) |
| Programación lineal | SciPy: `linprog(method="highs")` |
| Proyección afín | NumPy: `linalg.qr()`, `linalg.solve()` |
| KKT y bisección | NumPy: `clip()`; `despacho_21()` (propia) |
| Optimización escalar acotada | SciPy: `minimize_scalar(method="bounded")`; `resolver_17()`, `df_17()`, `candidatos_17()` (propias) |

KKT es un conjunto de condiciones de optimalidad; SOC y QR son estrategias o herramientas numéricas; MILP y QP son clases de problemas. Couenne, CP-SAT, GLPK y HiGHS son solucionadores.

## 5. Estructura de archivos

```text
optimizacion.numerica.con.restriccion/
├── README.md
├── Antonio_Toro_Unidad_3_Optimizacion_Numerica_Con_Restricciones_V2_9.ipynb
├── requirements.txt
├── runtime.txt
├── apt.txt
└── postBuild
```

| Componente | Aplicación |
|:---|:---|
| NumPy | Cálculo numérico, proyección y álgebra lineal. |
| SciPy | SLSQP, HiGHS, MILP, optimización escalar acotada y búsqueda de raíces. |
| SymPy | Derivación simbólica. |
| pandas / Matplotlib | Tablas y visualización científica. |
| Pyomo / Couenne | Optimización global no lineal. |
| OR-Tools | Programación entera CP-SAT. |
| Pyomo / GLPK | Programación lineal entera mixta. |
| AMPLPy | Instalación y localización de Couenne. |
| IPython / matplotlib-inline | Presentación de resultados en Jupyter. |

`requirements.txt` especifica las dependencias Python directas; `runtime.txt` solicita Python 3.11 a Binder, como en la Unidad 2. Las dependencias transitivas no están fijadas completamente.

Se incorporan únicamente dos archivos adicionales respecto a la Unidad 2: `apt.txt` instala GLPK (`glpk-utils`) y `postBuild` instala Couenne mediante AMPLPy durante la construcción de Binder. El notebook ya verifica funcionalmente los tres motores en su primera celda de código.

## 6. Implementación y ejecución

### 6.1. Binder

Abrir [Ejecutar en Binder](https://mybinder.org/v2/gh/edtech-mx-ve/optimizacion.numerica.con.restriccion/main?urlpath=lab/tree/Antonio_Toro_Unidad_3_Optimizacion_Numerica_Con_Restricciones_V2_9.ipynb). Una vez disponible JupyterLab, seleccionar **Run → Run All Cells**. Las sesiones son temporales; descargar el notebook si se desean conservar los cambios.

### 6.2. Google Colab

Abrir [el notebook en Colab](https://colab.research.google.com/github/edtech-mx-ve/optimizacion.numerica.con.restriccion/blob/main/Antonio_Toro_Unidad_3_Optimizacion_Numerica_Con_Restricciones_V2_9.ipynb), utilizar CPU y seleccionar **Entorno de ejecución → Ejecutar todas**. Mantener:

```python
instalar_dependencias = True
exigir_solucionador_original = True
```

La primera celda instala los componentes ausentes y verifica Couenne, CP-SAT y GLPK. Si solicita reiniciar la sesión por cambios de bibliotecas, reiniciar y ejecutar nuevamente las celdas.

### 6.3. JupyterLab local

En PowerShell, desde la raíz del repositorio y con Python 3.11 instalado:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m amplpy.modules install couenne
.\.venv\Scripts\python.exe -m pip install jupyterlab
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m jupyterlab
```

Instalar también GLPK para Windows desde una distribución confiable y añadir el directorio de `glpsol.exe` al PATH antes de ejecutar el notebook. `apt.txt` y `postBuild` se aplican automáticamente en Binder, no en Windows. Comprobar la disponibilidad de los binarios en la plataforma local.

### 6.4. Verificación

La V2.9 contiene 88 celdas, 29 de código, 22 ejercicios y 58 pruebas unitarias definidas. En modo estricto, el resultado esperado de la preparación es:

```text
Couenne: OPERATIVO
CP-SAT: OPERATIVO
GLPK: OPERATIVO
Modo: original obligatorio
```

El notebook V2.9 reemplaza el ejercicio 17 duplicado, conserva los otros 21 ejercicios y no contiene salidas guardadas. La V2.4 registra históricamente 58 pruebas satisfactorias, pero esa ejecución antecede al nuevo ejercicio 17. En una ejecución local de control de V2.9 (sin instalar dependencias y en modo alternativo explícito) se registraron 22 ejercicios, 57 pruebas satisfactorias, 0 fallos, 0 errores y 1 prueba omitida: la comprobación de los tres motores originales. La construcción de Binder y la ejecución integral estricta todavía no se han comprobado. El archivo entregado conserva el modo original obligatorio.

## 7. Publicación

Repositorio público de destino: [https://github.com/edtech-mx-ve/optimizacion.numerica.con.restriccion](https://github.com/edtech-mx-ve/optimizacion.numerica.con.restriccion), rama `main`. Publicar los seis archivos en la raíz, conservando el nombre del notebook.

Desde la carpeta del repositorio clonado, después de extraer los seis archivos de la V2.9, retirar el notebook V2.8 si todavía está presente para evitar dos versiones publicadas:

```powershell
if (Test-Path "Antonio_Toro_Unidad_3_Optimizacion_Numerica_Con_Restricciones_V2_8.ipynb") {
    git rm -- "Antonio_Toro_Unidad_3_Optimizacion_Numerica_Con_Restricciones_V2_8.ipynb"
}
git add .
git add --chmod=+x postBuild
git status
git branch -M main
git commit -m "Unidad 3 V2.9 - Actualizar ejercicio 17 y README"
git push -u origin main
```

El directorio `.git` se crea al clonar el repositorio de la Unidad 3. No copiar el `.git` de la Unidad 2. Después de publicar, comprobar los enlaces de Colab y Binder. No publicar entornos virtuales, secretos ni cachés.

Documentación: [Binder](https://mybinder.readthedocs.io/en/latest/) · [repo2docker](https://repo2docker.readthedocs.io/en/latest/config_files/) · [Couenne](https://dev.ampl.com/solvers/couenne/index.html).

## 8. Limitaciones y uso académico

- Los métodos originales de los ejercicios 05, 06 y 07 requieren Couenne, CP-SAT y GLPK. El modo estricto impide su sustitución.
- El ejercicio 17 supone plegado ideal de la lámina, sin espesor ni pérdidas de fabricación. La variante entera del 12 y el dual del 15 son registros complementarios.
- El ejercicio 16 utiliza una aproximación de Hessiana identidad con finalidad didáctica.
- En el ejercicio 20 la no negatividad se verifica para los datos del ejemplo, pero no se impone como restricción explícita de la proyección.
- La SVM utiliza datos sintéticos y no demuestra capacidad predictiva fuera de muestra.
- Los resultados corresponden a modelos académicos, no a recomendaciones nutricionales, industriales, energéticas o crediticias reales.

Revisar la autorización para publicar los materiales de clase y los datos personales incluidos en el notebook.

## 9. Referencias de consulta

**Material de clase y casos prácticos:**

- Domínguez Pérez, L. J. (2026). *Optimización numérica: Unidad 3. Optimización con restricciones* [Material de clase].
- `codigoparaconrestricciones.zip`, `EjerciciosCONrestricciones.txt` y `ProblemasCONrestricciones.txt`.
- `optimizacion.ipynb`, fuente de los ejercicios principales; `M5_Mas_modelos_con_restricciones_profesor.ipynb`, problemas 1, 2, 4, 7, 8 y 9, fuente del bloque V.

**Fundamentos matemáticos:**

- Nocedal, J., & Wright, S. J. (2006). *Numerical Optimization* (2.ª ed.). Springer.
- Boyd, S., & Vandenberghe, L. (2004). *Convex Optimization*. Cambridge University Press.

Las referencias ampliadas se incluyen en el apartado **Referencias de consulta** del notebook.

**Documentación computacional:** [SciPy Optimize](https://docs.scipy.org/doc/scipy/reference/optimize.html) · [NumPy](https://numpy.org/doc/stable/) · [SymPy](https://docs.sympy.org/) · [Pyomo](https://pyomo.readthedocs.io/) · [OR-Tools](https://developers.google.com/optimization) · [Couenne](https://github.com/coin-or/Couenne) · [GLPK](https://www.gnu.org/software/glpk/).

---

<div align="center">

**OPTIMIZACIÓN NUMÉRICA · Unidad 3**

*Fundamentación matemática, implementación computacional y validación de soluciones con restricciones.*

</div>
