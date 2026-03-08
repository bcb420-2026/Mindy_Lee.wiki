# Course Journal

## Journal Index
- [1. Set Up & Docker Image + Basic R Notebook](#1-set-up--docker-image--basic-r-notebook)
- [2. In-Class Exercise: Finding Expression Data with GEOmetadb (Bookdown)](#2-in-class-exercise-finding-expression-data-with-geometadb-bookdown)
- [3. Dataset Selection for Assignment #1 (A1)](#3-dataset-selection-for-assignment-1-a1)
- [4. Annotation Sources](#4-annotation-sources)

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

# 3. Dataset Selection for Assignment #1 (A1)
**Date:** 2026-02-03  

## Objective  
Select a human gene expression dataset suitable for use across all remaining course assignments, ensuring compatibility with the required RNA-seq analysis workflow (normalization, HUGO mapping, differential expression, and pathway analysis).

---

**Started:** 2026-01-25  
**Completed:** 2026-02-03  

---

## Dataset Exploration & Selection Process  

I initially aimed to select a dataset that had **not already been chosen by another student**, in order to avoid overlap and to explore a broader range of available expression datasets. While reviewing the Assignment #1 instructions on Quercus, I encountered some confusion because the dataset sign-up link provided on the assignment page pointed to the **2025 wiki sign-up page**, which I did not have permission to edit. As a result, I initially believed I was unable to add my dataset choice and spent additional time searching for alternative datasets.

After further investigation, I realized that the issue was due to the incorrect (2025) wiki link rather than a permissions problem. Once I located the correct **2026 dataset sign-up page**, I reviewed the existing selections and reassessed my options.

During this process, I explored several GEO datasets spanning immune, infectious disease, and neurodegenerative contexts, prioritizing datasets that:
- used **human samples**
- were **recent (≤10 years old)**
- had **sufficient biological replicates**
- included **at least two clear experimental conditions**
- provided **genome-wide RNA-seq coverage**

---

## Selected Dataset  

- **GEO Accession:** GSE173955  
- **Description:** RNA-seq analysis of post-mortem human brain tissue comparing individuals with Alzheimer’s disease to neurologically normal controls  
- **Data type:** Bulk RNA sequencing  
- **Organism:** *Homo sapiens*  

This dataset was selected because it addresses a biologically meaningful disease context, provides a clear disease-versus-control comparison suitable for differential expression analysis, and offers genome-wide coverage appropriate for normalization, HUGO gene mapping, and downstream functional enrichment. The neurodegenerative focus also enables interpretation of results in the context of known Alzheimer’s disease pathways, including synaptic dysfunction, inflammation, and metabolic dysregulation.

---

## Notes / Issues  

- The 2025 wiki sign up page was linked in the assignments page on quercus and i wanted to pick a unique dataset and was looking for a unique one until I realized I couldn't edit the page because the wrong 2025 one was linked haha  
- Once resolved, the dataset selection proceeded without further issues.

---

## Conclusion  

A suitable dataset has been selected and documented on the student wiki. The dataset meets all course requirements and will be used as the foundation for data cleaning, normalization, differential expression analysis, and biological interpretation in subsequent assignments.
