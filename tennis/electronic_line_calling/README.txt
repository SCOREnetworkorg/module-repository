Two-Way Tables, Adoption Curves and Missing Data: Electronic Line Calling in Tennis

There are 5 files in this folder:

1. index.qmd: the module, a self-contained Quarto lab. This instructor copy shows
   worked code and output for every exercise. It is the main module file.

2. line_calling_student_template.qmd: the student version of the lab. It has the
   context, the exercise prompts and empty code chunks, with no answers. Students
   render this to HTML as their deliverable.

3. line_calling.csv: the data used in the module. One row per event, season and
   tour, with how lines were called and a confidence level. 278 rows, 12 columns.

4. line_calling_glossary.csv: a data glossary describing each column of
   line_calling.csv.

5. Learning_Objectives.md: the learning objectives for the module.

Topics: two-way tables, proportions, a chi-square test of association, a time plot
(adoption curve), and a sensitivity analysis for missing data.

Software: R with the tidyverse package (dplyr, ggplot2, readr, purrr) and scales.
Quarto renders the .qmd files.

Data source: published by Live Tennis API under CC BY 4.0.
https://github.com/livetennisapi/tennis-line-calling
https://doi.org/10.5281/zenodo.24181456
