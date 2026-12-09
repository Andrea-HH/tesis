# Manuscrito de tesis en LaTeX — tesis v3

**Estado al 9 de diciembre de 2026 — tesis v3.** Estas fuentes compilan el [PDF vigente](../Tesis_Andrea_Hernandez_v3.pdf) de 178 páginas: siete capítulos, resumen/abstract, bibliografía APA 7 y tres apéndices. La pregunta central vigente está en [01_introduccion.tex](capitulos/01_introduccion.tex) y en el [README principal](../README.md). La presentación v5 está en [Presentacion_Tesis_v5.pdf](../Presentacion_Tesis_v5.pdf) y su LaTeX en [presentacion/](../presentacion/main.tex).

**Cambios de la v3 respecto de la versión de 175 páginas** (sin rehacer análisis ni cambiar estimaciones):

- 1.1: contexto con la conciliación demográfica de CONAPO (6.4% de 60+ en 1990, 11.2% en 2020; 24.1% y 34.2% proyectados para 2050 y 2070) y pirámide INEGI 1990 vs. EIC 2025 (figura 1.1).
- 1.5: alcance — trayectorias muestrales condicionadas a supervivencia y reentrevista; no incidencia continua ni toda la población adulta mayor.
- 5.1–5.2: definición de persona–ronda; las cifras no usan los factores de expansión por ronda de ENASEM y no son estimaciones nacionales.
- 5.6 y 6.2.2: «tasa» solo con denominador de años-persona; ecuación 5.14 y cuadro 6.5 (tasa aproximada por 100 años-persona a partir del cuadro 6.4).
- 5.7, 5.9 y 7.6: el remuestreo por folio respeta la dependencia del hogar de origen, pero sin UPM ni estratos tiende a subestimar la varianza; un intervalo $[0,0]$ refleja empates, no igualdad.
- Capítulo 6: «proporción» en lugar de «tasa/probabilidad» donde el denominador son personas; correcciones de comas decimales.
- 7.1, 7.3 y Resumen/Abstract: conclusiones concretas; H1 y H2 con respaldo solo en pensiones, H3 parcial.

## Estructura actual

```text
manuscrito/
  main.tex                       Documento principal, preámbulo y portada
  resumen.tex                    Resumen y Abstract
  bibliografia_apa7.tex          Bibliografía APA 7 (thebibliography)
  capitulos/
    01_introduccion.tex
    02_justificacion.tex
    03_objetivos.tex
    04_marco_teorico.tex
    05_metodologia.tex
    06_resultados.tex            Capítulo completo en un solo archivo
    07_conclusiones.tex
  anexos/
    01_diccionario_trazabilidad.tex   Apéndice A
    02_cuadros_diagnosticos.tex       Apéndice B
    03_reproduccion.tex               Apéndice C
  tablas/                        Cuadros y macros de cifras exportadas
  figuras/                       Figuras (paleta BrBG) y pirámide 1990–2025
  imagenes/                      Logotipo de portada
  build/                         Salida local de compilación (no versionada)
```

Compilar con pdfLaTeX (no requiere BibTeX), por ejemplo desde `manuscrito/`: `latexmk -pdf -outdir=build main.tex`. Overleaf: subir la carpeta `manuscrito/` y compilar `main.tex` con pdfLaTeX.

## Formato

Clase `report`, tamaño carta, 12 puntos, Times (`mathptmx`), márgenes de 3 cm a la izquierda y 2.5 cm en los demás lados, citas autor-año con natbib y bibliografía APA 7 escrita en `bibliografia_apa7.tex`. Las normas editoriales específicas del programa (portada, jurado, márgenes) deben confirmarse con la dirección de tesis.
