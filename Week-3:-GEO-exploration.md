# 3.1.Bookdown and render the book
1. Bookdown notebook from course repo.
```{r}
git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git
git subtree add --prefix=in_class_exercises/using_geometadb external main --squash
```
2. Change into that new directory.
3. Open the bookdown with docker. For detailed instructions running docker, see [Week 1 Docker exercise](https://github.com/bcb420-2026/Feiyang_Sun/wiki/Week-1:-Course-Setup#docker-exercise).
4. To render the book just run:
```{r}
bookdown::render_book(".")
```

## Week 3 reading materials
[FromBenchtoBytes](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week3/Reading/FromBenchtoBytes.pdf)

[RNA_sequencing-the_teenage_years](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week3/Reading/RNA_sequencing-the_teenage_years_Nat_Rev_Genetics.pdf)