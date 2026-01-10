# Task: Github and Docker account setup

## Instructions
1. Submit issue in the [Student Wiki repo - issuesLinks to an external site.](https://github.com/bcb420-2026/Student-Wiki/issues) with your github name.
2. Set up your Student Wiki Page in the repo that you get added to.
3. Start your course journal on your repo wiki.
4. Add links to your wiki and repo to the main [Student Wiki pageLinks to an external site.](https://github.com/bcb420-2026/Student-Wiki/wiki)
5. Download and install [dockerLinks to an external site.](https://www.docker.com/products/docker-desktop)
6. Create a new image and container from the bcb420 Dockerfile - see - https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
7. Document your progress as a new entry in your journal

## Github Setup Process
* Started a new issue in bcb420-2026/Student-wiki repo
* Requested to be added to student group and course repo
* Created my own course wiki page
* Linked wiki url to bcb420-2026 [course repo](https://github.com/bcb420-2026/Student-Wiki/wiki)

## Docker Exercise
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

# Homework assignment: Docker
1. Build a Dockerfile
2. Install new packages: DESeq2, pheatmap, enrichplot
```bash
RUN R -e "BiocManager::install(c('DESeq2', 'enrichplot'))"
RUN R -e "install.packages('pheatmap')"
```
