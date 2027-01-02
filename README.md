# TA-IC-02 — NewSQL frente a NoSQL

Informe individual en LaTeX que compara CockroachDB con Apache Cassandra y aplica la comparación al PFC AcadTrace.

## Archivos

- `main.tex`: informe de 2–3 páginas.
- `references.bib`: bibliografía BibLaTeX en estilo IEEE.
- `entrega_sga.tex`: plantilla independiente para el PDF de una página del SGA.

## Compilación

Se requiere una distribución LaTeX con `biber` y los paquetes usados en `main.tex`.

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

Para la plantilla del SGA:

```bash
pdflatex entrega_sga.tex
```

En VS Code se puede abrir esta carpeta y compilar/previsualizar con la extensión **LaTeX Workshop**. El PDF final compilado debe guardarse en este repositorio.
