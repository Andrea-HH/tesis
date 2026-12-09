# Tesis ENASEM — Pensiones y apoyos económicos en la vejez en México

**Título vigente:** *Pensiones y apoyos económicos en la vejez en México: recepción, incorporación y poder adquisitivo en ENASEM, 2001–2021.* Tesis del Programa de Honores en Actuaría, Universidad de las Américas Puebla. Autora: Andrea Hernández Huerta. Director: Dr. Rubén Blancas Rivera. Otoño de 2026.

**Entrega vigente (9 de diciembre de 2026):**

| | PDF (en la raíz del repositorio) | LaTeX (carpeta propia) |
|---|---|---|
| **Tesis v3** (178 páginas, siete capítulos y tres apéndices) | [Tesis_Andrea_Hernandez_v3.pdf](Tesis_Andrea_Hernandez_v3.pdf) | [manuscrito/](manuscrito/README.md) |
| **Presentación v5** (34 diapositivas) | [Presentacion_Tesis_v5.pdf](Presentacion_Tesis_v5.pdf) | [presentacion/](presentacion/main.tex) |

Cada carpeta LaTeX se sube tal cual a Overleaf y compila con pdfLaTeX.

La versión v3 incorpora la retroalimentación de la revisión y las correcciones de la presentación v5: contexto demográfico con CONAPO y pirámide INEGI 1990–2025 (sección 1.1), alcance del estudio (1.5), definición de persona–ronda (5.1), razón por la que no se usan factores de expansión (5.2), distinción entre proporción y tasa con una aproximación por años-persona (ecuación 5.14 y cuadro 6.5), dirección del sesgo de los IC por folio y significado de los intervalos $[0,0]$ (5.7, 5.9 y 7.6), conclusiones y balance de hipótesis más concretos (7.1 y 7.3), y Resumen/Abstract alineados. No se rehicieron análisis ni se cambiaron estimaciones; la tasa por años-persona se calcula con los conteos ya publicados del cuadro 6.4. El Informe General de 204 páginas se conserva.

### Pregunta central vigente

> ¿Cómo se relacionan la recepción previa y las características socioeconómicas de las personas mayores observadas en ENASEM con su incorporación a pensiones y apoyos y con los montos que reciben posteriormente?

**Tres ejes:** (1) quién declara recepción propia por ronda (vía pensionaria K, apoyo público adicional A y su unión); (2) quién se incorpora, desde ambas negativas basales o con la otra vía ya declarada, y quién continúa; (3) cuánto recibe después, en pesos reales de septiembre de 2026, con cambios de las mismas personas y la razón prestación/Línea de Pobreza por Ingresos. Población principal: entrevistas directas de 60 años o más, sin ponderación nacional. Las hipótesis H1–H3 se evalúan por vía y ventana con comparabilidad documentada.

**Resultado central:** en 2012–2015, única ventana conjunta admitida, 2,188 de 3,846 personas reobservadas clasificables que negaban ambas vías al inicio declaran alguna al final (56.89%; 47.65% sobre la cohorte basal de 4,592). Mayor recepción no equivale a mayor monto: en 2021 la unión K/A es 73.35% sin escolaridad y 66.10% con 10+ años, pero la mediana real K es 4,033.70 y 16,316.67 pesos, respectivamente.


## Contenido del repositorio

| Necesito | Ubicación |
|---|---|
| Tesis v3: PDF · LaTeX | [Tesis_Andrea_Hernandez_v3.pdf](Tesis_Andrea_Hernandez_v3.pdf) · [manuscrito/](manuscrito/README.md) |
| Presentación v5: PDF · LaTeX | [Presentacion_Tesis_v5.pdf](Presentacion_Tesis_v5.pdf) · [presentacion/](presentacion/main.tex) |
| Todos los resultados académicos, tablas y figuras | [Informe General](resultados/INFORME_GENERAL.md) ([PDF](resultados/INFORME_GENERAL.pdf)) · resultados/figuras/ |
| Notebooks de análisis | notebooks/ (ver cuadro siguiente) |
| Definiciones, contratos y metadatos | diccionarios/ |
| Bibliografía de la tesis (APA 7) · catálogo documental | [bibliografia_apa7.tex](manuscrito/bibliografia_apa7.tex) · [referencias.bib](investigacion/referencias.bib) |
| Notas documentales y antecedentes | investigacion/notas/ |
| Código reutilizable, ejecución y pruebas | src/tesis_enasem/ · scripts/ · tests/ |

