# Course Journal

## Journal Index
- [1. Set Up & Docker Image + Basic R Notebook](#1-set-up--docker-image--basic-r-notebook)
- [2. In-Class Exercise: Finding Expression Data with GEOmetadb (Bookdown)](#2-in-class-exercise-finding-expression-data-with-geometadb-bookdown)

# 1. Set Up & Docker Image + Basic R Notebook
**Date:** 2026-01-09  

## Objective  
Set up a course-compatible Docker environment and verify it by running a basic R Notebook.

---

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

# 2. In-Class Exercise: Finding Expression Data with GEOmetadb (Bookdown)
**Date:** 2026-01-27  

## Objective  
Complete a structured **bookdown-based in-class exercise** to explore and interpret gene expression datasets using **GEOmetadb**, following the required course workflow.

---

**Started:** 2026-01-27  
**Completed:** 2026-01-27  

---

## Setup & Workflow  

### Bookdown exercise integration  
- Added the exercise repository as an **external git remote**  
- Pulled the bookdown exercise into my student repository using **git subtree**:

git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git
git subtree add --prefix=in_class_exercises/using_geometadb external main --squash


- Navigated to the new directory:  
  `in_class_exercises/using_geometadb`

---

### Docker & bookdown rendering  
- Launched **RStudio inside Docker** using the course-compatible image  
- Set the RStudio working directory to the **bookdown root directory**  
- Rendered the book using:

```r
bookdown::render_book(".")

## GEOmetadb Exploration

### Database setup
- Installed required Bioconductor and CRAN packages  
- Downloaded and connected to the GEOmetadb SQLite database  
- Explored GEO metadata tables (`gse`, `gsm`, `gpl`, `gse_gsm`, `gse_gpl`)  
- Used SQL queries to filter datasets by:
  - sequencing technology  
  - organism  
  - submission date  
  - topic keywords  

---

## Exercise: Inspect Specific GEO Series

### GSE201427
- **Type of data:** Expression profiling by high-throughput sequencing (RNA-seq).  
- **Disease / model:** Pancreatic ductal adenocarcinoma (PDAC) Panc1 cell line model; hypoxia vs normoxia and SF3B1 knockdown vs control.  
- **Samples:** 8 GSM samples with sequencing-based expression data.  
- **Control vs disease:** 5 siCtrl (experimental controls) and 3 siSF3B1 (treated).  
- **Note:** Platform accession GPL20301 is referenced in `gse_gpl` but is missing from the local `gpl` table in this GEOmetadb snapshot.

---

### GSE166530
- **Type of data:** High-throughput RNA-seq using ribodepleted RNA.  
- **Disease / model:** Human COVID-19 infection using nasopharyngeal/oropharyngeal swab samples.  
- **Samples:** 10 GSM samples.  
- **Control vs disease:** 5 COVID-19 negative controls and 5 COVID-19 positive disease samples.

---

### GSE162183
- **Type of data:** 10x Genomics single-cell RNA sequencing (scRNA-seq).  
- **Disease / model:** Human psoriasis compared with healthy skin.  
- **Samples:** 6 GSM samples.  
- **Control vs disease:** 3 healthy controls and 3 psoriasis samples.

---

### GSE186458
- **Type of data:** High-throughput RNA-seq across multiple human tissues and cell types.  
- **Disease / model:** No disease condition; reference dataset of normal human tissues.  
- **Samples:** Multiple GSM samples from adipose, vascular, and kidney tissues.  
- **Control vs disease:** All samples are non-diseased controls.

---

### GSE264108
- **Result:** No metadata returned from GEOmetadb.  
- **Explanation:** GEOmetadb is a static snapshot of GEO metadata; GSE264108 is likely newer or not included in the database version used, preventing local inspection.

---

## Files / Outputs (GitHub)
- `in_class_exercises/using_geometadb/` (exercise subtree)  
- Rendered bookdown HTML in `in_class_exercises/using_geometadb/docs/`

---

## Issues / Notes
- The large GEOmetadb SQLite database file was intentionally **not committed** to GitHub.  
- Some GSE records referenced platform accessions not present in the local `gpl` table, requiring reliance on series-level metadata.

---

## Conclusion
This exercise demonstrated the full required workflow for in-class bookdown exercises:
- integrating external repositories using **git subtree**  
- running analyses reproducibly using **Docker**  
- rendering **bookdown** documentation  
- and critically interpreting public gene expression metadata using **GEOmetadb**.
