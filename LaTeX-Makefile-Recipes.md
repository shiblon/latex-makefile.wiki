# Recipes

## latexdiff-based diffs from version control sytems

put the following into your `Targets.ini`:
```Makefile
%-diffPREV.tex : %.tex
        latexdiff-vc -r PREV $<
```