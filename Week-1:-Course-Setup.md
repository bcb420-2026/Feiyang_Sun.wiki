# 1.1.Task: Github and Docker account setup

## Instructions
1. Submit issue in the [Student Wiki repo - issuesLinks to an external site.](https://github.com/bcb420-2026/Student-Wiki/issues) with your github name.
2. Set up your Student Wiki Page in the repo that you get added to.
3. Start your course journal on your repo wiki.
4. Add links to your wiki and repo to the main [Student Wiki pageLinks to an external site.](https://github.com/bcb420-2026/Student-Wiki/wiki)
5. Download and install [dockerLinks to an external site.](https://www.docker.com/products/docker-desktop)
6. Create a new image and container from the bcb420 Dockerfile - see - https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
7. Document your progress as a new entry in your journal

## Github setup process
* Started a new issue in bcb420-2026/Student-wiki repo
* Requested to be added to student group and course repo
* Created my own course wiki page
* Linked wiki url to bcb420-2026 [course repo](https://github.com/bcb420-2026/Student-Wiki/wiki)

## Docker exercise
1. Copy BCB420 Winter 2026 course image:
```bash
https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
```
2. Run Docker image (Creating new container from image):
```bash
docker run -e PASSWORD=changeit  
  -v "$(pwd)":/home/rstudio/projects
  -p 8787:8787 risserlin/bcb420-base-image:winter2026
```
3. Open up (http://localhost:8787)
Access RStudio server

# 1.2.Homework assignment: Docker
1. Build a Dockerfile, write in commands (as shown below)
2. Install new packages: `DESeq2`, `pheatmap`, `enrichplot`
```bash
FROM risserlin/bcb420-base-image:winter2026
RUN R -e "BiocManager::install(c('DESeq2', 'enrichplot'))"
RUN R -e "install.packages('pheatmap')"
```
3. Build image
```{bash}
docker build -t bcb420_r_image_fs
```
4. Run the container
```{bash}
docker run -d `
  -e PASSWORD=changeit `
  -v F:/Docker/Github_repo:/home/rstudio/projects `
  -p 8787:8787 `
  bcb420_r_image_fs
# The "-v" command mapped a drive from the host machine to a drive on the container
```
5. Write RNotebook scripts
6. Push file to github repo

# Week 1 reading materials
[The five pillars of computational reproducibility: bioinformatics and beyond](../blob/main/Week1/Reading/five_pillars_comput_reprod_June2023.pdf)

[Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers](../blob/main/Week1/Reading/Reproducibility_bioinfo_Nature_Oct2021.pdf)