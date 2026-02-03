# 3.1.Exercise
1. Bookdown notebook from course repo
```{r}
git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git
git subtree add --prefix=in_class_exercises/using_geometadb external main --squash
bookdown::render_book(".")
```
output in: /home/rstudio/projects/in_class_exercises/using_geometadb/docs/index.html