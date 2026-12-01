MEMOIRE CREDIT RISK — COMPILATION

Fichier principal : main.tex
Compilateur recommandé : pdfLaTeX
Gestion bibliographique : BibLaTeX + Biber

Sur Overleaf :
1. Importer l'archive ZIP du projet.
2. Ouvrir Menu > Compiler.
3. Sélectionner pdfLaTeX.
4. Laisser Overleaf exécuter Biber automatiquement.

En local, avec latexmk :
    latexmk -pdf main.tex

Compilation manuelle :
    pdflatex main.tex
    biber main
    pdflatex main.tex
    pdflatex main.tex

Pendant la préparation, la commande \nocite{*} affiche toutes les références
présentes dans references.bib. Pour la version finale, supprimer cette commande
si la bibliographie doit contenir uniquement les références effectivement citées.

Les fichiers auxiliaires (.aux, .bbl, .bcf, .blg, .log, .out, .toc, etc.)
ne sont pas inclus dans l'archive source. Ils seront régénérés à la compilation.
