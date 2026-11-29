# FORM-IC-01 - Zambrano Yong Angel Daniel

Aplicaciones Distribuidas, séptimo nivel, paralelo B.
Investigación individual: arquitectura orientada a eventos en PagerDuty.

## Contenido

- `main.tex`: análisis del caso (1 página)
- `referencias.bib`: referencias en formato IEEE
- `FORM_IC_01.pdf`: documento compilado
- `evidencias/`: capturas subrayadas de las fuentes

## Evidencias

- `pagerduty-intro.png`: introducción del artículo, incidente del 28 de agosto de 2025
- `pagerduty-watchtower.png`: qué es Watchtower
- `pagerduty-gates.png`: las pruebas detienen el despliegue
- `pagerduty-earning-trust.png`: cifras de ejecuciones y confiabilidad
- `pagerduty-leccion-final.png`: lección final del artículo
- `raptis-resumen.png`: resumen e introducción de Raptis y Passarella (2023)
- `raptis-replicas.png`: particiones y réplicas en Kafka
- `malhotra-resumen.png`: resumen de Malhotra et al. (2024)
- `malhotra-intro.png`: introducción de Malhotra et al. (2024)

## Compilación

- Compilador: pdflatex con biber
- Archivo principal: `main.tex`
- Orden de comandos: `pdflatex main.tex` → `biber main` → `pdflatex main.tex` → `pdflatex main.tex`
- Al compilar se genera `main.pdf`; la versión entregada está guardada como `FORM_IC_01.pdf`
- Dependencias: biblatex (estilo ieee), babel (spanish), csquotes, titlesec, graphicx, hyperref
