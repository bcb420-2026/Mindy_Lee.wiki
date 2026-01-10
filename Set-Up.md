# Docker Image + Basic R Notebook

**Date:** 2026-01-09

## Goal  
Create a Docker image from the course base image, install DESeq2, pheatmap, and enrichplot, and use it to run a basic R Notebook.

---

## What I Did  

- Built a Docker image from the course base image  
- Installed DESeq2, enrichplot, and pheatmap  
- Ran a container and opened RStudio  
- Created and rendered a basic R Notebook  

---

## R Notebook  

The notebook:
- Generated a 5 × 10 random integer matrix  
- Used columns cond1–cond5 and ctrl1–ctrl5  
- Used rows gene1–gene5  
- Computed fold change per gene = mean(cond) / mean(ctrl)  

---

## Files in GitHub  

- `Dockerfile`  
- `basic_notebook.Rmd`  
- `basic_notebook.nb.html`  

---

## Issues / Notes  

- Encountered a platform (arm64 vs amd64) compatibility issue when pulling the base image.  
- Resolved by using a platform-compatible course image.  

---

## Status  

Docker image and notebook run successfully inside the container.