Los microdatos de ENASEM no se publican: data/raw/, data/interim/ y data/processed/ existen solo en local.

| Notebook | Contenido |
|---|---|
| [01](notebooks/01_INTEGRACION.ipynb) | Integración longitudinal: 17 uniones, puentes, claves y validaciones |
| [02](notebooks/02_EDA_COMPLETO.ipynb) | EDA completo, pensiones y trayectorias |
| [03](notebooks/03_PENSIONES_SALUD_COGNICION.ipynb) | Pensiones, salud, cognición y funcionalidad (antecedente) |
| [04](notebooks/04_TRAYECTORIAS_PENSIONES_SALUD.ipynb) | Trayectorias de pensiones y salud mental (antecedente) |
| [05](notebooks/05_PENSIONES_MORTALIDAD_SELECCION.ipynb) | Mortalidad registrada y selección longitudinal |
| [06](notebooks/06_COBERTURA_PROTECCION_ECONOMICA.ipynb) | Cobertura y monto de las vías de protección económica |
| [07](notebooks/07_POLITICAS_MONTOS_SUFICIENCIA.ipynb) | Políticas, montos reales (INPC) y referencia LPI |
| [08](notebooks/08_TRANSICIONES_MONTOS_PENSIONARIOS.ipynb) | Transiciones de recepción y montos |
| [09](notebooks/09_INCORPORACION_PROTECCION_PROPIA.ipynb) | Incorporación, situación basal y montos posteriores (análisis central) |
| [10](notebooks/10_CALIDAD_ESTADISTICA_DIVULGACION.ipynb) | Calidad estadística, soporte y control de divulgación |

## Instalación y uso

Python >=3.11:

```bash
python -m pip install pandas numpy scipy matplotlib seaborn scikit-learn statsmodels pyarrow pytest nbformat markdown-it-py pymupdf jupyterlab
export PYTHONPATH=src
python -m pytest -q                      # pruebas sintéticas, sin microdatos
python scripts/validate_notebooks.py
python scripts/validate_manuscript.py
python scripts/compile_manuscript.py     # tesis → manuscrito/build/main.pdf (copiar a la raíz como PDF vigente)
python scripts/build_report_pdf.py       # Informe General → PDF
```

La tesis también compila en Overleaf (carpeta `manuscrito/`, pdfLaTeX) y la presentación igual (carpeta `presentacion/`).

## Reglas de trabajo

- Resultados nuevos: un notebook numerado en notebooks/ que reutilice src/ y aporte su síntesis al Informe General; actualizar a la vez el capítulo pertinente.
- Un capítulo completo por archivo en manuscrito/capitulos/; cuadros exportados en manuscrito/tablas/ y figuras en manuscrito/figuras/; recompilar el PDF tras cambiar fuentes.
- Solo se publican las rutas de diccionarios/cierre_publicacion.json (lista reflejada en .gitignore); no usar `git add -f`.
- Límites que no deben perderse: K no implica contributividad y A no implica pensión no contributiva; ND no es negativa; proporciones con denominador de personas no son tasas; sin factores de expansión, las cifras describen la muestra analítica y no son estimaciones nacionales; sin causalidad.

Las bitácoras de las etapas anteriores (agosto–noviembre de 2026) se conservan en el historial de Git y en las secciones correspondientes del Informe General.
