# Course Journal

## Journal Index
- [1. Set Up & Docker Image + Basic R Notebook](#1-set-up--docker-image--basic-r-notebook)

# 1. Set Up & Docker Image + Basic R Notebook
**Date:** 2026-01-09  

## Objective  
Set up a course-compatible Docker environment and verify it by running a basic R Notebook.

---

## Time Estimate  
**Estimated:** 2 h  
**Actual:** 3 h  
**Started:** 2026-01-09  
**Completed:** 2026-01-09  

---

## Progress  

### Docker image setup  
- Built a Docker image from the course base image  
- Installed the required R packages:  
  - DESeq2  
  - pheatmap  
  - enrichplot  

- Ran the container and launched RStudio inside Docker  

### R Notebook  
Created and rendered a basic R Notebook that:

- Generated a **5 × 10** matrix of random integers  
- Used column names: `cond1–cond5` and `ctrl1–ctrl5`  
- Used row names: `gene1–gene5`  
- Computed **fold change per gene** as:  

mean(condition) / mean(control)


---

## Results  

The notebook successfully produced:
- A labeled matrix of random gene counts  
- A calculated fold-change vector for all five genes  
- A rendered HTML notebook output  

---

## Files (GitHub)  

- `Dockerfile`  
- `basic_notebook.Rmd`  
- `basic_notebook.nb.html`  

---

## Issues / Notes  

- The Docker build initially failed due to an **architecture mismatch**  
  (Apple Silicon `arm64` vs course image `amd64`).  
- Fixed by building with the correct **platform-compatible base image**  
  and Docker build flags.

---

## Conclusion  

The Docker environment is now functional and reproducible.  
The R Notebook runs successfully inside the container and produces the expected outputs.

---

## Outlook  

Next step:  
Begin **Unit 4 — Plagiarism & Academic Integrity** and document it as the next journal entry.
